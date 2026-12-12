pipeline {
    agent any

    environment {
        IMAGE_NAME = "aakkeeff/frontend-demo"
        IMAGE_TAG = "$BUILD_NUMBER"
    }

    stages {


        stage('docker build') {
            steps {
                sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .'
            }
        }
        stage('docker login+push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub', passwordVariable: 'pswd', usernameVariable: 'uname')]) {
                    sh 'echo ${pswd} | docker login -u ${uname} --password-stdin'
                }
                
                sh 'docker push ${IMAGE_NAME}:${IMAGE_TAG}'
                sh 'docker logout'
            }
        }
        stage('trigger config pipeline') {
            steps {
                build job: 'frontend-pipeline-1-config', parameters: [string(name: 'IMAGE_TAG', value: '${IMAGE_TAG}')]
            }
        }
        stage('cleaning workspace') {
            steps {
                cleanWs()
            }
        }
    }
}
