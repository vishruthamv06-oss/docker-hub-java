
pipeline {

    agent any

    tools {
        jdk 'JDK 25'
        maven 'Maven-3.10'
    }

    environment {
        DOCKER_IMAGE = 'vish2006/dockerhub-java-app'
        DOCKER_TAG = 'latest'
    }

    stages {

        stage('GitHub Checkout') {
            steps {
                git branch: 'main',
                url: 'https://github.com/vishruthamv06-oss/docker-hub-java.git'
            }
        }

        stage('Maven Build') {
            steps {
                bat 'mvn clean package'
            }
        }

        stage('Test') {
            steps {
                echo 'Java application build completed.'
            }
        }

        stage('Docker Image Build') {
            steps {
                bat 'docker build -t %DOCKER_IMAGE%:%DOCKER_TAG% .'
            }
        }

        stage('Docker Hub Login and Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials1',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    bat '''
                    echo %DOCKER_PASS% | docker login -u %DOCKER_USER% --password-stdin
                    docker push %DOCKER_IMAGE%:%DOCKER_TAG%
                    docker logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Docker Image Successfully Pushed to Docker Hub!'
        }

        failure {
            echo 'Pipeline Failed!'
        }
    }
}
