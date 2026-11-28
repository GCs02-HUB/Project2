pipeline {
    agent any

    environment {
        IMAGE_NAME    = 'your-dockerhub-user/gc'
        APP_CONTAINER = 'gc-app'
        HOST_PORT     = '80'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Image') {
            steps {
                script {
                    env.GIT_SHA = sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
                    env.IMAGE_TAG = "${BUILD_NUMBER}-${env.GIT_SHA}"
                }
                sh 'docker build -t $IMAGE_NAME:$IMAGE_TAG .'
            }
        }

        stage('Security Scan') {
            steps {
                sh '''
                    docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
                        aquasec/trivy image --scanners vuln,secret \
                        --severity HIGH,CRITICAL --exit-code 0 $IMAGE_NAME:$IMAGE_TAG
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                                  usernameVariable: 'DH_USER',
                                                  passwordVariable: 'DH_PASS')]) {
                    sh 'echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin'
                    sh 'docker push $IMAGE_NAME:$IMAGE_TAG'
                }
            }
        }

        stage('Deploy') {
            steps {
                script { env.DEPLOY_STARTED = 'true' }
                sh '''
                    # Remember the currently running image, so we can roll back
                    docker inspect -f '{{.Config.Image}}' $APP_CONTAINER > previous_image.txt 2>/dev/null || : > previous_image.txt
                    docker rm -f $APP_CONTAINER 2>/dev/null || true
                    docker run -d --name $APP_CONTAINER --restart unless-stopped \
                        -p $HOST_PORT:8080 --memory=256m --cpus=0.5 \
                        $IMAGE_NAME:$IMAGE_TAG
                '''
            }
        }

        stage('Health Check') {
            steps {
                sh '''
                    STATUS=starting
                    for i in $(seq 1 12); do
                        STATUS=$(docker inspect -f '{{.State.Health.Status}}' $APP_CONTAINER 2>/dev/null || echo starting)
                        [ "$STATUS" = "healthy" ] && break
                        sleep 5
                    done
                    echo "Docker health status: $STATUS"
                    [ "$STATUS" = "healthy" ] || { echo "Container is not healthy"; exit 1; }
                    curl -fsS http://localhost:$HOST_PORT/ > /dev/null
                    echo "App responded successfully"
                '''
            }
        }
    }

    post {
        success {
            echo 'Deployment succeeded'
        }
        failure {
            script {
                if (env.DEPLOY_STARTED == 'true') {
                    echo 'Deployment failed, rolling back to the previous version'
                    sh '''
                        if [ -s previous_image.txt ]; then
                            docker rm -f $APP_CONTAINER 2>/dev/null || true
                            docker run -d --name $APP_CONTAINER --restart unless-stopped \
                                -p $HOST_PORT:8080 --memory=256m --cpus=0.5 \
                                "$(cat previous_image.txt)"
                        else
                            echo "No previous version to roll back to"
                        fi
                    '''
                }
            }
        }
        always {
            sh 'docker logout || true'
        }
    }
}
