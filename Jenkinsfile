pipeline {
    agent any

    environment {
        DOCKER_REGISTRY = 'registry.gitlab.com/akhileehh/petclinic-devops-project'
        GITLAB_CREDENTIALS = 'gitlab-token'
        AWS_CREDENTIALS = 'aws-credentials'
        AWS_DEFAULT_REGION = 'us-east-1'
        ANSIBLE_SSH_KEY = 'ansible-ssh-key'
        ANSIBLE_INVENTORY = '/var/lib/jenkins/ansible/inventory.ini'
        ANSIBLE_PLAYBOOK_PATH = '/var/lib/jenkins/ansible/playbooks'
    }

    tools {
        maven 'Maven-3.9'
        jdk 'JDK-17'
        ansible 'Ansible-2.9'
    }

    stages {
        stage('Infrastructure Health Check') {
            steps {
                echo ' Checking infrastructure health before deployment...'
                script {
                    try {
                        // Check Kubernetes cluster health
                        sh '''
                            cd /var/lib/jenkins/ansible
                            ansible-playbook -i ${ANSIBLE_INVENTORY} ${ANSIBLE_PLAYBOOK_PATH}/kubernetes-setup.yaml \
                                --tags "health_check" || echo "Health check completed with warnings"
                        '''
                    } catch (Exception e) {
                        echo "Infrastructure check warning: ${e.getMessage()}"
                        echo "Continuing with deployment..."
                    }
                }
            }
        }

        stage('Checkout') {
            steps {
                echo ' Checking out source code...'
                checkout scm
                sh 'ls -la'
            }
        }

        // SEQUENTIAL BUILD STAGES 
        stage('Build Config Server') {
            steps {
                dir('spring-petclinic-config-server') {
                    sh 'mvn clean compile test -DskipTests=false'
                    sh 'mvn package -DskipTests'
                }
            }
        }

        stage('Build Discovery Server') {
            steps {
                dir('spring-petclinic-discovery-server') {
                    sh 'mvn clean compile test -DskipTests=false'
                    sh 'mvn package -DskipTests'
                }
            }
        }

        stage('Build API Gateway') {
            steps {
                dir('spring-petclinic-api-gateway') {
                    sh 'mvn clean compile test -DskipTests=false'
                    sh 'mvn package -DskipTests'
                }
            }
        }

        stage('Build Customers Service') {
            steps {
                dir('spring-petclinic-customers-service') {
                    sh 'mvn clean compile test -DskipTests=false'
                    sh 'mvn package -DskipTests'
                }
            }
        }

        stage('Build Vets Service') {
            steps {
                dir('spring-petclinic-vets-service') {
                    sh 'mvn clean compile test -DskipTests=false'
                    sh 'mvn package -DskipTests'
                }
            }
        }

        stage('Build Visits Service') {
            steps {
                dir('spring-petclinic-visits-service') {
                    sh 'mvn clean compile test -DskipTests=false'
                    sh 'mvn package -DskipTests'
                }
            }
        }

        stage('Build Admin Server') {
            steps {
                dir('spring-petclinic-admin-server') {
                    sh 'mvn clean compile test -DskipTests=false'
                    sh 'mvn package -DskipTests'
                }
            }
        }

        
        stage('Docker Build & Push') {
            steps {
                script {
                    def services = [
                        'spring-petclinic-config-server',
                        'spring-petclinic-discovery-server',
                        'spring-petclinic-api-gateway',
                        'spring-petclinic-customers-service',
                        'spring-petclinic-vets-service',
                        'spring-petclinic-visits-service',
                        'spring-petclinic-admin-server'
                    ]

                    withCredentials([usernamePassword(credentialsId: env.GITLAB_CREDENTIALS, passwordVariable: 'GITLAB_TOKEN', usernameVariable: 'GITLAB_USER')]) {
                        sh 'echo $GITLAB_TOKEN | docker login registry.gitlab.com -u $GITLAB_USER --password-stdin'

                        services.each { service ->
                            echo " Building Docker image for ${service}..."
                            dir(service) {
                                def imageTag = "${env.DOCKER_REGISTRY}/${service}:${env.BUILD_NUMBER}"
                                def latestTag = "${env.DOCKER_REGISTRY}/${service}:latest"

                                sh "docker build -t ${imageTag} -t ${latestTag} ."
                                sh "docker push ${imageTag}"
                                sh "docker push ${latestTag}"

                                // Clean up local images immediately
                                sh "docker rmi ${imageTag} ${latestTag} || true"
                            }
                        }
                    }
                }
            }
        }

        stage('Security Scan') {
            steps {
                echo ' Running Trivy security scans on Docker images...'
                script {
                    def services = [
                        'spring-petclinic-config-server',
                        'spring-petclinic-discovery-server',
                        'spring-petclinic-api-gateway',
                        'spring-petclinic-customers-service',
                        'spring-petclinic-vets-service',
                        'spring-petclinic-visits-service',
                        'spring-petclinic-admin-server'
                    ]

                    withCredentials([usernamePassword(credentialsId: env.GITLAB_CREDENTIALS, passwordVariable: 'GITLAB_TOKEN', usernameVariable: 'GITLAB_USER')]) {
                        // Login to registry for pulling images
                        sh 'echo $GITLAB_TOKEN | docker login registry.gitlab.com -u $GITLAB_USER --password-stdin'

                        services.each { service ->
                            echo " Scanning ${service} for vulnerabilities..."
                            def imageTag = "${env.DOCKER_REGISTRY}/${service}:${env.BUILD_NUMBER}"
                            
                            try {
                                // Pull the image we just built
                                sh "docker pull ${imageTag}"
                                
                                // Run Trivy scan
                                sh """
                                    trivy image --format table --exit-code 0 ${imageTag} > trivy-${service}-${env.BUILD_NUMBER}.txt || true
                                    trivy image --format json --exit-code 0 ${imageTag} > trivy-${service}-${env.BUILD_NUMBER}.json || true
                                    
                                    # Display summary
                                    echo "=== SECURITY SCAN SUMMARY for ${service} ==="
                                    trivy image --format table --severity HIGH,CRITICAL ${imageTag} || true
                                    echo "=== END SUMMARY ==="
                                """
                                
                                // Clean up pulled image
                                sh "docker rmi ${imageTag} || true"
                                
                            } catch (Exception e) {
                                echo "Security scan warning for ${service}: ${e.getMessage()}"
                                echo "Continuing with deployment..."
                            }
                        }
                    }
                    
                    // Archive security reports
                    archiveArtifacts artifacts: 'trivy-*.txt, trivy-*.json', fingerprint: true, allowEmptyArchive: true
                    
                    echo ' Security scanning completed. Reports archived.'
                    echo ' Check build artifacts for detailed vulnerability reports.'
                }
            }
        }

        
        stage('Deploy to Kubernetes') {
            steps {
                echo ' Deploying to Kubernetes using Ansible...'
                script {
                    try {
                        // Create dynamic deployment playbook
                        writeFile file: 'deploy-microservices.yml', text: '''---
- name: Deploy PetClinic Microservices to Kubernetes (Ordered Deployment)
  hosts: kubernetes_servers
  become: no
  tasks:
    # PHASE 1: Config Server (Foundation)
    - name: Deploy Config Server
      shell: kubectl set image deployment/config-server config-server=''' + "${env.DOCKER_REGISTRY}/spring-petclinic-config-server:${env.BUILD_NUMBER}" + ''' -n k3s-manifests
    
    - name: Wait for Config Server rollout
      shell: kubectl rollout status deployment/config-server -n k3s-manifests --timeout=180s
      
    # PHASE 2: Discovery Server (Service Registry)  
    - name: Deploy Discovery Server
      shell: kubectl set image deployment/discovery-server discovery-server=''' + "${env.DOCKER_REGISTRY}/spring-petclinic-discovery-server:${env.BUILD_NUMBER}" + ''' -n k3s-manifests
    
    - name: Wait for Discovery Server rollout
      shell: kubectl rollout status deployment/discovery-server -n k3s-manifests --timeout=180s
      
    # PHASE 3: Business Services (Core Services)
    - name: Deploy Customers Service
      shell: kubectl set image deployment/customers-service customers-service=''' + "${env.DOCKER_REGISTRY}/spring-petclinic-customers-service:${env.BUILD_NUMBER}" + ''' -n k3s-manifests
    
    - name: Wait for Customers Service rollout
      shell: kubectl rollout status deployment/customers-service -n k3s-manifests --timeout=180s
      
    - name: Deploy Vets Service
      shell: kubectl set image deployment/vets-service vets-service=''' + "${env.DOCKER_REGISTRY}/spring-petclinic-vets-service:${env.BUILD_NUMBER}" + ''' -n k3s-manifests
    
    - name: Wait for Vets Service rollout
      shell: kubectl rollout status deployment/vets-service -n k3s-manifests --timeout=180s
      
    - name: Deploy Visits Service
      shell: kubectl set image deployment/visits-service visits-service=''' + "${env.DOCKER_REGISTRY}/spring-petclinic-visits-service:${env.BUILD_NUMBER}" + ''' -n k3s-manifests
    
    - name: Wait for Visits Service rollout
      shell: kubectl rollout status deployment/visits-service -n k3s-manifests --timeout=180s
      
    # PHASE 4: API Gateway (Routes to Business Services)
    - name: Deploy API Gateway
      shell: kubectl set image deployment/api-gateway api-gateway=''' + "${env.DOCKER_REGISTRY}/spring-petclinic-api-gateway:${env.BUILD_NUMBER}" + ''' -n k3s-manifests
    
    - name: Wait for API Gateway rollout
      shell: kubectl rollout status deployment/api-gateway -n k3s-manifests --timeout=180s
      
    # PHASE 5: Admin Server (Monitoring - Needs More Time)
    - name: Deploy Admin Server
      shell: kubectl set image deployment/admin-server admin-server=''' + "${env.DOCKER_REGISTRY}/spring-petclinic-admin-server:${env.BUILD_NUMBER}" + ''' -n k3s-manifests
    
    - name: Wait for Admin Server rollout (Extended timeout)
      shell: kubectl rollout status deployment/admin-server -n k3s-manifests --timeout=420s
      register: rollout_result

    - name: Display deployment status
      debug:
        msg: "Deployment completed successfully: {{ rollout_result.stdout }}"
'''

                        // Execute deployment playbook
                        sh '''
                            cd /var/lib/jenkins/ansible
                            ansible-playbook -i ${ANSIBLE_INVENTORY} ${WORKSPACE}/deploy-microservices.yml
                        '''
                        
                    } catch (Exception e) {
                        echo "Deployment failed: ${e.getMessage()}"
                        error("Kubernetes deployment failed!")
                    }
                }
            }
        }

        
        stage('Post-Deployment Verification') {
            steps {
                echo 'Verifying deployment health...'
                script {
                    sleep(30) // Allow services to stabilize
                    
                    // Create verification script to avoid quoting issues
                    writeFile file: 'verify-deployment.sh', text: '''#!/bin/bash
echo "=== CHECKING PODS STATUS ==="
kubectl get pods -n k3s-manifests
echo "=== CHECKING SERVICES STATUS ==="
kubectl get services -n k3s-manifests  
echo "=== TESTING APPLICATION ACCESSIBILITY ==="
curl -I http://akhileehh.xyz || echo "Application check completed"
'''
                    
                    sh '''
                        cd /var/lib/jenkins/ansible
                        # Copy script to remote server and execute
                        ansible kubernetes_servers -i ${ANSIBLE_INVENTORY} -m copy -a "src=${WORKSPACE}/verify-deployment.sh dest=/tmp/verify-deployment.sh mode=0755"
                        ansible kubernetes_servers -i ${ANSIBLE_INVENTORY} -m shell -a "/tmp/verify-deployment.sh"
                        ansible kubernetes_servers -i ${ANSIBLE_INVENTORY} -m file -a "path=/tmp/verify-deployment.sh state=absent"
                    '''
                }
            }
        }

        
        stage('Rollback on Failure') {
            when {
                expression { currentBuild.result == 'FAILURE' }
            }
            steps {
                echo ' Rolling back to previous version (reverse order)...'
                script {
                    sh '''
                        cd /var/lib/jenkins/ansible
                        ansible kubernetes_servers -i ${ANSIBLE_INVENTORY} -m shell -a "
                            echo 'Starting rollback in reverse order...'
                            kubectl rollout undo deployment/admin-server -n k3s-manifests || true
                            kubectl rollout undo deployment/api-gateway -n k3s-manifests || true
                            kubectl rollout undo deployment/visits-service -n k3s-manifests || true
                            kubectl rollout undo deployment/vets-service -n k3s-manifests || true
                            kubectl rollout undo deployment/customers-service -n k3s-manifests || true
                            kubectl rollout undo deployment/discovery-server -n k3s-manifests || true
                            kubectl rollout undo deployment/config-server -n k3s-manifests || true
                            echo 'Rollback completed'
                        "
                    '''
                }
            }
        }
    }

    
    post {
        always {
            echo ' Cleaning up workspace...'
            cleanWs()
        }
        
        success {
            echo ' Pipeline completed successfully!'
            script {
                // Send success notification (Fixed approach)
                writeFile file: 'success-notification.sh', text: '''#!/bin/bash
echo "DEPLOYMENT SUCCESS: Build #${BUILD_NUMBER} deployed successfully to Kubernetes"
echo "All 7 microservices are now running with latest images"
kubectl get pods -n k3s-manifests
'''
                sh '''
                    cd /var/lib/jenkins/ansible
                    ansible kubernetes_servers -i ${ANSIBLE_INVENTORY} -m copy -a "src=${WORKSPACE}/success-notification.sh dest=/tmp/success-notification.sh mode=0755"
                    ansible kubernetes_servers -i ${ANSIBLE_INVENTORY} -m shell -a "/tmp/success-notification.sh"
                    ansible kubernetes_servers -i ${ANSIBLE_INVENTORY} -m file -a "path=/tmp/success-notification.sh state=absent"
                '''
            }
        }
        
        failure {
            echo ' Pipeline failed! Check logs for details.'
            script {
                // Send failure notification (Fixed shell quoting)
                sh '''
                    cd /var/lib/jenkins/ansible
                    ansible kubernetes_servers -i ${ANSIBLE_INVENTORY} -m shell -a \
                        "echo 'DEPLOYMENT FAILED: Build #${BUILD_NUMBER} failed during deployment'" || true
                '''
            }
        }
        
        unstable {
            echo '  Pipeline completed with warnings.'
        }
    }
}