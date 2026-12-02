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
            emailext(
                to: '1sj24cs011@gmail.com',
                subject: "SUCCESS: ${env.JOB_NAME} - Build #${env.BUILD_NUMBER}",
                body: """
Hello Developer,

Your Jenkins build completed successfully!

Project Name: ${env.JOB_NAME}
Build Number: ${env.BUILD_NUMBER}
Build Status: SUCCESS
Build Duration: ${currentBuild.durationString}
Build URL: ${env.BUILD_URL}
Console Output: ${env.BUILD_URL}console

Regards,
Jenkins Pipeline Notifications
"""
            )
        }

        failure {
            emailext(
                to: '1sj24cs011@gmail.com',
                subject: "FAILURE: ${env.JOB_NAME} - Build #${env.BUILD_NUMBER}",
                body: """
Hello Developer,

Your Jenkins build has FAILED.

Project Name: ${env.JOB_NAME}
Build Number: ${env.BUILD_NUMBER}
Build Status: FAILURE
Build Duration: ${currentBuild.durationString}
Build URL: ${env.BUILD_URL}
Console Output: ${env.BUILD_URL}console

Please check the Jenkins console output for error details.

Regards,
Jenkins Pipeline Notifications
"""
            )
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}