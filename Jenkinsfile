pipeline {
    agent any

    triggers {
        githubPush()
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out source code now'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Build stage now started successfully'
                sh 'echo Building application...'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests now'
                sh 'echo All tests passed'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploy stage started now'
                sh 'echo Application deployed successfully'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}
