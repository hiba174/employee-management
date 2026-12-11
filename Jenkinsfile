pipeline {
    agent any
    
    
    triggers { githubPush() }

    environment {
        BACKEND_IMAGE = "emp_backend"
        FRONTEND_IMAGE = "emp_frontend"
        DOCKERHUB_CREDENTIALS = "dockerhub-cred"
        BACKEND = "emp_backend"
        FRONTEND = "emp_frontend"
        GIT_REPO = "https://github.com/hiba174/employee-management.git"
    }

    stages {
        stage('Checkout') {
            steps {
                echo "==> Récupération du code source depuis GitHub"
                git branch: 'main', credentialsId: 'github-cred', url: "${GIT_REPO}"
            }
        }

        stage('Tests unitaires - Spring Boot') {
            steps {
                dir('emp_backend') {
                    bat 'mvnw.cmd -B -Dtest=EmployeeControllerUnitTest test'
                }
            }
        }

        stage('Tests d’intégration - Spring Boot + H2') {
            steps {
                dir('emp_backend') {
                    bat 'mvnw.cmd -B -Dtest=EmployeeControllerIntegrationTest test'
                }
            }
        }

        stage('Package Backend') {
            steps {
                dir('emp_backend') {
                    bat 'mvnw.cmd -B -DskipTests package'
                }
            }
        }

        stage('Build Docker Image emp -- backend') {
            steps {
                echo "==> Build de l'image Docker locale"
                bat "docker build -t ${BACKEND_IMAGE}:latest ${BACKEND}"
            }
        }
                
        stage('Build Docker Image emp -- frontend') {
            steps {
                echo "==> Build de l'image Docker locale"
                bat "docker build -t ${FRONTEND_IMAGE}:latest ${FRONTEND}"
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
                        // Utilisation de -p pour éviter les problèmes d'espaces sous Windows
                        bat 'docker login -u %DOCKERHUB_USER% -p %DOCKERHUB_PASS%'
                        bat "docker tag ${BACKEND_IMAGE}:latest %DOCKERHUB_USER%/${BACKEND_IMAGE}:latest"
                        bat "docker push %DOCKERHUB_USER%/${BACKEND_IMAGE}:latest"
                        bat "docker logout"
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
                        // Utilisation de -p pour éviter les problèmes d'espaces sous Windows
                        bat 'docker login -u %DOCKERHUB_USER% -p %DOCKERHUB_PASS%'
                        bat "docker tag ${FRONTEND_IMAGE}:latest %DOCKERHUB_USER%/${FRONTEND_IMAGE}:latest"
                        bat "docker push %DOCKERHUB_USER%/${FRONTEND_IMAGE}:latest"
                        bat "docker logout"
                    }
                }
            }
        }

        stage('Déploiement avec Docker Compose') {
            steps {
                dir('.') {
                    bat 'docker compose up -d'
                }
            }
        }
    }

    post {
        always {
            junit testResults: 'emp_backend/target/surefire-reports/*.xml', allowEmptyResults: true
        }
        success {
            echo 'Pipeline terminé : tests validés, images construites et publiées.'
        }
        failure {
            echo 'Pipeline en échec : consulter le stage et les rapports de tests.'
        }
    }
}