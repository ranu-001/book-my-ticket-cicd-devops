
pipeline {

    agent any

    parameters {
        choice(
            name: 'ACTION',
            choices: ['DEPLOY', 'REMOVE'],
            description: 'Choose whether to deploy or remove application'
        )
    }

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
    }

    stages {

        stage('Checkout Code') {

            steps {
                echo "Pulling latest code from GitHub..."
                checkout scm
            }
        }

        stage('Build JAR') {

            when {
                expression { params.ACTION == 'DEPLOY' }
            }

            steps {
                echo "Building Book My Ticket Application..."

                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Docker Build') {

            when {
                expression { params.ACTION == 'DEPLOY' }
            }

            steps {
                echo "Building Docker Image..."

                sh '''
                    docker build -t "$DOCKER_IMAGE:latest" .
                '''
            }
        }

        stage('Docker Login & Push') {

            when {
                expression { params.ACTION == 'DEPLOY' }
            }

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

                        printf '%s' "$DOCKER_PASSWORD" | \
                        docker login -u "$DOCKER_USERNAME" --password-stdin

                        docker push "$DOCKER_IMAGE:latest"
                    '''
                }
            }
        }

        stage('Deploy Application') {

            when {
                expression { params.ACTION == 'DEPLOY' }
            }

            steps {

                echo "Deploying Book My Ticket using Docker Compose..."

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

                        docker compose down
                        docker compose up --build -d
                    '''
                }
            }
        }

        stage('Verify Deployment') {

            when {
                expression { params.ACTION == 'DEPLOY' }
            }

            steps {

                echo "Checking application availability..."

                sh '''
                    for attempt in $(seq 1 30); do

                        if curl --fail --silent --output /dev/null \
                            --max-time 5 http://localhost:8085/; then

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

        stage('Remove Application') {

            when {
                expression { params.ACTION == 'REMOVE' }
            }

            steps {

                echo "Stopping and Removing Application..."

                sh '''
                    docker compose down
                '''
            }
        }
    }

    post {

        success {
            echo "Book My Ticket CI/CD Pipeline executed successfully."
        }

        failure {
            echo "Book My Ticket CI/CD Pipeline failed."
        }

        always {
            echo "Pipeline execution completed."
        }
    }
}
