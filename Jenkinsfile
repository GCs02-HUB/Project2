pipeline {
    agent any

    environment {
        AWS_REGION    = 'us-east-1'
        ECR_REGISTRY  = '277396470764.dkr.ecr.us-east-1.amazonaws.com'
        IMAGE_NAME    = '277396470764.dkr.ecr.us-east-1.amazonaws.com/gc-project/gc-app'
        APP_CONTAINER = 'gc-app'
        HOST_PORT     = '80'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

       stage('Load Config') {
            steps {
                configFileProvider([configFile(fileId: 'db4c1140-af5c-4656-b93c-4c283a8f1b2a', variable: 'GC_ENV_FILE')]) {
                    script {
                        readProperties(file: env.GC_ENV_FILE).each { k, v -> env[k] = v }
                    }
                }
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

        stage('Push to ECR') {
            steps {
                sh '''
                    aws ecr get-login-password --region $AWS_REGION | \
                        docker login --username AWS --password-stdin $ECR_REGISTRY
                    docker push $IMAGE_NAME:$IMAGE_TAG
                '''
            }
        }

        stage('Deploy to EC2') {
            steps {
                script { env.DEPLOY_STARTED = 'true' }
                sh '''
                    # Remember the currently running image, so we can roll back
                    docker inspect -f '{{.Config.Image}}' $APP_CONTAINER > previous_image.txt 2>/dev/null || : > previous_image.txt

                    # Log in to ECR and pull the new image from it
                    aws ecr get-login-password --region $AWS_REGION | \
                        docker login --username AWS --password-stdin $ECR_REGISTRY
                    docker pull $IMAGE_NAME:$IMAGE_TAG

                    # Replace the running container with the new one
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