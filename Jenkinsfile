pipeline {
    agent any

    environment {
        // Nom local des images
        BACKEND_IMAGE = "emp_backend"
        FRONTEND_IMAGE = "emp_frontend"
        DOCKERHUB_CREDENTIALS = "dockerhub-cred"
        
        // Repo folders
        BACKEND = "emp_backend"
        FRONTEND = "emp_frontend"

        // URL du repo GitHub
        GIT_REPO = "https://github.com/hiba174/employee-management.git"
    }

    stages {

        stage('Checkout') {
            steps {
                echo "==> Récupération du code source depuis GitHub"
                git branch: 'main',
                    credentialsId: 'github-cred',
                    url: "${GIT_REPO}"
            }
        }

        stage('Tests unitaires - Spring Boot') {
            steps {
                dir('emp_backend') {
                    sh 'chmod +x mvnw'
                    sh './mvnw -B -Dtest=EmployeeControllerUnitTest test'
                }
            }
        }

        stage('Tests d’intégration - Spring Boot + H2') {
            steps {
                dir('emp_backend') {
                    sh './mvnw -B -Dtest=EmployeeControllerIntegrationTest test'
                }
            }
        }

        stage('Package Backend') {
            steps {
                dir('emp_backend') {
                    sh './mvnw -B -DskipTests package'
                }
            }
        }

        stage('Build Docker Image emp -- backend') {
            steps {
                echo "==> Build de l'image Docker locale"
                sh 'docker build -t ${BACKEND_IMAGE}:latest ${BACKEND}'            
            }
        }
                
        stage('Build Docker Image emp -- frontend') {
            steps {
                echo "==> Build de l'image Docker locale"
                sh 'docker build -t ${FRONTEND_IMAGE}:latest ${FRONTEND}'
            }
        }
        
        stage('Push Docker Image emp -- backend') {
            steps {
                echo "==> Push de l'image sur Docker Hub (tag: latest)"
                script {
                    withCredentials([usernamePassword(
                        credentialsId: 'dockerhub-cred',
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_PASS'
                    )]) {
                        sh """
                            echo "${DOCKERHUB_PASS}" | docker login -u "${DOCKERHUB_USER}" --password-stdin
                        """
                        sh """
                            docker tag ${BACKEND_IMAGE}:latest ${DOCKERHUB_USER}/${BACKEND_IMAGE}:latest
                            docker push ${DOCKERHUB_USER}/${BACKEND_IMAGE}:latest
                        """
                        sh "docker logout"
                    }
                }
            }
        }

        stage('Push Docker Image emp -- frontend') {
            steps {
                echo "==> Push de l'image sur Docker Hub (tag: latest)"
                script {
                    withCredentials([usernamePassword(
                        credentialsId: 'dockerhub-cred',
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_PASS'
                    )]) {
                        sh """
                            echo "${DOCKERHUB_PASS}" | docker login -u "${DOCKERHUB_USER}" --password-stdin
                        """
                        sh """
                            docker tag ${FRONTEND_IMAGE}:latest ${DOCKERHUB_USER}/${FRONTEND_IMAGE}:latest
                            docker push ${DOCKERHUB_USER}/${FRONTEND_IMAGE}:latest
                        """
                        sh "docker logout"
                    }
                }
            }
        }

        stage('Déploiement avec Docker Compose') {
            steps {
                dir('.') {
                    sh 'docker compose up -d'
                }
            }
        }

    }

    post {
        always {
            junit testResults: 'emp_backend/target/surefire-reports/*.xml',
                  allowEmptyResults: true
        }
        success {
            echo 'Pipeline terminé : tests validés, images construites et publiées.'
        }
        failure {
            echo 'Pipeline en échec : consulter le stage et les rapports de tests.'
        }
    }
}