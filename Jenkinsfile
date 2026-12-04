pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "hamza1212111/jenkins-web-app"
        DOCKER_SERVER = "54.252.231.93"
        SCANNER_HOME = tool 'SonarQubeScanner'
    }

    stages {
        stage('1. Checkout Code') {
            steps {
                git branch: 'main', url: 'https://github.com/hamza-fiaz233/Jenkins.git'
            }
        }

        stage('2. SonarQube Code Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh '''
                        ${SCANNER_HOME}/bin/sonar-scanner \
                        -Dsonar.projectKey=jenkins-web-app \
                        -Dsonar.projectName=jenkins-web-app \
                        -Dsonar.sources=.
                    '''
                }
            }
        }

        stage('3. Build & Push Docker Image') {
            steps {
                script {
                    docker.withRegistry('https://index.docker.io/v1/', 'dockerhub-creds') {
                        def appImage = docker.build("${DOCKER_IMAGE}:${BUILD_NUMBER}")
                        appImage.push()
                        appImage.push('latest')
                    }
                }
            }
        }

        stage('4. Deploy to Docker-Server') {
            steps {
                sshagent(['docker-server-ssh']) {
                    sh '''
                        ssh -o StrictHostKeyChecking=no ubuntu@${DOCKER_SERVER} "
                            docker pull ${DOCKER_IMAGE}:latest &&
                            docker stop web-app || true &&
                            docker rm web-app || true &&
                            docker run -d --name web-app --restart always -p 80:80 ${DOCKER_IMAGE}:latest
                        "
                    '''
                }
            }
        }
    }
}
