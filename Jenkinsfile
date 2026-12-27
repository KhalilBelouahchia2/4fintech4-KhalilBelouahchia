pipeline {
    agent any

    parameters {
        booleanParam(
            name: 'PUSH_DOCKERHUB',
            defaultValue: false,
            description: 'Cocher uniquement si tu veux pousser vers Docker Hub (désactivé par défaut pour éviter les blocages réseau)'
        )
    }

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
            when {
                expression { params.PUSH_DOCKERHUB }
            }
            options {
                timeout(time: 4, unit: 'MINUTES')
            }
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

        stage('Deploy to k3s') {
            environment {
                KUBECONFIG = '/var/lib/jenkins/.kube/config'
            }
            steps {
                sh '''
                    set -e
                    IMAGE_SRC="khalilbelouahchia_4fintech4_appgestiondesprojets:latest"
                    IMAGE_K3S="docker.io/khalilbelouahchia/khalilbelouahchia_4fintech4_appgestiondesprojets:latest"
                    TAR_FILE="/tmp/app_jenkins_${BUILD_NUMBER}.tar"

                    docker tag "$IMAGE_SRC" "$IMAGE_K3S"
                    sudo docker save "$IMAGE_K3S" -o "$TAR_FILE"
                    sudo k3s ctr images import "$TAR_FILE"
                    sudo rm -f "$TAR_FILE"

                    kubectl apply -f k8s/mysql-deployment.yaml
                    kubectl apply -f k8s/app-deployment.yaml
                    kubectl rollout restart deployment/app-gestion-projets
                    kubectl rollout status deployment/app-gestion-projets --timeout=360s

                    for i in $(seq 1 12); do
                        CODE=$(curl -s -o /dev/null -w '%{http_code}' http://127.0.0.1:30085/actuator/health || true)
                        echo "Backend healthcheck tentative $i: HTTP $CODE"
                        if [ "$CODE" = "200" ]; then
                            break
                        fi
                        if [ "$i" -eq 12 ]; then
                            exit 1
                        fi
                        sleep 5
                    done
                '''
            }
        }

        stage('Build & Deploy Angular k3s') {
            environment {
                KUBECONFIG = '/var/lib/jenkins/.kube/config'
            }
            steps {
                sh '''
                    set -e
                    FRONT_IMG="docker.io/khalilbelouahchia/angular-frontend:latest"
                    TAR_FILE="/tmp/front_jenkins_${BUILD_NUMBER}.tar"

                    docker build -t "$FRONT_IMG" frontend
                    sudo docker save "$FRONT_IMG" -o "$TAR_FILE"
                    sudo k3s ctr images import "$TAR_FILE"
                    sudo rm -f "$TAR_FILE"

                    kubectl apply -f k8s/frontend-deployment.yaml
                    kubectl rollout restart deployment/angular-frontend
                    kubectl rollout status deployment/angular-frontend --timeout=360s

                    for i in $(seq 1 12); do
                        CODE=$(curl -s -o /dev/null -w '%{http_code}' http://127.0.0.1:30086 || true)
                        echo "Frontend healthcheck tentative $i: HTTP $CODE"
                        if [ "$CODE" = "200" ]; then
                            break
                        fi
                        if [ "$i" -eq 12 ]; then
                            exit 1
                        fi
                        sleep 5
                    done
                '''
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
            sh 'sudo rm -f /tmp/app_jenkins_*.tar /tmp/front_jenkins_*.tar || true'
        }
    }
}
