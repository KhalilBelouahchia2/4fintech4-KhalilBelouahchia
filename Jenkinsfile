pipeline {
    agent any
    tools {
        jdk 'JAVA_HOME'
        maven 'M2_HOME'
    }
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/KhalilBelouahchia2/4fintech4-KhalilBelouahchia.git'
            }
        }
        stage('Build Maven') {
            steps {
                dir('backend') {
                    sh 'mvn clean package -DskipTests'
                }
            }
        }
        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    dir('backend') {
                        sh 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.projectKey=4fintech4-KhalilBelouahchia -Dsonar.projectName="4fintech4-KhalilBelouahchia"'
                    }
                }
            }
        }
        stage('Docker Build & Deploy') {
            environment {
                COMPOSE_HTTP_TIMEOUT = '300'
                DOCKER_CLIENT_TIMEOUT = '300'
            }
            steps {
                sh 'docker-compose -p projet-pipeline down || true'
                sh 'docker-compose -p projet-pipeline up -d --build'
            }
        }
        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker tag khalilbelouahchia_4fintech4_appgestiondesprojets:latest "$DOCKER_USER/khalilbelouahchia_4fintech4_appgestiondesprojets:latest"
                        docker push "$DOCKER_USER/khalilbelouahchia_4fintech4_appgestiondesprojets:latest"
                    '''
                }
            }
        }
    }
    post {
        always {
            sh 'docker logout || true'
        }
    }
}
