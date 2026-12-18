pipeline {
    agent any

    triggers {
        // Fastest native Jenkins cron schedule (1 minute). 
        // Combine with a 10-second notifyCommit loop or webhook for faster triggers.
        pollSCM('* * * * *')
    }

    environment {
        IMAGE_NAME = "express-app"
        CONTAINER_NAME = "express-app-container"
        HOST_PORT = "3000"
        CONTAINER_PORT = "3000"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    sh "docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} ."
                }
            }
        }

        stage('Run Container') {
            steps {
                script {
                    // Stop and remove the previous container if it exists so port 3000 is free
                    sh "docker rm -f ${CONTAINER_NAME} || true"
                    
                    // Run the newly built image in the background
                    sh "docker run -d --name ${CONTAINER_NAME} -p ${HOST_PORT}:${CONTAINER_PORT} ${IMAGE_NAME}:${BUILD_NUMBER}"
                }
            }
        }
    }

    post {
        success {
            echo "Deployment complete! App is live at http://localhost:${HOST_PORT}"
        }
        failure {
            echo "Pipeline failed. Check the console output."
        }
    }
}
