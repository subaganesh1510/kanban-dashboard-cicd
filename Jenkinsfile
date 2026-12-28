
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Kanban Dashboard source code is ready'
            }
        }

        stage('Verify Environment') {
            steps {
                sh 'echo "Jenkins is executing successfully"'
                sh 'pwd'
                sh 'ls -la'
            }
        }
    }

    post {
        success {
            echo 'Jenkins pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check the console output.'
        }
    }
}
