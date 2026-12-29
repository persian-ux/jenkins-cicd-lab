
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'jenkins-cicd-app'
        DOCKERHUB_REPO = 'rizwan70147250/jenkins-cicd-app'
        STAGING_HOST = '172.31.47.163'
        PRODUCTION_HOST = '172.31.43.239'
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
                    set -e

                    tar -C app -cf - . | docker run --rm -i \
                        -w /app python:3.12-slim \
                        sh -c "tar -xf - && pip install --no-cache-dir -r requirements.txt && pytest -v"
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    set -e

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

        stage('Deploy to Staging') {
            steps {
                sh '''
                    set -e

                    echo "Deploying ${DOCKERHUB_REPO}:${IMAGE_TAG} to staging"

                    ssh ubuntu@${STAGING_HOST} \
                        "sudo docker pull ${DOCKERHUB_REPO}:${IMAGE_TAG}"

                    ssh ubuntu@${STAGING_HOST} \
                        "sudo docker rm -f jenkins-cicd-app || true"

                    ssh ubuntu@${STAGING_HOST} \
                        "sudo docker run -d \
                        --restart unless-stopped \
                        --name jenkins-cicd-app \
                        -p 5000:5000 \
                        -e APP_ENV=staging \
                        -e APP_VERSION=${IMAGE_TAG} \
                        ${DOCKERHUB_REPO}:${IMAGE_TAG}"

                    echo "Checking staging application health..."

                    printf '%s\n' \
                        'import urllib.request' \
                        'print(urllib.request.urlopen("http://localhost:5000/health").read().decode())' \
                        | ssh ubuntu@${STAGING_HOST} \
                            "sudo docker exec -i jenkins-cicd-app python -"

                    echo "Staging deployment successful!"
                '''
            }
        }

        stage('Approve and Deploy to Production') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    input(
                        message: "Deploy ${DOCKERHUB_REPO}:${IMAGE_TAG} to PRODUCTION?",
                        ok: 'Deploy to Production'
                    )
                }

                sh '''
                    set -e

                    echo "Deploying ${DOCKERHUB_REPO}:${IMAGE_TAG} to production"

                    ssh ubuntu@${PRODUCTION_HOST} \
                        "sudo docker pull ${DOCKERHUB_REPO}:${IMAGE_TAG}"

                    ssh ubuntu@${PRODUCTION_HOST} \
                        "sudo docker rm -f jenkins-cicd-app || true"

                    ssh ubuntu@${PRODUCTION_HOST} \
                        "sudo docker run -d \
                        --restart unless-stopped \
                        --name jenkins-cicd-app \
                        -p 5000:5000 \
                        -e APP_ENV=production \
                        -e APP_VERSION=${IMAGE_TAG} \
                        ${DOCKERHUB_REPO}:${IMAGE_TAG}"

                    echo "Checking production application health..."

                    printf '%s\n' \
                        'import urllib.request' \
                        'print(urllib.request.urlopen("http://localhost:5000/health").read().decode())' \
                        | ssh ubuntu@${PRODUCTION_HOST} \
                            "sudo docker exec -i jenkins-cicd-app python -"

                    echo "Production deployment successful!"
                '''
            }
        }
    }

    post {
        success {
            echo 'Complete CI/CD pipeline: staging and production deployment successful!'
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}

