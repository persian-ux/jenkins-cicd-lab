
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'jenkins-cicd-app'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                script {
                    env.IMAGE_TAG = sh(
                        script: 'git rev-parse --short HEAD',
                        returnStdout: true
                    ).trim()

                    echo "Building image: ${IMAGE_NAME}:${IMAGE_TAG}"
                }
            }
        }

        stage('Run Tests') {
            steps {
                sh '''
                    set -o pipefail
                    tar -C app -cf - . | docker run --rm -i \
                        -w /app python:3.12-slim \
                        sh -c "tar -xf - && pip install --no-cache-dir -r requirements.txt && pytest -v"
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build \
                        -t ${IMAGE_NAME}:${IMAGE_TAG} \
                        -f app/Dockerfile app
                '''
            }
        }
    }

    post {
        success {
            echo 'CI pipeline completed successfully!'
        }
        failure {
            echo 'CI pipeline failed. Check the console output.'
        }
    }
}
