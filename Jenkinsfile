pipeline {
    agent any

    environment {
        PATH = "C:\\Users\\admin\\Downloads\\apache-maven-3.10.2-bin\\apache-maven-3.10.2\\bin;${env.PATH}"
    }

    stages {
        stage('Build') {
            steps {
                echo 'Starting Maven Build...'
                bat 'mvn clean package'
            }
        }

        stage('Build Status') {
            steps {
                echo 'Build process completed.'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Project built successfully!'
        }

        failure {
            echo 'FAILURE: Project build failed!'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}