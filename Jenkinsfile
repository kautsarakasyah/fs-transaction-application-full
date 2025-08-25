pipeline {
    agent any

    environment {
        DOCKERHUB_CREDENTIALS = credentials('dockerhub-cred')
        TELEGRAM_TOKEN = credentials('telegram-token')
        TELEGRAM_CHAT_ID = credentials('telegram-chatid')
    }

    triggers {
        githubPush() // trigger setiap ada push dari GitHub
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/your-org/your-repo.git'
            }
        }

        stage('Build & Test') {
            parallel {
                stage('Frontend - Next.js') {
                    steps {
                        dir('bni-ewallet-frontend') {
                            sh 'npm install'
                            sh 'npm run build'
                            sh 'npm run test'
                        }
                    }
                }
                stage('GoPay - Spring Boot') {
                    steps {
                        dir('gopay-service') {
                            sh './mvnw clean package -DskipTests'
                        }
                    }
                }
                stage('ShopeePay - Go') {
                    steps {
                        dir('shopeepay-golang') {
                            sh 'go mod tidy'
                            sh 'go build -o shopeepay'
                        }
                    }
                }
            }
        }

        stage('Build & Push Docker Images') {
            parallel {
                stage('Frontend Image') {
                    steps {
                        dir('bni-ewallet-frontend') {
                            sh "docker build -t your-dockerhub/frontend:latest ."
                            sh "echo $DOCKERHUB_CREDENTIALS_PSW | docker login -u $DOCKERHUB_CREDENTIALS_USR --password-stdin"
                            sh "docker push your-dockerhub/frontend:latest"
                        }
                    }
                }
                stage('GoPay Image') {
                    steps {
                        dir('gopay-service') {
                            sh "docker build -t your-dockerhub/gopay:latest ."
                            sh "echo $DOCKERHUB_CREDENTIALS_PSW | docker login -u $DOCKERHUB_CREDENTIALS_USR --password-stdin"
                            sh "docker push your-dockerhub/gopay:latest"
                        }
                    }
                }
                stage('ShopeePay Image') {
                    steps {
                        dir('shopeepay-golang') {
                            sh "docker build -t your-dockerhub/shopeepay:latest ."
                            sh "echo $DOCKERHUB_CREDENTIALS_PSW | docker login -u $DOCKERHUB_CREDENTIALS_USR --password-stdin"
                            sh "docker push your-dockerhub/shopeepay:latest"
                        }
                    }
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh 'kubectl apply -f k8s/'
            }
        }

        stage('Notify Telegram') {
            steps {
                script {
                    def message = "✅ Deployment sukses untuk branch ${env.BRANCH_NAME} pada repo ${env.JOB_NAME}"
                    sh """
                        curl -s -X POST https://api.telegram.org/bot$TELEGRAM_TOKEN/sendMessage \
                        -d chat_id=$TELEGRAM_CHAT_ID \
                        -d text="$message"
                    """
                }
            }
        }
    }

    post {
        failure {
            script {
                def message = "❌ Pipeline GAGAL pada job ${env.JOB_NAME} branch ${env.BRANCH_NAME}"
                sh """
                    curl -s -X POST https://api.telegram.org/bot$TELEGRAM_TOKEN/sendMessage \
                    -d chat_id=$TELEGRAM_CHAT_ID \
                    -d text="$message"
                """
            }
        }
    }
}
