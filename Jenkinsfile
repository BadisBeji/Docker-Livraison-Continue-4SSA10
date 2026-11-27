pipeline {
    agent any

    tools {
        jdk 'JAVA_HOME'
        maven 'M2_HOME'
    }

    environment {
        DOCKER_REGISTRY = 'localhost:5000'
        IMAGE_TAG       = "${env.BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/BadisBeji/Docker-Livraison-Continue-4SSA10.git'
            }
        }

        stage('Build Backend (Maven)') {
            steps {
                dir('backend') {
                    sh 'mvn clean package -DskipTests'
                }
            }
        }

        stage('Build Docker Images') {
            steps {
                sh 'docker compose build'
            }
        }

        stage('Push Docker Images') {
            steps {
                sh 'docker compose push backend frontend'
            }
        }

        stage('Deploy (Docker Compose)') {
            steps {
                sh 'docker compose up -d'
            }
        }

        stage('Vérification') {
            steps {
                sh 'sleep 30'
                sh 'docker compose ps'
                sh 'curl -sf http://localhost:4200 > /dev/null && echo "Frontend OK"'
                sh 'curl -sf http://localhost:4200/api/projet/all && echo "\nBackend OK (via Nginx)"'
            }
        }
    }

    post {
        success {
            echo 'Pipeline CD réussi : images construites, poussées et stack déployée'
        }
        failure {
            echo 'Échec du pipeline'
        }
    }
}
