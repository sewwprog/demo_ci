#!groovy

pipeline {
    agent any

    environment {
        IMAGE_NAME = "demo_ci/website"
        TELEGRAM_BOT_TOKEN = credentials('TELEGRAM_TOKEN')
        TELEGRAM_CHAT_ID = credentials('CHAT_ID')
    }

    stages {
        stage("Build website image") {
            steps {
                echo 'Building Demosite image ...'
                sh """
                    docker build --no-cache -t ${IMAGE_NAME}:${env.BUILD_NUMBER} .
                """
            }
        }

        stage("Deploy Demo site") {
            steps {
                echo "Deploying Demo site ..."
                sh """
                    docker stop website || true
                    docker rm website || true
                    docker run -d --name website --restart=always -p 127.0.0.1:80:80 ${IMAGE_NAME}:${env.BUILD_NUMBER}
                    docker image prune -f
                """
            }
        }
    }

    post {
        always {
            script {
                def message = currentBuild.currentResult == 'SUCCESS' ?
                    "✅ Build completed: ${env.JOB_NAME} #${env.BUILD_NUMBER}" :
                    "❌ Build failed: ${env.JOB_NAME} #${env.BUILD_NUMBER}"

                withEnv(["BUILD_MESSAGE=${message}"]) {
                    sh '''
                        set +x
                        curl --fail -sS -X POST \
                          "https://api.telegram.org/bot${TELEGRAM_BOT_TOKEN}/sendMessage" \
                          --data-urlencode "chat_id=${TELEGRAM_CHAT_ID}" \
                          --data-urlencode "text=${BUILD_MESSAGE}" \
                          -o /dev/null
                    '''
                }
            }
        }
    }
}
