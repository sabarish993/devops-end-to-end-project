pipeline {
    agent any

    environment {
        IMAGE_NAME = "mattyfat/devops-project"
        IMAGE_TAG = "v1"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Docker Version') {
            steps {
                sh 'docker version'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME:$IMAGE_TAG app'
            }
        }

        stage('List Images') {
            steps {
                sh 'docker images'
            }
        }
    }
}
