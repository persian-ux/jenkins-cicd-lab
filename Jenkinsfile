
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'jenkins-cicd-app'
        DOCKERHUB_REPO = 'rizwan70147250/jenkins-cicd-app'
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

                    echo "Building image: ${DOCKERHUB_REPO}:${IMAGE_TAG}"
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

        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_PASS'
                    )
                ]) {
                    sh '''
                        set +x
                        set -e

                        trap 'docker logout >/dev/null 2>&1 || true' EXIT

                        docker tag \
                            ${IMAGE_NAME}:${IMAGE_TAG} \
                            ${DOCKERHUB_REPO}:${IMAGE_TAG}

                        printf '%s' "$DOCKERHUB_PASS" | \
                            docker login \
                            --username "$DOCKERHUB_USER" \
                            --password-stdin

                        docker push ${DOCKERHUB_REPO}:${IMAGE_TAG}
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'CI pipeline and Docker Hub publishing completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}

