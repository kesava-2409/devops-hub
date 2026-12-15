pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building DevOps Hub Application'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing DevOps Hub Application'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying DevOps Hub Application'
            }
        }
pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                sh '''
                    set -eu
                    mkdir -p build
                    cp app.txt build/app.txt
                    tar -czf devops-hub-build.tar.gz -C build app.txt

                    echo "BUILD COMPLETED"
                '''
            }
        }

        stage('Test') {
            steps {
                sh '''
                    set -eu
                    test -s build/app.txt
                    grep -q "Welcome to DevOps Hub" build/app.txt

                    echo "TEST PASSED"
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    set -eu
                    DEPLOY_DIR="/tmp/devops-hub-deployment"

                    mkdir -p "$DEPLOY_DIR"
                    cp build/app.txt "$DEPLOY_DIR/app.txt"

                    cmp -s build/app.txt "$DEPLOY_DIR/app.txt"

                    echo "DEPLOYMENT COMPLETED"
                '''
            }
        }
    }

    post {
        success {
            archiveArtifacts artifacts: 'devops-hub-build.tar.gz,build/**',
                             fingerprint: true
        }
    }
}

    }
}