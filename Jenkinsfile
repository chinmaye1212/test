pipeline {
    agent any

    environment {
        IMAGE = "localhost:5000/abh-app:${BUILD_NUMBER}"
        PATH = "C:\\Users\\STUDENT\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe;${env.PATH}"
    }

    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Run App') {
            steps { bat 'C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python313\\python.exe app.py' }
        }
        stage('Build Image') {
            steps { bat "docker build -t ${IMAGE} ." }
        }
        stage('Push Image') {
            steps { bat "docker push ${IMAGE}" }
        }
    }
}
