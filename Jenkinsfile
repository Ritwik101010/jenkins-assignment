
pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                echo 'GitHub repository checkout successful'
            }
        }

        stage('Build') {
            steps {
                sh 'echo Building application'
                sh 'echo Build completed successfully'
            }
        }

        stage('Test') {
            steps {
                sh 'echo Running application tests'
                sh 'echo All tests passed'
            }
        }

        stage('Deploy') {
            steps {
                sh 'echo Deploying application'
                sh 'echo Deployment completed successfully'
            }
        }
    }

    post {
        success {
            echo 'Pipeline executed successfully!'
        }
        failure {
            echo 'Pipeline execution failed!'
        }
    }
}
