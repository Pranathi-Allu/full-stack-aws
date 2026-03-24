pipeline {
    agent any

    environment {
        DOCKERHUB_USERNAME = 'allupranathi10'
        REGISTER_NUMBER = '2023bcd0065'
        FRONTEND_IMAGE = "${DOCKERHUB_USERNAME}/${REGISTER_NUMBER}_frontend"
        BACKEND_IMAGE = "${DOCKERHUB_USERNAME}/${REGISTER_NUMBER}_backend"
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/Pranathi-Allu/full-stack-aws.git'
            }
        }

        stage('Build Docker Images') {
            steps {
                sh 'docker build -t $FRONTEND_IMAGE ./frontend'
                sh 'docker build -t $BACKEND_IMAGE ./backend'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh 'echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin'
                    sh 'docker push $FRONTEND_IMAGE'
                    sh 'docker push $BACKEND_IMAGE'
                }
            }
        }
    }

    post {
        always {
            sh 'docker logout'
        }
    }
}
