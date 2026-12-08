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
                withSonarQubeEnv('SonarQube-Server') {
                    sh """
                        ${tool 'SonarScanner'}/bin/sonar-scanner \
                            -Dsonar.projectKey=blogreact \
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
    }

    post {
        success {
            echo 'BlogReact CI Pipeline completed successfully!'
        }

        failure {
            echo 'BlogReact CI Pipeline failed. Check the stage logs.'
        }
    }
}
