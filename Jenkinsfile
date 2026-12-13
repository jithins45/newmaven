pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "jithin93809/newmaven"
        IMAGE_TAG = "build-${BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/jithins45/newmaven.git'
            }
        }

        
stage('Application Build') {
    steps {
        echo 'Building Java application...'
        bat 'mvn clean package'
    }
}

stage('Docker Image Build') {
    steps {
        echo 'Building Docker image...'
        bat 'docker build -t newmaven:1.0 .'
    }
}

stage('Docker Image Verification') {
    steps {
        bat 'docker images'
    }
}

        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_PASSWORD" |
                            docker login -u "$DOCKER_USERNAME" --password-stdin
                        docker push $DOCKER_IMAGE:$IMAGE_TAG
                        docker push $DOCKER_IMAGE:latest
                        docker logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Docker image successfully pushed to Docker Hub!'
        }
        failure {
            echo 'Pipeline failed. Check the Jenkins console output.'
        }
    }
}
