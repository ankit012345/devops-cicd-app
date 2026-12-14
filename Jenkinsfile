
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out source code'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Spring Boot application'
                sh 'chmod +x mvnw'
                sh './mvnw clean package -DskipTests'
            }
        }

        stage('Docker Build') {
            steps {
                echo 'Building Docker image'
                sh 'docker build -t devops-cicd-app:v2 .'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying Spring Boot application'

                sh 'docker rm -f devops-cicd-v2 || true'

                sh 'docker run -d --name devops-cicd-v2 --restart unless-stopped -p 8084:8080 devops-cicd-app:v2'

                sh 'docker ps --filter name=devops-cicd-v2'
            }
        }
    }
}
