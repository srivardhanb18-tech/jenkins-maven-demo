
pipeline {
    agent any

    tools {
        jdk 'Java21'
        maven 'Maven3'
    }

    environment {
        KUBECONFIG = '/var/lib/jenkins/.kube/config'
        PATH = "/usr/local/bin:$PATH"
    }

    options {
        timestamps()
        skipDefaultCheckout(false)
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code...'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Compiling the project...'
                sh 'mvn -B clean compile'
            }
        }

        stage('Test') {
            steps {
                echo 'Running unit tests...'
                sh 'mvn -B test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('Package') {
            steps {
                echo 'Packaging the jar...'
                sh 'mvn -B package -DskipTests'
            }
        }

        stage('Archive') {
            steps {
                echo 'Archiving build artifact...'
                archiveArtifacts artifacts: 'target/bank-demo.jar', fingerprint: true
            }
        }

        stage('Run Demo') {
            steps {
                echo 'Running the packaged application...'
                sh 'java -jar target/bank-demo.jar'
            }
        }

        stage('Docker Build') {
            steps {
                echo 'Building Docker image...'
                sh 'docker build -t banking-system:1.0 .'
            }
        }

        stage('Load Image') {
            steps {
                echo 'Loading image into Minikube...'
                sh 'minikube image load banking-system:1.0'
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                echo 'Deploying banking application...'
                sh '''
                    kubectl delete job banking-system-job --ignore-not-found=true
                    kubectl apply -f banking-job.yaml
                    kubectl wait --for=condition=complete job/banking-system-job --timeout=120s
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                echo 'Checking Kubernetes job logs...'
                sh 'kubectl logs job/banking-system-job'
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check the console output.'
        }
    }
}
