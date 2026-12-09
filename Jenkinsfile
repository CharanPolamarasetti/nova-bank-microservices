
pipeline {
    agent any

    tools {
        maven 'novabankmaven'
    }

    options {
        timestamps()
        disableConcurrentBuilds()
        timeout(time: 30, unit: 'MINUTES')
    }

    parameters {
        booleanParam(
            name: 'PUBLISH_NEXUS',
            defaultValue: false,
            description: 'Also deploy the jar to Nexus'
        )
    }

    environment {
        AWS_REGION    = 'ap-south-1'
        ECR_REGISTRY  = '285065163560.dkr.ecr.ap-south-1.amazonaws.com'
        CI_ROLE_ARN   = 'arn:aws:iam::285065163560:role/novabank-prod-jenkins-ci'
        GITOPS_REPO   = 'https://github.com/CharanPolamarasetti/nova_bank_GitOps.git'
        GITOPS_BRANCH = 'master'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm

                script {
                    env.TAG = sh(
                        returnStdout: true,
                        script: 'git rev-parse --short=10 HEAD'
                    ).trim()

                    switch (env.BRANCH_NAME) {
                        case 'customer-service':
                            env.SERVICE = 'customer-service'
                            env.ECR_REPOSITORY = 'customer_service'
                            env.GITOPS_VALUES_FILE = 'envs/dev/customer-service.yaml'
                            env.SONAR_PROJECT_KEY = 'novabankcustomer-service'
                            env.SONAR_TOKEN_CREDENTIAL = 'novabankcustomerservicesonartoken'
                            break

                        case 'customer-service':
                            env.SERVICE = 'customer-service'
                            env.ECR_REPOSITORY = 'customer_service'
                            env.GITOPS_VALUES_FILE = 'envs/dev/customer-service.yaml'
                            error('Customer-service SonarQube project key and credential ID must be configured before running this branch.')

                        default:
                            error("Unsupported backend branch: ${env.BRANCH_NAME}")
                    }
                }
            }
        }

        stage('CQA') {
            steps {
                withSonarQubeEnv('novabanksonarqube') {
                    sh '''
                        mvn clean verify sonar:sonar \
                          -Dsonar.projectKey=novabankcustomer-service
                    '''
                }
            }
        }

        stage('Qualitygates') {
            steps {
                waitForQualityGate(
                    abortPipeline: true,
                    credentialsId: 'novabankcustomerservicesonartoken'
                )
            }
        }

        stage('Artifacts & Docker build') {
            parallel {
                stage('Nexus Artifacts') {
                    steps {
                        nexusArtifactUploader artifacts: [[artifactId: 'account-service', classifier: '', file: 'target/account-service-1.0.0.jar', type: 'jar']], credentialsId: 'novabankNexustoken', groupId: 'com.novabank', nexusUrl: '35.154.157.179:8081/', nexusVersion: 'nexus3', protocol: 'http', repository: 'novabank-account-service-repo', version: '1.0.0'
                    }
                }
                stage('Docker') {
                    steps {
                        sh 'docker build --pull -t ${ECR_REGISTRY}/novabank/${ECR_REPOSITORY}:${TAG} .'
                    }
                }
            }
        }

        stage('Trivy Scan') {
            steps {
                sh '''
                    trivy image --severity HIGH,CRITICAL --ignore-unfixed \
                      --format table -o trivy-report.txt \
                      ${ECR_REGISTRY}/novabank/${ECR_REPOSITORY}:${TAG} || true

                    trivy image --severity HIGH,CRITICAL --ignore-unfixed \
                      --exit-code 1 --quiet \
                      ${ECR_REGISTRY}/novabank/${ECR_REPOSITORY}:${TAG}
                '''
            }
            post {
                always {
                    archiveArtifacts artifacts: 'trivy-report.txt',
                                     allowEmptyArchive: true
                }
            }
        }

        stage('Push to ECR') {
            steps {
                sh '''
                    set +x
                    set -eu

                    CREDS=$(aws sts assume-role \
                      --role-arn "${CI_ROLE_ARN}" \
                      --role-session-name "jenkins-${BUILD_NUMBER}" \
                      --query 'Credentials.[AccessKeyId,SecretAccessKey,SessionToken]' \
                      --output text)

                    set -- $CREDS
                    export AWS_ACCESS_KEY_ID="$1"
                    export AWS_SECRET_ACCESS_KEY="$2"
                    export AWS_SESSION_TOKEN="$3"
                    unset CREDS

                    aws ecr get-login-password --region "${AWS_REGION}" |
                      docker login --username AWS --password-stdin "${ECR_REGISTRY}"

                    if aws ecr describe-images \
                      --repository-name "novabank/${ECR_REPOSITORY}" \
                      --image-ids "imageTag=${TAG}" >/dev/null 2>&1; then
                        echo "Image ${TAG} already exists. Skipping push."
                    else
                        docker push "${ECR_REGISTRY}/novabank/${ECR_REPOSITORY}:${TAG}"
                    fi

                    aws ecr describe-image-scan-findings \
                      --repository-name "novabank/${ECR_REPOSITORY}" \
                      --image-id "imageTag=${TAG}" \
                      --query 'imageScanFindings.findingSeverityCounts' \
                      --output json || true
                '''
            }
        }

        stage('Update GitOps (dev)') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'github-gitops',
                        usernameVariable: 'GH_USER',
                        passwordVariable: 'GH_TOKEN'
                    )
                ]) {
                    sh '''
                        set +x
                        set -eu

                        rm -rf gitops

                        git clone --branch "${GITOPS_BRANCH}" \
                          "https://${GH_USER}:${GH_TOKEN}@github.com/CharanPolamarasetti/nova_bank_GitOps.git" \
                          gitops

                        cd gitops

                        git config user.name "jenkins-bot"
                        git config user.email "jenkins-bot@users.noreply.github.com"

                        test -f "${GITOPS_VALUES_FILE}"

                        yq -i '.image.tag = strenv(TAG)' "${GITOPS_VALUES_FILE}"

                        if git diff --quiet; then
                            echo "GitOps already has image tag ${TAG}."
                            exit 0
                        fi

                        git add "${GITOPS_VALUES_FILE}"
                        git commit -m "ci(${SERVICE}): dev -> ${TAG} [build ${BUILD_NUMBER}]"

                        git pull --rebase origin "${GITOPS_BRANCH}"
                        git push origin "HEAD:${GITOPS_BRANCH}"
                    '''
                }
            }
        }
    }

    post {
        always {
            sh 'docker image prune -f || true'
            cleanWs()
        }
    }
}
