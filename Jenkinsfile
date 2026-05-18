pipeline {
    agent any

    environment {
        APP_NAME = "aws-devops-war"
        DOCKER_REPO = "bus57790/aws-devops-war"
        IMAGE_TAG = "${BUILD_NUMBER}"
        IMAGE_NAME = "${DOCKER_REPO}:${IMAGE_TAG}"
        ARTIFACTORY_URL = "http://http://18.117.93.171:8081/artifactory"
        K8S_NAMESPACE = "devops"
    }

    stages {

        stage('Checkout Code') {
            steps {
                git branch: 'main',
                    credentialsId: 'github-creds',
                    url: 'https://github.com/bus57790/aws-devops-artifactory-war.git'
            }
        }

        stage('Build WAR File') {
            steps {
                sh '''
                mvn clean package -DskipTests
                ls -lh target/*.war
                '''
            }
        }

        stage('Unit Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('SAST - Source Code Scan') {
            steps {
                sh '''
                trivy fs --scanners vuln,secret,misconfig --severity HIGH,CRITICAL --exit-code 0 .
                '''
            }
        }

        stage('Upload WAR to Artifactory') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'artifactory-creds',
                    usernameVariable: 'ART_USER',
                    passwordVariable: 'ART_PASS'
                )]) {
                    sh '''
                    WAR_FILE=$(ls target/*.war | head -1)

                    curl -u $ART_USER:$ART_PASS \
                      -T $WAR_FILE \
                      $ARTIFACTORY_URL/libs-release-local/$APP_NAME/$BUILD_NUMBER/$APP_NAME.war
                    '''
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                docker build -t $IMAGE_NAME .
                '''
            }
        }

        stage('Container Image Scan') {
            steps {
                sh '''
                trivy image --severity HIGH,CRITICAL --exit-code 0 $IMAGE_NAME
                '''
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                    echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin
                    docker push $IMAGE_NAME
                    '''
                }
            }
        }

        stage('Terraform Init Plan Apply') {
            steps {
                dir('terraform') {
                    sh '''
                    terraform init
                    terraform validate
                    terraform plan -out=tfplan
                    terraform apply -auto-approve tfplan
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                withCredentials([file(credentialsId: 'kubeconfig-file', variable: 'KUBECONFIG_FILE')]) {
                    sh '''
                    export KUBECONFIG=$KUBECONFIG_FILE

                    kubectl create namespace $K8S_NAMESPACE --dry-run=client -o yaml | kubectl apply -f -

                    sed "s|IMAGE_PLACEHOLDER|$IMAGE_NAME|g" k8s/deployment.yaml > k8s/deployment-final.yaml

                    kubectl apply -f k8s/deployment-final.yaml
                    kubectl apply -f k8s/service.yaml

                    kubectl rollout status deployment/$APP_NAME -n $K8S_NAMESPACE
                    kubectl get svc -n $K8S_NAMESPACE
                    '''
                }
            }
        }

        stage('DAST - OWASP ZAP Scan') {
            steps {
                sh '''
                APP_URL=$(kubectl get svc aws-devops-war-service -n devops -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')

                echo "Scanning http://$APP_URL"

                docker run --rm -t owasp/zap2docker-stable zap-baseline.py \
                  -t http://$APP_URL \
                  -r zap-report.html || true
                '''
            }
        }
    }

    post {
        success {
            echo "Pipeline completed successfully."
        }

        failure {
            echo "Pipeline failed. Check Jenkins console logs."
        }
    }
}
