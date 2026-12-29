# AWS Jenkins CI/CD Pipeline with Docker and EC2

## Project Overview

This project demonstrates an end-to-end Continuous Integration and Continuous Deployment (CI/CD) pipeline using **Jenkins running inside Docker**, Docker Hub, and three AWS EC2 instances.

The pipeline automatically tests a Flask application, builds a Docker image, pushes it to Docker Hub, deploys it to a staging server, and then waits for manual approval before deploying to production.

## Architecture

```text
                 GitHub Repository
                        |
                        v
                 Jenkins Pipeline
                  (Docker on EC2)
                        |
             +----------+----------+
             |          |          |
             v          v          v
          Checkout    Run Tests   Build Image
                                    |
                                    v
                              Docker Hub
                                    |
                                    v
                            Deploy to Staging
                                    |
                                    v
                              Health Check
                                    |
                                    v
                         Manual Approval Gate
                                    |
                                    v
                           Deploy to Production
                                    |
                                    v
                              Health Check
```

## Technologies Used

- AWS EC2
- Ubuntu 26.04.1 LTS
- Jenkins (Docker-based installation)
- Docker Engine
- Docker Compose
- Python 3.12
- Flask
- Gunicorn
- Pytest
- Docker Hub
- Git and GitHub
- SSH

## AWS Infrastructure

| Server | Purpose | Private IP |
|---|---|---|
| Jenkins EC2 | CI/CD automation | 172.31.9.173 |
| Staging EC2 | Application testing | 172.31.47.163 |
| Production EC2 | Live application | 172.31.43.239 |

Jenkins connects to the staging and production servers through SSH using key-based authentication.

## Application Features

The Flask application provides three endpoints:

| Endpoint | Purpose |
|---|---|
| `/` | Application information |
| `/health` | Application health status |
| `/version` | Application version |

The application uses environment variables to identify its deployment environment and version.

## CI/CD Pipeline Stages

### 1. Checkout
Jenkins retrieves the latest application code and Jenkinsfile from GitHub.

### 2. Run Tests
Pytest executes automated application tests.

**Result:** 3 tests passed.

### 3. Build Docker Image
Jenkins builds a Docker image using the application's Dockerfile.

Image tagging uses the Git commit SHA to identify each build.

### 4. Push to Docker Hub
Jenkins authenticates using stored Jenkins credentials and pushes the image to:

`rizwan70147250/jenkins-cicd-app`

### 5. Deploy to Staging
Jenkins connects to the staging EC2 instance through SSH, pulls the image, replaces the running container, and starts the updated application.

### 6. Staging Health Check
Jenkins verifies the application's `/health` endpoint inside the remote container.

### 7. Manual Production Approval
The pipeline pauses and requests approval before production deployment.

The deployment proceeds only after an authorized user approves it.

### 8. Deploy to Production
After approval, Jenkins deploys the same Docker image to the production EC2 instance.

### 9. Production Health Check
Jenkins verifies the production application's health endpoint.

## Final Deployment Results

**Final successful build:** `94e2ed9`

**Docker image:**
`rizwan70147250/jenkins-cicd-app:94e2ed9`

| Verification | Result |
|---|---|
| GitHub checkout | Successful |
| Automated tests | 3/3 passed |
| Docker image build | Successful |
| Docker Hub push | Successful |
| Staging deployment | Successful |
| Staging health check | Healthy |
| Production approval | Approved |
| Production deployment | Successful |
| Production health check | Healthy |

### Staging Health Response

```json
{
  "environment": "staging",
  "status": "healthy",
  "version": "94e2ed9"
}
```

### Production Health Response

```json
{
  "environment": "production",
  "status": "healthy",
  "version": "94e2ed9"
}
```

## Repository and Docker Image

- **GitHub:** https://github.com/persian-ux/jenkins-cicd-lab
- **Docker Hub:** https://hub.docker.com/r/rizwan70147250/jenkins-cicd-app

## Key DevOps Skills Demonstrated

- Jenkins installation and configuration using Docker
- Jenkins Pipeline as Code
- CI/CD automation
- Docker image building and publishing
- AWS EC2 infrastructure management
- SSH-based remote deployments
- Jenkins credentials management
- Automated testing with Pytest
- Staging and production environments
- Manual production deployment approval
- Application health checks
- Git and GitHub integration

## Future Improvements

- Implement automatic rollback on failed deployments.
- Add Docker image vulnerability scanning.
- Integrate notifications for pipeline success and failure.
- Add automated backups and deployment logs.
- Introduce blue-green or rolling deployments.
- Improve secrets management and deployment security.

## Conclusion

Successfully implemented an end-to-end Jenkins CI/CD pipeline using AWS EC2, Docker, Docker Hub, and GitHub.

The project demonstrates automated testing, containerization, staging deployment, manual production approval, and production deployment with health verification.

**Pipeline Status: SUCCESS**
