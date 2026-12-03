pipeline {
    agent any
    tools {
        jdk   'jdk17'
        maven 'maven3'
    }

    options {
        timeout(time: 30, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '15'))
        disableConcurrentBuilds()
        timestamps()
    }

    environment {
        AWS_REGION     = 'us-east-1'
        EKS_CLUSTER    = 'student-eks'
        NAMESPACE      = 'student-demo'
        BACKEND_IMAGE  = "${env.DOCKERHUB_USER}/student-backend"
        FRONTEND_IMAGE = "${env.DOCKERHUB_USER}/student-frontend"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                script {
                    def sha = sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
                    env.IMAGE_TAG = "${env.BUILD_NUMBER}-${sha}"
                    currentBuild.displayName = "#${env.BUILD_NUMBER} ${env.IMAGE_TAG}"
                }
            }
        }

        stage('Maven Build & Test') {
            steps { sh 'mvn -B -f backend/pom.xml clean package' }
            post {
                always  { junit allowEmptyResults: true, testResults: 'backend/target/surefire-reports/*.xml' }
                success { archiveArtifacts artifacts: 'backend/target/*.jar', fingerprint: true }
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                  docker build -f backend/Dockerfile.ci -t $BACKEND_IMAGE:$IMAGE_TAG backend/target
                  docker build -t $FRONTEND_IMAGE:$IMAGE_TAG frontend
                '''
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                 usernameVariable: 'DH_USER', passwordVariable: 'DH_TOKEN')]) {
                    sh '''
                      echo "$DH_TOKEN" | docker login -u "$DH_USER" --password-stdin
                      docker push $BACKEND_IMAGE:$IMAGE_TAG
                      docker push $FRONTEND_IMAGE:$IMAGE_TAG
                    '''
                }
            }
        }

        stage('Deploy with Kustomize') {
            steps {
                withEnv(["KUBECONFIG=${env.WORKSPACE}/.kube/config"]) {
                    sh '''
                      mkdir -p $(dirname $KUBECONFIG)
                      aws eks update-kubeconfig --name $EKS_CLUSTER --region $AWS_REGION --kubeconfig $KUBECONFIG

                      cd kustomize/demo
                      kustomize edit set image shammu191/student-backend=$BACKEND_IMAGE:$IMAGE_TAG
                      kustomize edit set image shammu191/student-frontend=$FRONTEND_IMAGE:$IMAGE_TAG
                      kubectl kustomize . | grep image:

                      kubectl apply -k .
                      kubectl -n $NAMESPACE rollout status statefulset/mysql --timeout=300s
                      kubectl -n $NAMESPACE rollout status deployment/backend --timeout=300s \
                        || { kubectl -n $NAMESPACE rollout undo deployment/backend; exit 1; }
                      kubectl -n $NAMESPACE rollout status deployment/frontend --timeout=180s \
                        || { kubectl -n $NAMESPACE rollout undo deployment/frontend; exit 1; }

                      # smoke test: frontend -> /api -> backend -> MySQL, from inside the cluster
                      kubectl -n $NAMESPACE run smoke-$BUILD_NUMBER --rm -i --restart=Never \
                        --image=curlimages/curl -- curl -sf --max-time 15 http://frontend-service/api/students
                      kubectl -n $NAMESPACE get svc frontend-service
                    '''
                }
            }
        }
    }

    post {
        always {
            sh '''
              docker logout || true
              docker rmi $BACKEND_IMAGE:$IMAGE_TAG $FRONTEND_IMAGE:$IMAGE_TAG || true
            '''
            cleanWs()
        }
    }
}
