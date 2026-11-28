pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "mon-app:latest"
        SONAR_HOST_URL = "http://localhost:9000"
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Récupération du code source...'
                checkout scm
            }
        }

        stage('SonarQube Analysis') {
            steps {
                echo 'Analyse SonarQube...'
                withSonarQubeEnv('SonarQube') {
                    sh 'sonar-scanner -Dsonar.projectKey=mon-projet -Dsonar.sources=.'
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Build de l image Docker...'
                sh 'docker build -t $DOCKER_IMAGE .'
            }
        }

        stage('Trivy Scan') {
            steps {
                echo 'Scan Trivy de l image...'
                sh 'trivy image --severity HIGH,CRITICAL $DOCKER_IMAGE || true'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Déploiement...'
                sh 'docker stop mon-app || true'
                sh 'docker rm mon-app || true'
                sh 'docker run -d --name mon-app -p 5000:5000 $DOCKER_IMAGE'
            }
        }
    }

    post {
        always {
            echo 'Pipeline terminé.'
        }
        success {
            echo 'Pipeline réussi ✅'
        }
        failure {
            echo 'Pipeline échoué ❌'
        }
    }
}
