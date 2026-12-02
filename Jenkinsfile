pipeline {
    agent any

    tools { jdk 'jdk17' }          // Jenkins runs on Java 21; the app compiles with JDK 17

    parameters {
        choice(name: 'CLUSTER', choices: ['k3s', 'eks'], description: 'Target cluster')
        string(name: 'EKS_CLUSTER', defaultValue: 'student-eks', description: 'EKS cluster name (eks only)')
        string(name: 'AWS_REGION',  defaultValue: 'us-east-1',  description: 'AWS region (eks only)')
    }

    options {
        timeout(time: 30, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '15'))
        disableConcurrentBuilds()
        timestamps()
    }

    environment {
        NAMESPACE      = 'student-demo'
        BACKEND_IMAGE  = "${env.DOCKERHUB_USER}/student-backend"
        FRONTEND_IMAGE = "${env.DOCKERHUB_USER}/student-frontend"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                script {
                    def shortSha = sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
                    env.IMAGE_TAG = "${env.BUILD_NUMBER}-${shortSha}"
                    currentBuild.displayName = "#${env.BUILD_NUMBER} ${env.IMAGE_TAG} → ${params.CLUSTER}"
                }
                echo "Image tag for this build: ${env.IMAGE_TAG}"
            }
        }

        stage('Maven Build & Test') {
            steps {
                sh 'mvn -B -f backend/pom.xml clean package'
            }
            post {
                always { junit allowEmptyResults: true, testResults: 'backend/target/surefire-reports/*.xml' }
                success { archiveArtifacts artifacts: 'backend/target/*.jar', fingerprint: true }
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                  docker build -f backend/Dockerfile.ci -t $BACKEND_IMAGE:$IMAGE_TAG backend/target
                  docker build -t $FRONTEND_IMAGE:$IMAGE_TAG frontend
                  docker images | grep student-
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

        stage('Render Manifests') {
            steps {
                script {
                    env.SVC_TYPE = (params.CLUSTER == 'eks') ? 'LoadBalancer' : 'NodePort'
                }
                sh '''
                  rm -rf rendered && mkdir rendered
                  cp -r k8s/database k8s/backend k8s/frontend rendered/
                  rm -f rendered/database/secret.yaml       # secret lives only in the cluster
                  sed -i "s|shammu191/student-backend:latest|$BACKEND_IMAGE:$IMAGE_TAG|"   rendered/backend/deployment.yaml
                  sed -i "s|shammu191/student-frontend:latest|$FRONTEND_IMAGE:$IMAGE_TAG|" rendered/frontend/deployment.yaml
                  sed -i "s|type: NodePort|type: $SVC_TYPE|" rendered/frontend/service.yaml
                  grep -h "image:" rendered/*/*.yaml
                '''
                archiveArtifacts artifacts: 'rendered/**/*.yaml'
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                withKube {
                    sh '''
                      kubectl -n $NAMESPACE get secret mysql-secret > /dev/null \
                        || { echo "mysql-secret missing: create it first (Step 4.2)"; exit 1; }

                      kubectl -n $NAMESPACE apply -f rendered/database/
                      kubectl -n $NAMESPACE rollout status statefulset/mysql --timeout=300s

                      kubectl -n $NAMESPACE apply -f rendered/backend/
                      kubectl -n $NAMESPACE rollout status deployment/backend --timeout=300s \
                        || { kubectl -n $NAMESPACE rollout undo deployment/backend; exit 1; }

                      kubectl -n $NAMESPACE apply -f rendered/frontend/
                      kubectl -n $NAMESPACE rollout status deployment/frontend --timeout=180s \
                        || { kubectl -n $NAMESPACE rollout undo deployment/frontend; exit 1; }
                    '''
                }
            }
        }

        stage('Smoke Test') {
            steps {
                withKube {
                    // Calls frontend → /api → backend → MySQL from inside the cluster
                    sh '''
                      kubectl -n $NAMESPACE run smoke-$BUILD_NUMBER --rm -i --restart=Never \
                        --image=curlimages/curl -- curl -sf --max-time 15 http://frontend-service/api/students
                      kubectl -n $NAMESPACE get pods,svc -o wide
                    '''
                }
            }
        }
    }

    post {
        success { echo "Deployed ${env.IMAGE_TAG} to ${params.CLUSTER}" }
        failure { echo "FAILED: ${env.BUILD_URL}console" }
        always {
            sh '''
              docker logout || true
              docker rmi $BACKEND_IMAGE:$IMAGE_TAG $FRONTEND_IMAGE:$IMAGE_TAG || true
            '''
            cleanWs()
        }
    }
}

// Gives kubectl the right cluster login for the chosen approach
def withKube(Closure body) {
    if (params.CLUSTER == 'k3s') {
        withCredentials([file(credentialsId: 'k3s-kubeconfig', variable: 'KUBECONFIG')]) {
            body()
        }
    } else {
        withEnv(["KUBECONFIG=${env.WORKSPACE}/.kube/config"]) {
            sh 'mkdir -p $(dirname $KUBECONFIG) && aws eks update-kubeconfig --name $EKS_CLUSTER --region $AWS_REGION --kubeconfig $KUBECONFIG'
            body()
        }
    }
}
