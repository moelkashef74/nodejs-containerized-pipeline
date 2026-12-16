pipeline {
    agent any
    environment {
        APP = 'nodejs-app'
        TAG = "v1.${BUILD_NUMBER}"
        REGISTRY = '654654522276.dkr.ecr.us-east-1.amazonaws.com'
    }
    stages {
        stage('build the image') {
            steps {
                sh "docker build -t ${REGISTRY}/${APP}:${TAG} ."
            }
        }
        stage('push to ecr') {
            steps {
                sh "aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin ${REGISTRY}"
                sh "docker push ${REGISTRY}/${APP}:${TAG} "
            }
            
        }
        stage('deploy to eks') {
            steps {
                sh "aws eks update-kubeconfig --region us-east-1 --name my-eks-cluster"
                sh "kubectl run nodejs --image ${REGISTRY}/${APP}:${TAG} || true"
            }
        }
    }
    post {
        always {
            sh """
                docker rmi -f ${REGISTRY}/${APP}:${TAG} || true
                docker image prune -f
                docker builder prune -f --filter "until=24h"
            """
            cleanWs()
            }
        }
        
}
