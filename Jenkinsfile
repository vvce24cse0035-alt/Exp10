pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "abh-app"
    }

    stages {
        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                bat 'C:\\Users\\nisha\\AppData\\Local\\Programs\\Python\\Python312\\python.exe app.py'
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
           C:\Users\nisha\AppData\Local\Programs\DockerDesktop\resources\bin\docker.exe
            }
        }

        stage('4. Push Image to Registry') {
            steps {
               C:\Users\nisha\AppData\Local\Programs\DockerDesktop\resources\bin\docker.exe
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded!"
        }
    }
}
