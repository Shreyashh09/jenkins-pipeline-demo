pipeline {
    agent any
    
    environment {
        DOCKER_IMAGE = 'sample-nginx-app'
        DOCKER_TAG = "${BUILD_NUMBER}"
    }
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        
        stage('Build Docker Image') {
            steps {
                dir('sample-app') {
                    script {
                        sh "docker build -t ${DOCKER_IMAGE}:${DOCKER_TAG} ."
                    }
                }
            }
        }
        
        stage('Test Container') {
            steps {
                script {
                    sh "docker run -d -p 8081:80 --name test-container ${DOCKER_IMAGE}:${DOCKER_TAG}"
                    sh 'sleep 5' // Wait for container to start
                    sh 'curl http://localhost:8081 || exit 1'
                    sh 'docker stop test-container && docker rm test-container'
                }
            }
        }
        
        stage('Deploy') {
            steps {
                script {
                    sh "docker run -d -p 8082:80 --name prod-container ${DOCKER_IMAGE}:${DOCKER_TAG}"
                }
            }
        }
    }
    
    post {
        failure {
            sh 'docker ps -a | grep -q test-container && docker rm -f test-container || true'
        }
    }
}