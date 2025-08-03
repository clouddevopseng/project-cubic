pipeline {
    agent any

    environment {
        DEV_SERVER = 'test.example.com'
        DEPLOY_PATH = '/var/www/dev-app'
        SSH_CREDENTIALS_ID = 'jenkins-ssh-key'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out source code...'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building the application...'
                // Example for Node.js
                sh 'npm install'
                sh 'npm run build'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests...'
                // Example test command
                sh 'npm test'
            }
        }

        stage('Deploy to Dev') {
            steps {
                echo "Deploying to development server: ${DEV_SERVER}"
                sshagent([SSH_CREDENTIALS_ID]) {
                    sh """
                        ssh -o StrictHostKeyChecking=no user@${DEV_SERVER} 'mkdir -p ${DEPLOY_PATH}'
                        scp -r ./build/* user@${DEV_SERVER}:${DEPLOY_PATH}
                    """
                }
            }
        }
    }

    post {
        success {
            echo 'Deployment to dev successful!'
        }
        failure {
            echo 'Deployment failed.'
        }
    }
}

