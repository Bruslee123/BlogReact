pipeline {
    agent any

    environment {
        BACKEND_IMAGE = "blogreact-backend:jenkins-${BUILD_NUMBER}"
        FRONTEND_IMAGE = "blogreact-frontend:jenkins-${BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Backend Install') {
            steps {
                dir('backend') {
                    sh 'npm ci'
                }
            }
        }

        stage('Backend Test') {
            steps {
                dir('backend') {
                    sh 'npm test'
                }
            }
        }

        stage('Backend Lint') {
            steps {
                dir('backend') {
                    sh 'npm run lint'
                }
            }
        }

        stage('Frontend Install') {
            steps {
                dir('frontend') {
                    sh 'npm ci'
                }
            }
        }

        stage('Frontend Lint') {
            steps {
                dir('frontend') {
                    sh 'npm run lint'
                }
            }
        }

        stage('Frontend Build') {
            steps {
                dir('frontend') {
                    sh 'npm run build'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh """
                        ${tool 'SonarScanner'}/bin/sonar-scanner \
                            -Dsonar.projectKey=BlogReact \
                            -Dsonar.projectName=BlogReact \
                            -Dsonar.sources=backend/src,frontend/src \
                            -Dsonar.sourceEncoding=UTF-8
                    """
                }
            }
        }

        stage('Build Backend Docker Image') {
            steps {
                sh '''
                    docker buildx build \
                        --platform linux/amd64 \
                        --load \
                        -t ${BACKEND_IMAGE} \
                        backend
                '''
            }
        }

        stage('Build Frontend Docker Image') {
            steps {
                sh '''
                    docker buildx build \
                        --platform linux/amd64 \
                        --load \
                        -t ${FRONTEND_IMAGE} \
                        frontend
                '''
            }
        }

            stage('Trivy Backend Image Scan') {
            steps {
                sh '''
                    trivy image \
                        --scanners vuln \
                        --severity HIGH,CRITICAL \
                        --exit-code 1 \
                        ${BACKEND_IMAGE}
                '''
            }
        }

        stage('Trivy Frontend Image Scan') {
            steps {
                sh '''
                    trivy image \
                        --scanners vuln \
                        --severity HIGH,CRITICAL \
                        --exit-code 1 \
                        ${FRONTEND_IMAGE}
                '''
            }
        }

        stage('Tag Images for Nexus') {
            steps {
                sh '''
                    docker tag ${BACKEND_IMAGE} \
                        host.docker.internal:8083/blogreact-backend:jenkins-${BUILD_NUMBER}

                    docker tag ${FRONTEND_IMAGE} \
                        host.docker.internal:8083/blogreact-frontend:jenkins-${BUILD_NUMBER}
                '''
            }
        }

        stage('Push Images to Nexus') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'nexus-docker-creds',
                    usernameVariable: 'NEXUS_USER',
                    passwordVariable: 'NEXUS_PASSWORD'
                )]) {
                    sh '''
                        echo "$NEXUS_PASSWORD" | docker login host.docker.internal:8083 \
                            --username "$NEXUS_USER" --password-stdin

                        docker push host.docker.internal:8083/blogreact-backend:jenkins-${BUILD_NUMBER}
                        docker push host.docker.internal:8083/blogreact-frontend:jenkins-${BUILD_NUMBER}

                        docker logout host.docker.internal:8083
                    '''
                }
            }
        }

    } // Closes stages

    post {
        success {
            echo 'BlogReact CI Pipeline completed successfully!'
        }

        failure {
            echo 'BlogReact CI Pipeline failed. Check the stage logs.'
        }
    }
}
