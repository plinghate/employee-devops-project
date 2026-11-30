pipeline {
    agent any

    tools {
        maven 'Maven3'
    }

    environment {
        DOCKER_USER     = 'YOUR_DOCKERHUB_USER'
        IMAGE_NAME      = 'spring-demo'
        IMAGE_TAG       = "${BUILD_NUMBER}"
        FULL_IMAGE      = "${DOCKER_USER}/${IMAGE_NAME}:${IMAGE_TAG}"
        SONAR_PROJECT   = 'spring-demo'
    }

    stages {
        stage('1. Git Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/YOUR_GITHUB_USER/devops-spring-demo.git'
            }
        }

        stage('2. Maven Build & Test') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('3. SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube-Server') {
                    sh """
                        mvn sonar:sonar \
                        -Dsonar.projectKey=${SONAR_PROJECT} \
                        -Dsonar.projectName=${SONAR_PROJECT}
                    """
                }
            }
        }

        stage('4. Docker Build') {
            steps {
                sh "docker build -t ${FULL_IMAGE} ."
            }
        }

        stage('5. Trivy Image Scan') {
            steps {
                // Scans for HIGH/CRITICAL OS & library vulnerabilities; set --exit-code 1 to fail build on findings
                sh "trivy image --severity HIGH,CRITICAL --exit-code 0 ${FULL_IMAGE}"
            }
        }

        stage('6. Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_HUB_USER', passwordVariable: 'DOCKER_HUB_PASS')]) {
                    sh """
                        echo "\$DOCKER_HUB_PASS" | docker login -u "\$DOCKER_HUB_USER" --password-stdin
                        docker push ${FULL_IMAGE}
                        docker logout
                    """
                }
            }
        }

        stage('7. Deploy to Kubernetes') {
            steps {
                sh """
                    sed -i 's|YOUR_DOCKERHUB_USER/spring-demo:BUILD_TAG|${FULL_IMAGE}|g' k8s-deployment.yaml
                    kubectl apply -f k8s-deployment.yaml
                    kubectl rollout status deployment/spring-demo-deployment
                """
            }
        }
    }

    post {
        always {
            sh "docker rmi ${FULL_IMAGE} || true"
        }
    }
}
