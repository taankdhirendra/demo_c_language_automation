
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'master',
                url: 'https://github.com/taankdhirendra/demo_c_language_automation.git'
            }
        }

        stage('Compile') {
            steps {
                sh 'gcc -Wall -Wextra main.c -o main'
            }
        }

        stage('Execute') {
            steps {
                sh './main'
            }
        }

        stage('Test') {
            steps {
                sh '''
                    OUTPUT=$(./main)
                    echo "$OUTPUT"

                    if [ "$OUTPUT" = "Welcome to Jenkins CI/CD!" ]; then
                        echo "Test Passed"
                    else
                        echo "Test Failed"
                        exit 1
                    fi
                '''
            }
        }
    }

    post {
        success {
            echo 'C Program Build Successful!'
        }

        failure {
            echo 'C Program Build Failed!'
        }
    }
}
