pipeline {
    agent any

    environment {
        AWS_REGION = 'ap-south-1'
        ECR_REGISTRY = '285065163560.dkr.ecr.ap-south-1.amazonaws.com'
    }

    stages {
        stage('Clean Workspace') {
            steps {
                cleanWs()
            }
        }

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Configure ECR') {
            steps {
                script {
                    def repositories = [
                        'account-service': 'novabank/account_service',
                        'customer-service': 'novabank/customer_service',
                        'frontend': 'novabank/novabank_frontend'
                    ]

                    if (!repositories.containsKey(env.BRANCH_NAME)) {
                        error "Unsupported branch: ${env.BRANCH_NAME}"
                    }

                    env.ECR_REPO = "${env.ECR_REGISTRY}/${repositories[env.BRANCH_NAME]}"
                }
            }
        }

        // Keep your existing account-service and customer-service
        // build and SonarQube stages here, with branch-specific when conditions.

        stage('Frontend Build') {
            when {
                branch 'frontend'
            }
            steps {
                sh 'tar -czvf frontend-app.tgz src/'
            }
        }

        stage('Frontend SonarQube Analysis') {
            when {
                branch 'frontend'
            }
            steps {
                script {
                    def scannerHome = tool 'novabankfrontendsonar'

                    withSonarQubeEnv('novabanksonarqube') {
                        sh """
                            ${scannerHome}/bin/sonar-scanner \
                            -Dsonar.projectKey=novabank-frontend \
                            -Dsonar.sources=src/
                        """
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                script {
                    def credential = env.BRANCH_NAME == 'frontend' ?
                        'novabankfrontendsonartoken' :
                        'YOUR_SERVICE_SONAR_TOKEN_CREDENTIAL_ID'

                    timeout(time: 5, unit: 'MINUTES') {
                        waitForQualityGate(
                            abortPipeline: true,
                            credentialsId: credential
                        )
                    }
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build --tag $ECR_REPO:$BUILD_NUMBER .'
            }
        }

        stage('Image Scan') {
            steps {
                sh """
                    trivy image \
                    --severity HIGH,CRITICAL \
                    --exit-code 0 \
                    -f table \
                    -o ${BRANCH_NAME}-trivy.txt \
                    $ECR_REPO:$BUILD_NUMBER
                """
            }
            post {
                always {
                    archiveArtifacts artifacts: '*-trivy.txt',
                                     allowEmptyArchive: true
                }
            }
        }

        stage('Push to ECR') {
            steps {
                sh '''
                    aws ecr get-login-password --region $AWS_REGION |
                    docker login --username AWS --password-stdin $ECR_REGISTRY

                    docker push $ECR_REPO:$BUILD_NUMBER
                '''
            }
        }
    }
}
