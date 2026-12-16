
pipeline {

    agent any

    tools {
        maven 'maven'
    }

    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
        timestamps()
    }

    environment {
        APP_NAME = "book-my-ticket"
        DOCKER_IMAGE = "ranjitavaddebail/book-my-ticket"

        SONAR_SERVER = "SonarQube"
        SONAR_PROJECT_KEY = "book-my-ticket"
    }

    stages {

        // ==============================
        // 1. CHECKOUT SOURCE CODE
        // ==============================

        stage('Checkout Code') {

            steps {

                echo "Pulling latest code from GitHub..."

                checkout scm
            }
        }

        // ==============================
        // 2. GITLEAKS SECRET SCANNING
        // ==============================

        stage('Gitleaks Secret Scan') {

            steps {

                echo "Scanning source code and Git history for secrets..."

                sh '''
                    gitleaks git . \
                        --redact=100 \
                        --log-opts="--all" \
                        --exit-code 1 \
                        --report-format json \
                        --report-path gitleaks-report.json
                '''
            }

            post {
                always {
                    archiveArtifacts(
                        artifacts: 'gitleaks-report.json',
                        allowEmptyArchive: true
                    )
                }
            }
        }

        // ==============================
        // 3. MAVEN BUILD
        // ==============================

        stage('Build JAR') {

            steps {

                echo "Building Book My Ticket Application..."

                sh 'mvn clean package -DskipTests'
            }
        }

        // ==============================
        // 4. SONARQUBE CODE ANALYSIS
        // ==============================

        stage('SonarQube Analysis') {

            steps {

                echo "Performing SonarQube code analysis..."

                withSonarQubeEnv("${SONAR_SERVER}") {

                    sh '''
                        mvn org.sonarsource.scanner.maven:sonar-maven-plugin:5.1.0.4751:sonar \
                            -Dsonar.projectKey="$SONAR_PROJECT_KEY" \
                            -Dsonar.projectName="$APP_NAME"
                    '''
                }
            }
        }

        // ==============================
        // 5. SONARQUBE QUALITY GATE
        // ==============================

        stage('Quality Gate') {

            steps {

                echo "Waiting for SonarQube Quality Gate..."

                timeout(time: 10, unit: 'MINUTES') {

                    waitForQualityGate(
                        abortPipeline: true,
                        webhookSecretId: 'sonarqube-webhook-secret'
                    )
                }
            }
        }

        // ==============================
        // 6. DOCKER IMAGE BUILD
        // ==============================

        stage('Docker Build') {

            steps {

                echo "Building Docker Image..."

                sh '''
                    docker build -t "$DOCKER_IMAGE:latest" .
                '''
            }
        }

        // ==============================
        // 7. TRIVY SECURITY SCANNING
        // ==============================

        stage('Trivy Security Scan') {

            steps {

                echo "Scanning Docker image for vulnerabilities..."

                sh '''
                    trivy image \
                        --image-src docker \
                        --scanners vuln \
                        --severity HIGH,CRITICAL \
                        --exit-code 1 \
                        --timeout 10m \
                        --format table \
                        --output trivy-report.txt \
                        "$DOCKER_IMAGE:latest"
                '''
            }

            post {
                always {
                    archiveArtifacts(
                        artifacts: 'trivy-report.txt',
                        allowEmptyArchive: true
                    )
                }
            }
        }

        // ==============================
        // 8. DOCKER LOGIN AND PUSH
        // ==============================

        stage('Docker Login & Push') {

            steps {

                echo "Pushing verified Docker Image to Docker Hub..."

                withCredentials([
                    usernamePassword(
                        credentialsId: 'docker-credentials',
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {

                    sh '''
                        set +x
                        set -eu

                        export DOCKER_CONFIG="$(mktemp -d)"

                        cleanup() {
                            docker logout >/dev/null 2>&1 || true
                            rm -rf -- "$DOCKER_CONFIG"
                        }

                        trap cleanup EXIT

                        printf '%s' "$DOCKER_PASSWORD" | \
                            docker login \
                                -u "$DOCKER_USERNAME" \
                                --password-stdin

                        docker push "$DOCKER_IMAGE:latest"
                    '''
                }
            }
        }

        // ==============================
        // 9. APPLICATION DEPLOYMENT
        // ==============================

        stage('Deploy Application') {

            steps {

                echo "Deploying verified Book My Ticket image..."

                withCredentials([
                    string(
                        credentialsId: 'cloudinary-url',
                        variable: 'CLOUDINARY_URL'
                    )
                ]) {

                    sh '''
                        set +x

                        case "$CLOUDINARY_URL" in
                            cloudinary://*)
                                echo "Cloudinary URL scheme is valid."
                                ;;
                            *)
                                echo "Invalid Cloudinary configuration."
                                exit 1
                                ;;
                        esac

                        if ! docker compose config --images | \
                            grep -Fxq "$DOCKER_IMAGE:latest"; then

                            echo "Compose does not reference the verified application image."
                            exit 1
                        fi

                        docker compose up -d --no-build --pull never
                    '''
                }
            }
        }

        // ==============================
        // 10. APPLICATION HEALTH CHECK
        // ==============================

        stage('Verify Deployment') {

            steps {

                echo "Checking application availability..."

                sh '''
                    for attempt in $(seq 1 30); do

                        if curl --fail --silent \
                            --output /dev/null \
                            --max-time 5 \
                            http://localhost:8085/; then

                            echo "Application is responding successfully."
                            exit 0
                        fi

                        echo "Waiting for application startup..."
                        sleep 5

                    done

                    echo "Application health verification failed."

                    docker compose ps -a

                    exit 1
                '''
            }
        }
    }

    // ==============================
    // PIPELINE POST ACTIONS
    // ==============================

    post {

        success {
            echo "Book My Ticket CI/CD Pipeline executed successfully."
        }

        failure {
            echo "Book My Ticket CI/CD Pipeline failed."
            echo "Check stage logs and archived security reports."
        }

        aborted {
            echo "Pipeline execution was aborted."
        }

        always {
            echo "Pipeline execution completed."
        }
    }
}
