pipeline {
    agent any

    environment {
        IMAGE_NAME = "flask-app"
        COMPOSE_FILE = "docker-compose.yml"
    }

    stages {

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME .'
            }
        }

        stage('Deploy with Docker Compose') {
            steps {
                sh '''
                docker-compose down --volumes --remove-orphans || true
                docker system prune -f
                docker-compose up -d --build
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
