
pipeline {
    agent any

    environment {
        AWS_REGION = 'ap-south-1'
        AWS_ACCOUNT_ID = '730558614346'
        ECR_REPO = '730558614346.dkr.ecr.ap-south-1.amazonaws.com/jenkins-python-cicd'
        IMAGE_TAG = 'v2'
        EC2_HOST = '43.204.101.76'
        EC2_USER = 'ubuntu'
        SSH_KEY = '/var/lib/jenkins/ec2-demo.pem'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Getting application source code from GitHub'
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
                sh '''
                    docker build -t flask-cicd-app:${IMAGE_TAG} .
                '''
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

        stage('Deploy to EC2') {
            steps {
                sh '''
                    ssh -i $SSH_KEY \
                        -o StrictHostKeyChecking=yes \
                        $EC2_USER@$EC2_HOST '
                            aws ecr get-login-password --region ap-south-1 |
                            sudo docker login --username AWS --password-stdin 730558614346.dkr.ecr.ap-south-1.amazonaws.com

                            sudo docker pull 730558614346.dkr.ecr.ap-south-1.amazonaws.com/jenkins-python-cicd:v2

                            sudo docker stop flask-app || true
                            sudo docker rm flask-app || true

                            sudo docker run -d \
                                --name flask-app \
                                -p 5000:5000 \
                                --restart unless-stopped \
                                730558614346.dkr.ecr.ap-south-1.amazonaws.com/jenkins-python-cicd:v2
                        '
                '''
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
            echo 'Application deployed on EC2.'
        }

        failure {
            echo 'CI/CD Pipeline failed. Check the Console Output.'
        }
    }
}
