pipeline {
    agent any

    stages {
        stage('Clone Repository') {
            steps {
                git branch: 'main', url: 'https://github.com/BabluuMemes20005/flask-backend.git'
            }
        }
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t flask-backend .'
            }
        }
        stage('Run Docker Container') {
            steps {
                sh 'docker run -d -p 5000:5000 flask-backend'
            }
        }
    }
}
