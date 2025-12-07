pipeline {
    agent {
        kubernetes {
            label 'jenkins-agent-k8s'
            yaml """
apiVersion: v1
kind: Pod
metadata:
  labels:
    app: jenkins-agent
spec:
  containers:
  - name: jnlp
    image: jenkins/inbound-agent:latest
    args: ['\$(JENKINS_SECRET)', '\$(JENKINS_NAME)']
    resources:
      requests:
        cpu: "100m"
        memory: "256Mi"
      limits:
        cpu: "500m"
        memory: "1Gi"
  - name: docker
    image: docker:latest
    command: ['cat']
    tty: true
    resources:
      requests:
        cpu: "100m"
        memory: "256Mi"
      limits:
        cpu: "500m"
        memory: "1Gi"
    volumeMounts:
    - name: docker-sock
      mountPath: /var/run/docker.sock
  - name: kubectl
    image: bitnami/kubectl:latest
    command: ['cat']
    tty: true
    resources:
      requests:
        cpu: "100m"
        memory: "256Mi"
      limits:
        cpu: "500m"
        memory: "1Gi"
  volumes:
  - name: docker-sock
    hostPath:
      path: /var/run/docker.sock
"""
        }
    }
    
    environment {
        REGISTRY = credentials('docker-registry-creds')
        DOCKER_IMAGE = "your-registry/sample-webapp:\${BRANCH_NAME}-\${BUILD_NUMBER}"
        KUBE_CONFIG = credentials('kubeconfig')
        GIT_COMMIT = sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
    }
    
    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timeout(time: 30, unit: 'MINUTES')
        disableConcurrentBuilds()
    }
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
                script {
                    currentBuild.displayName = "#\${BUILD_NUMBER} - \${BRANCH_NAME}"
                    currentBuild.description = "Commit: \${GIT_COMMIT}"
                }
            }
        }
        
        stage('Lint and Test') {
            parallel {
                stage('Python Lint') {
                    steps {
                        container('docker') {
                            sh '''
                            echo "Running Python lint checks..."
                            docker run --rm -v $(pwd)/src:/app python:3.11-slim \
                                sh -c "cd /app && pip install flake8 && flake8 . --max-line-length=120"
                            '''
                        }
                    }
                }
                
                stage('YAML Lint') {
                    steps {
                        container('docker') {
                            sh '''
                            echo "Running YAML lint checks..."
                            docker run --rm -v $(pwd):/data cytopia/yamllint manifests/ k8s/ docker-compose.yml
                            '''
                        }
                    }
                }
                
                stage('Dockerfile Lint') {
                    steps {
                        container('docker') {
                            sh '''
                            echo "Running Hadolint on Dockerfile..."
                            docker run --rm -i hadolint/hadolint < Dockerfile
                            '''
                        }
                    }
                }
            }
        }
        
        stage('Build Docker Image') {
            steps {
                container('docker') {
                    script {
                        docker.build(DOCKER_IMAGE)
                    }
                }
            }
        }
        
        stage('Security Scan') {
            steps {
                container('docker') {
                    script {
                        sh """
                        docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
                            aquasec/trivy image --severity HIGH,CRITICAL --no-progress ${DOCKER_IMAGE}
                        """
                    }
                }
            }
        }
        
        stage('Push to Registry') {
            when {
                expression { 
                    env.BRANCH_NAME == 'main' || 
                    env.BRANCH_NAME == 'develop' || 
                    env.BRANCH_NAME.startsWith('release/')
                }
            }
            steps {
                container('docker') {
                    script {
                        docker.withRegistry("https://\${REGISTRY}", 'docker-registry-creds') {
                            docker.image(DOCKER_IMAGE).push()
                            if (env.BRANCH_NAME == 'main') {
                                docker.image(DOCKER_IMAGE).push('latest')
                            }
                        }
                    }
                }
            }
        }
        
        stage('Deploy to Kubernetes') {
            when {
                branch 'main'
            }
            steps {
                container('kubectl') {
                    script {
                        // Write kubeconfig
                        writeFile file: 'kubeconfig.yaml', text: KUBE_CONFIG
                        
                        // Deploy using kustomize
                        sh """
                        kubectl --kubeconfig=kubeconfig.yaml apply -k k8s/
                        
                        # Wait for deployment to be ready
                        kubectl --kubeconfig=kubeconfig.yaml -n sample-webapp \
                            rollout status deployment/sample-webapp --timeout=300s
                        """
                        
                        // Get deployment info
                        sh """
                        kubectl --kubeconfig=kubeconfig.yaml -n sample-webapp \
                            get deployments,services,pods
                        """
                    }
                }
            }
        }
        
        stage('Integration Test') {
            when {
                branch 'main'
            }
            steps {
                container('kubectl') {
                    script {
                        writeFile file: 'kubeconfig.yaml', text: KUBE_CONFIG
                        
                        sh '''
                        # Get service URL
                        SERVICE_IP=$(kubectl --kubeconfig=kubeconfig.yaml -n sample-webapp \
                            get service sample-webapp-service -o jsonpath='{.spec.clusterIP}')
                        
                        # Test endpoints
                        kubectl --kubeconfig=kubeconfig.yaml -n sample-webapp run test \
                            --image=curlimages/curl --restart=Never --rm -i -- \
                            curl -f http://${SERVICE_IP}/health
                        
                        kubectl --kubeconfig=kubeconfig.yaml -n sample-webapp run test \
                            --image=curlimages/curl --restart=Never --rm -i -- \
                            curl -f http://${SERVICE_IP}/version
                        '''
                    }
                }
            }
        }
    }
    
    post {
        always {
            container('docker') {
                script {
                    // Clean up Docker images
                    sh 'docker system prune -f || true'
                }
            }
            
            // Clean workspace
            cleanWs()
        }
        
        success {
            script {
                if (env.BRANCH_NAME == 'main') {
                    emailext (
                        subject: "Pipeline SUCCESS: ${env.JOB_NAME} - ${env.BUILD_NUMBER}",
                        body: """Pipeline ${env.BOB_NAME} - ${env.BUILD_NUMBER} completed SUCCESSFULLY.
                        
                        Branch: ${env.BRANCH_NAME}
                        Commit: ${env.GIT_COMMIT}
                        Build: ${env.BUILD_URL}
                        
                        Application deployed to Kubernetes namespace: sample-webapp
                        Docker Image: ${DOCKER_IMAGE}
                        """,
                        to: 'team@example.com'
                    )
                }
            }
        }
        
        failure {
            script {
                emailext (
                    subject: "Pipeline FAILED: ${env.JOB_NAME} - ${env.BUILD_NUMBER}",
                    body: """Pipeline ${env.JOB_NAME} - ${env.BUILD_NUMBER} FAILED.
                    
                    Branch: ${env.BRANCH_NAME}
                    Commit: ${env.GIT_COMMIT}
                    Build: ${env.BUILD_URL}
                    
                    Please check the Jenkins console output for details.
                    """,
                    to: 'team@example.com'
                )
            }
        }
        
        unstable {
            echo 'Pipeline marked as unstable'
        }
    }
}