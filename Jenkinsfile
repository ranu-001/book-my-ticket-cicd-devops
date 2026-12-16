
pipeline {

    agent any

    tools {
        jdk 'jdk21'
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

        // ========================================
        // 1. VERIFY BUILD ENVIRONMENT
        // ========================================

        stage('Verify Build Environment') {

            steps {

                echo "Checking Java and Maven versions..."

                sh '''
                    set -eu

                    hostname
                    whoami

                    java -version
                    javac -version
                    mvn -version
                '''
            }
        }

        // ========================================
        // 2. CHECKOUT SOURCE CODE
        // ========================================

        stage('Checkout Code') {

            steps {

                echo "Pulling latest code from GitHub..."

                checkout scm

                script {
                    env.SONAR_ANALYSIS_OK = 'false'
                    env.SONAR_GATE_READY = 'false'
                }

                dir('sonar-reports') {
                    deleteDir()
                }
            }
        }

        // ========================================
        // 3. BUILD APPLICATION
        // ========================================

        stage('Build JAR') {

            steps {

                echo "Building Book My Ticket Application..."

                sh '''
                    mvn -B -ntp clean package -DskipTests
                '''
            }
        }

        // ========================================
        // 4. SONARQUBE ANALYSIS
        // ========================================

        stage('SonarQube Analysis') {

            steps {

                echo "Performing SonarQube code analysis..."

                catchError(
                    buildResult: 'UNSTABLE',
                    stageResult: 'UNSTABLE',
                    catchInterruptions: false
                ) {

                    withSonarQubeEnv("${SONAR_SERVER}") {

                        sh '''
                            mvn -B -ntp \
                                org.sonarsource.scanner.maven:sonar-maven-plugin:5.1.0.4751:sonar \
                                -Dsonar.projectKey="$SONAR_PROJECT_KEY" \
                                -Dsonar.projectName="$APP_NAME" \
                                -Dsonar.qualitygate.wait=false
                        '''
                    }

                    script {
                        env.SONAR_ANALYSIS_OK = 'true'
                    }
                }
            }
        }

        // ========================================
        // 5. NON-BLOCKING QUALITY GATE
        // ========================================

        stage('Quality Gate') {

            when {
                expression {
                    env.SONAR_ANALYSIS_OK == 'true'
                }
            }

            steps {

                echo "Checking SonarQube Quality Gate..."

                catchError(
                    buildResult: 'UNSTABLE',
                    stageResult: 'UNSTABLE',
                    catchInterruptions: false
                ) {

                    script {

                        def qg

                        try {

                            timeout(time: 10, unit: 'MINUTES') {

                                qg = waitForQualityGate(
                                    abortPipeline: false,
                                    webhookSecretId: 'sonarqube-webhook-secret'
                                )
                            }

                        } catch (
                            org.jenkinsci.plugins.workflow.steps.FlowInterruptedException e
                        ) {

                            if (e.isActualInterruption()) {
                                throw e
                            }

                            error("Quality Gate waiting timed out.")
                        }

                        echo "Quality Gate Status: ${qg.status}"

                        env.SONAR_GATE_READY = 'true'

                        if (qg.status == 'OK') {

                            echo "Quality Gate passed."

                        } else {

                            echo "Quality Gate did not pass."
                            echo "Continuing in report-only mode."
                        }
                    }
                }
            }
        }

        // ========================================
        // 6. GENERATE SONARQUBE JSON REPORTS
        // ========================================

        stage('Generate SonarQube Reports') {

            when {
                expression {
                    env.SONAR_GATE_READY == 'true'
                }
            }

            steps {

                echo "Generating SonarQube JSON reports..."

                catchError(
                    buildResult: 'UNSTABLE',
                    stageResult: 'UNSTABLE',
                    catchInterruptions: false
                ) {

                    withSonarQubeEnv("${SONAR_SERVER}") {

                        dir('sonar-reports') {

                            sh '''
                                set +x
                                set -eu
                                umask 077

                                fetch_report() {

                                    output="$1"
                                    endpoint="$2"

                                    shift 2

                                    if curl --fail --silent --show-error \
                                        --connect-timeout 10 \
                                        --max-time 60 \
                                        -H "Authorization: Bearer $SONAR_AUTH_TOKEN" \
                                        --get "$SONAR_HOST_URL$endpoint" \
                                        "$@" \
                                        -o "$output.tmp"
                                    then
                                        mv "$output.tmp" "$output"
                                    else
                                        echo "Unable to generate $output"
                                        return 1
                                    fi
                                }

                                report_failed=0

                                echo "Generating issues report..."

                                fetch_report \
                                    sonarqube-issues.json \
                                    /api/issues/search \
                                    --data-urlencode "componentKeys=$SONAR_PROJECT_KEY" \
                                    --data-urlencode "ps=500" \
                                    || report_failed=1

                                echo "Generating metrics report..."

                                fetch_report \
                                    sonarqube-metrics.json \
                                    /api/measures/component \
                                    --data-urlencode "component=$SONAR_PROJECT_KEY" \
                                    --data-urlencode "metricKeys=bugs,vulnerabilities,code_smells,coverage,duplicated_lines_density,ncloc,security_hotspots" \
                                    || report_failed=1

                                echo "Generating Quality Gate report..."

                                fetch_report \
                                    sonarqube-quality-gate.json \
                                    /api/qualitygates/project_status \
                                    --data-urlencode "projectKey=$SONAR_PROJECT_KEY" \
                                    || report_failed=1

                                echo "Generating security hotspots report..."

                                fetch_report \
                                    sonarqube-security-hotspots.json \
                                    /api/hotspots/search \
                                    --data-urlencode "projectKey=$SONAR_PROJECT_KEY" \
                                    --data-urlencode "ps=500" \
                                    || report_failed=1

                                echo "Available reports:"

                                ls -lh

                                if [ "$report_failed" -ne 0 ]; then
                                    echo "One or more reports could not be generated."
                                    exit 1
                                fi

                                echo "SonarQube reports generated successfully."
                            '''
                        }
                    }
                }
            }

            post {

                always {

                    archiveArtifacts(
                        artifacts: 'sonar-reports/*.json',
                        allowEmptyArchive: true,
                        fingerprint: true
                    )
                }
            }
        }

        // ========================================
        // 7. DOCKER IMAGE BUILD
        // ========================================

        stage('Docker Build') {

            steps {

                echo "Building Docker Image..."

                sh '''
                    docker build -t "$DOCKER_IMAGE:latest" .
                '''
            }
        }

        // ========================================
        // 8. DOCKER LOGIN AND PUSH
        // ========================================

        stage('Docker Login & Push') {

            steps {

                echo "Pushing Docker Image to Docker Hub..."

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
                        umask 077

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

        // ========================================
        // 9. DEPLOY APPLICATION
        // ========================================

        stage('Deploy Application') {

            steps {

                echo "Deploying Book My Ticket Application..."

                withCredentials([

                    string(
                        credentialsId: 'cloudinary-url',
                        variable: 'CLOUDINARY_URL'
                    ),

                    usernamePassword(
                        credentialsId: 'mysql-credentials',
                        usernameVariable: 'DB_USERNAME',
                        passwordVariable: 'DB_PASSWORD'
                    ),

                    usernamePassword(
                        credentialsId: 'mail-credentials',
                        usernameVariable: 'MAIL_USERNAME',
                        passwordVariable: 'APP_PASSWORD'
                    ),

                    usernamePassword(
                        credentialsId: 'admin-credentials',
                        usernameVariable: 'ADMIN_EMAIL',
                        passwordVariable: 'ADMIN_PASSWORD'
                    ),

                    string(
                        credentialsId: 'razorpay-key',
                        variable: 'RAZORPAY_KEY'
                    ),

                    string(
                        credentialsId: 'razorpay-secret',
                        variable: 'RAZORPAY_SECRET'
                    )

                ]) {

                    sh '''
                        set +x
                        set -eu

                        case "$CLOUDINARY_URL" in

                            cloudinary://*)
                                echo "Cloudinary configuration is valid."
                                ;;

                            *)
                                echo "Invalid Cloudinary configuration."
                                exit 1
                                ;;

                        esac

                        if ! docker compose config --images | \
                            grep -Fxq "$DOCKER_IMAGE:latest"; then

                            echo "Compose does not reference the built image."

                            exit 1
                        fi

                        docker compose up -d --no-build --pull never
                    '''
                }
            }
        }

        // ========================================
        // 10. VERIFY APPLICATION
        // ========================================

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

    // ========================================
    // PIPELINE POST ACTIONS
    // ========================================

    post {

        success {

            echo "Book My Ticket CI/CD Pipeline completed successfully."

            echo "Check Jenkins artifacts for SonarQube reports."
        }

        unstable {

            echo "Pipeline completed with SonarQube operational warnings."

            echo "Check SonarQube logs and available reports."
        }

        failure {

            echo "Pipeline failed due to a build or deployment error."

            echo "Check the Jenkins console output."
        }

        aborted {

            echo "Pipeline execution was aborted."
        }

        always {

            echo "Pipeline execution completed."
        }
    }
}
