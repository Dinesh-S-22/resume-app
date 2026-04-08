pipeline {
    agent any

    environment {
        IMAGE_NAME = "flask-app"
        COMPOSE_FILE = "docker-compose.yml"
    }

    stages {

        stage('Checkout Code') {
            steps {
                git 'https://github.com/YOUR-USERNAME/YOUR-REPO.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME .'
            }
        }

        stage('Deploy with Docker Compose') {
            steps {
                sh '''
                # Stop existing containers (if any)
                docker-compose -f $COMPOSE_FILE down || true

                # Remove old unused images (optional cleanup)
                docker system prune -f

                # Start containers with fresh build
                docker-compose -f $COMPOSE_FILE up -d --build
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'docker ps'
            }
        }
    }

    post {
        success {
            echo '✅ Deployment Successful!'
        }
        failure {
            echo '❌ Deployment Failed!'
        }
    }
}
