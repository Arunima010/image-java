pipeline {
    agent any

    stages {

        stage('Clone Repository') {
            steps {
                git branch: 'main', url: 'https://github.com/your-username/java-docker-app.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t java-app .'
            }
        }

        stage('Run Container') {
            steps {
                sh 'docker rm -f java-container || true'
                sh 'docker run --name java-container java-app'
            }
        }

        stage('Verify Output') {
            steps {
                sh 'docker logs java-container'
            }
        }
    }
}
