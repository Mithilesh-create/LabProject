pipeline {
    agent any

    triggers {
        // Checks Git every 5 minutes for changes (fallback if webhooks aren't set up)
        pollSCM('H/5 * * * * *')
    }

    stages {
        stage('Checkout') {
            steps {
                // Automatically pulls the source code from the configured repository
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    // Builds the Docker image using your Dockerfile
                    sh 'docker build -t express-app:${BUILD_NUMBER} .'
                }
            }
        }
    }

    post {
        success {
            echo 'Source code pulled and Docker image built successfully!'
        }
        failure {
            echo 'Pipeline failed. Check the console output.'
        }
    }
}







