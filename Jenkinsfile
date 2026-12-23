pipeline {
    agent any

    stages {
        stage('Server Information') {
            steps {
                sh 'echo "Checking Linux Server"'
                sh 'hostname'
                sh 'uptime'
            }
        }

        stage('Memory Check') {
            steps {
                sh 'free -h'
            }
        }

        stage('Disk Check') {
            steps {
                sh 'df -h'
            }
        }

        // Add this new stage
        stage('Selected Environment') {
            steps {
                echo "Selected environment: ${params.ENVIRONMENT}"
            }
        }
    }
}
