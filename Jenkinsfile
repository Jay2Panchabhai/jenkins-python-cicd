
pipeline {
    agent any

    environment {
        AWS_REGION = 'ap-south-1'
        ECR_REPO = '730558614346.dkr.ecr.ap-south-1.amazonaws.com/jenkins-python-cicd'
        IMAGE_TAG = 'v2'
    }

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
                sh 'docker build -t flask-cicd-app:${IMAGE_TAG} .'
            }
        }

        stage('Push to AWS ECR') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'aws-ecr-credentials',
                    usernameVariable: 'AWS_ACCESS_KEY_ID',
                    passwordVariable: 'AWS_SECRET_ACCESS_KEY'
                )]) {
                    sh '''
                        export AWS_DEFAULT_REGION=$AWS_REGION

                        aws ecr get-login-password --region $AWS_REGION |
                        docker login --username AWS --password-stdin $ECR_REPO

                        docker tag flask-cicd-app:$IMAGE_TAG $ECR_REPO:$IMAGE_TAG

                        docker push $ECR_REPO:$IMAGE_TAG
                    '''
                }
            }
        }
    }
}
