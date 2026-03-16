pipeline {
    agent any

    environment {
        DOCKERHUB_USERNAME = credentials('dockerhub-username')
        DOCKERHUB_TOKEN    = credentials('dockerhub-token')
        IMAGE_NAME         = "${DOCKERHUB_USERNAME}/portfolio"
        IMAGE_TAG          = "${BUILD_NUMBER}"
        SONAR_TOKEN        = credentials('sonar-token')
        SONAR_HOST_URL     = 'http://localhost:9000'
        GIT_MANIFEST_REPO  = 'https://github.com/Nithish-ponnusamy/Portfolio_cloud-manifests.git'
        GIT_CRED_ID        = 'github-token'
    }

    tools {
        nodejs 'NodeJS-18'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    credentialsId: env.GIT_CRED_ID,
                    url: 'https://github.com/Nithish-ponnusamy/Portfolio_cloud.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm ci'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh """
                        npx sonar-scanner \
                          -Dsonar.projectKey=portfolio \
                          -Dsonar.projectName=Portfolio \
                          -Dsonar.sources=src \
                          -Dsonar.host.url=${SONAR_HOST_URL} \
                          -Dsonar.login=${SONAR_TOKEN}
                    """
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Tests') {
            steps {
                sh 'npm test -- --watchAll=false --passWithNoTests --coverage'
            }
        }

        stage('Build') {
            steps {
                sh 'npm run build'
            }
        }

        stage('Docker Build & Push') {
            steps {
                script {
                    sh "echo ${DOCKERHUB_TOKEN} | docker login -u ${DOCKERHUB_USERNAME} --password-stdin"
                    sh "docker build -t ${IMAGE_NAME}:${IMAGE_TAG} -t ${IMAGE_NAME}:latest ."
                    sh "docker push ${IMAGE_NAME}:${IMAGE_TAG}"
                    sh "docker push ${IMAGE_NAME}:latest"
                }
            }
        }

        stage('Update Manifest Repo') {
            steps {
                script {
                    withCredentials([string(credentialsId: env.GIT_CRED_ID, variable: 'GIT_TOKEN')]) {
                        sh """
                            rm -rf manifests-repo
                            git clone https://${GIT_TOKEN}@github.com/Nithish-ponnusamy/Portfolio_cloud-manifests.git manifests-repo
                            cd manifests-repo
                            sed -i 's|image: ${IMAGE_NAME}:.*|image: ${IMAGE_NAME}:${IMAGE_TAG}|g' k8s/deployment.yaml
                            git config user.email "jenkins@cicd.local"
                            git config user.name "Jenkins CI"
                            git add k8s/deployment.yaml
                            git commit -m "ci: update image tag to ${IMAGE_TAG} [skip ci]"
                            git push origin main
                        """
                    }
                }
            }
        }
    }

    post {
        success {
            slackSend(
                channel: '#cicd-portfolio',
                color: 'good',
                message: "✅ *Portfolio Build #${BUILD_NUMBER} PASSED*\nImage: `${IMAGE_NAME}:${IMAGE_TAG}`\n<${BUILD_URL}|View Build>"
            )
            emailext(
                subject: "✅ Portfolio Build #${BUILD_NUMBER} Passed",
                body: "Build ${BUILD_NUMBER} succeeded.\nImage pushed: ${IMAGE_NAME}:${IMAGE_TAG}\n\n${BUILD_URL}",
                to: 'your-email@example.com'
            )
        }
        failure {
            slackSend(
                channel: '#cicd-portfolio',
                color: 'danger',
                message: "❌ *Portfolio Build #${BUILD_NUMBER} FAILED*\n<${BUILD_URL}|View Build>"
            )
            emailext(
                subject: "❌ Portfolio Build #${BUILD_NUMBER} Failed",
                body: "Build ${BUILD_NUMBER} failed.\n\nCheck Jenkins: ${BUILD_URL}",
                to: 'your-email@example.com'
            )
        }
        always {
            sh 'docker logout || true'
            cleanWs()
        }
    }
}
