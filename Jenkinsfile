
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Source code retrieved from GitHub'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Java application'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing Java application'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                echo 'Performing code quality analysis'
            }
        }
    }
}
