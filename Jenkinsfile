pipeline {
    agent any

    triggers {
        githubPush()
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out my source code now'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Build stage now started'
                sh 'echo Building my application...'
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
