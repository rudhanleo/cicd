pipeline {
    agent any
    environment {
        IMAGE = "myapp"
        CONTAINER = "myapp"
    }
    stages {
        stage('Build') {
            steps {
                sh 'docker build -t $IMAGE:$BUILD_NUMBER .'
            }
        }
        stage('Deploy') {
            steps {
                script { env.DEPLOY_STARTED = 'true' }
                sh '''
                  PREV=$(docker inspect -f '{{.Config.Image}}' $CONTAINER 2>/dev/null || echo none)
                  echo $PREV > /var/lib/jenkins/prev_image
                  docker rm -f $CONTAINER || true
                  docker run -d --name $CONTAINER -p 80:80 $IMAGE:$BUILD_NUMBER
                '''
            }
        }
        stage('Health check') {
            steps {
                sh 'sleep 5; curl -f http://localhost:80'
            }
        }
    }
    post {
        failure {
            script {
                if (env.DEPLOY_STARTED == 'true') {
                    sh '''
                      PREV=$(cat /var/lib/jenkins/prev_image)
                      if [ "$PREV" != "none" ]; then
                        docker rm -f $CONTAINER || true
                        docker run -d --name $CONTAINER -p 80:80 $PREV
                        echo "Rolled back to $PREV"
                      fi
                    '''
                }
            }
        }
        cleanup {
            sh 'docker image prune -f'
        }
    }
}
