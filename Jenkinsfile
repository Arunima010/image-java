pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'arunima010/java-app'
    }

    stages {

        stage('Clone Repo') {
            steps {
                git branch: 'main', url: 'https://github.com/Arunima010/image-java.git'
            }
        }

        stage('Build Image') {
            steps {
                sh 'docker build -t java-app .'
            }
        }

        stage('Tag Image') {
            steps {
                sh 'docker tag java-app $DOCKER_IMAGE:latest'
            }
        }

        stage('Push to DockerHub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'USERNAME',
                    passwordVariable: 'PASSWORD'
                )]) {
                    sh '''
                    echo $PASSWORD | docker login -u $USERNAME --password-stdin
                    docker push $DOCKER_IMAGE:latest
                    '''
                }
            }
        }
    }
}
