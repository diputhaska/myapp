pipeline {
    agent any   // Jenkins agent (node) jahan pipeline chalegi

    stages {
        stage('Checkout') {
            steps {
                // GitHub se code pull karne ke liye
                git branch: 'main', url: 'https://github.com/<tumharauser>/<tumhararepo>.git'
            }
        }

        stage('Build') {
            steps {
                // yahan apna build command daalo (Maven/Gradle/npm etc.)
                sh 'echo "Build step chal raha hai"'
            }
        }

        stage('Test') {
            steps {
                // unit tests ya scripts run karne ke liye
                sh 'echo "Running tests..."'
            }
        }

        stage('Deploy') {
            steps {
                // deploy steps ya copy files, docker build, etc.
                sh 'echo "Deploying application..."'
            }
        }
    }

    post {
        always {
            echo 'Pipeline finished'
        }
    }
}
