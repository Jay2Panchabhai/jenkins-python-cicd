
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Getting application source code'
            }
        }

        stage('Test') {
            steps {
                sh '''
                    python3 -m venv .venv
                    . .venv/bin/activate
                    pip install -r requirements.txt
                    pytest -v
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t flask-cicd-app:v2 .'
            }
        }

    }
}
