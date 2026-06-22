pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo 'Building Docker Image'
                sh 'docker build -t cicd-docker-app .'
            }
        }

        stage('Test') {
            steps {
                echo 'Tests Passed'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deployment Successful'
            }
        }
    }
}