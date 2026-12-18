
pipeline {
    agent any

    parameters {
        choice(
            name: 'DEPLOY_ENV',
            choices: ['Development', 'Testing', 'Production'],
            description: 'Select deployment environment'
        )
    }

    environment {
        APP_NAME = 'DevOps Hub'
        APP_VERSION = '2.0'
    }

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
                    grep -iq "welcome to devops hub" build/app.txt
                    echo "TEST PASSED"
                '''
            }
        }

        stage('Credentials Demo') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'devops-demo-credentials',
                        usernameVariable: 'DEMO_USERNAME',
                        passwordVariable: 'DEMO_PASSWORD'
                    )
                ]) {
                    sh '''
                        set +x
                        set -eu
                        test -n "$DEMO_USERNAME"
                        test -n "$DEMO_PASSWORD"
                        echo "Credentials loaded successfully"
                        echo "Secret values are not displayed"
                    '''
                }
            }
        }

        stage('Failure Demo') {
            steps {
                sh 'exit 1'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    set +x
                    set -eu

                    echo "Application: $APP_NAME"
                    echo "Version: $APP_VERSION"
                    echo "Environment: $DEPLOY_ENV"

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
            echo 'Pipeline completed successfully.'

            archiveArtifacts artifacts: 'devops-hub-build.tar.gz,build/**',
                             fingerprint: true
        }

        failure {
            echo 'Pipeline failed. Please check Console Output.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
