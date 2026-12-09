
pipeline {
    agent any

    tools {
        maven 'novabankmaven'
    }

    environment {
        AWS_REGION = 'ap-south-1'
        AWS_customer = '285065163560'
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

        stage('Configure Service') {
            steps {
                script {
                    def services = [
                        'customer-service': [
                            repo: 'novabank/customer_service',
                            sonar: 'novabank-customer-service',
                            artifact: 'customer-service'
                        ],
                        'customer-service': [
                            repo: 'novabank/customer_service',
                            sonar: 'novabank-customer-service',
                            artifact: 'customer-service'
                        ],
                        'frontend': [
                            repo: 'novabank/novabank_frontend',
                            sonar: 'novabank-frontend',
                            artifact: 'novabank-frontend'
                        ]
                    ]

                    def service = services[env.BRANCH_NAME]

                    if (!service) {
                        error "Unsupported branch: ${env.BRANCH_NAME}"
                    }

                    env.ECR_REPO = "${env.ECR_REGISTRY}/${service.repo}"
                    env.SONAR_PROJECT_KEY = service.sonar
                    env.ARTIFACT_ID = service.artifact
                }
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('novabanksonarqube') {
                    sh 'mvn clean verify sonar:sonar -Dsonar.projectKey=$SONAR_PROJECT_KEY'
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate(
                        abortPipeline: true,
                        credentialsId: 'novabankcustomerservicesonartoken'
                    )
                }
            }
        }

        stage('Artifacts & Docker Build') {
            parallel {
                stage('Nexus Artifacts') {
                    steps {
                        nexusArtifactUploader(
                            artifacts: [[
                                artifactId: "${ARTIFACT_ID}",
                                classifier: '',
                                file: "target/${ARTIFACT_ID}-1.0.0.jar",
                                type: 'jar'
                            ]],
                            credentialsId: 'novabankNexustoken',
                            groupId: 'com.novabank',
                            nexusUrl: '35.154.157.179:8081/',
                            nexusVersion: 'nexus3',
                            protocol: 'http',
                            repository: 'novabank-customer-service-repo',
                            version: '1.0.0'
                        )
                    }
                }

                stage('Docker Build') {
                    steps {
                        sh 'docker build --tag $ECR_REPO:$BUILD_NUMBER .'
                    }
                }
            }
        }

        stage('Image Scan') {
            steps {
                sh '''
                    trivy image \
                      --severity HIGH,CRITICAL \
                      --exit-code 0 \
                      -f table \
                      -o ${BRANCH_NAME}-trivy.txt \
                      $ECR_REPO:$BUILD_NUMBER
                '''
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
