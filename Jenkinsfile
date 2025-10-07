pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building Docker image for Dev environment...'
                sh 'docker build -t myapp:dev .'
            }
        }

        stage('Test') {
            steps {
                echo 'Running container for testing...'
                sh 'docker run --rm -d --name myapp-test -p 5000:5000 myapp:dev'
                sh 'sleep 5'
                echo 'Running sample test...'
                sh 'curl http://localhost:5000 || true'
                sh 'docker stop myapp-test'
            }
        }

        stage('Build-Test Image') {
            steps {
                echo 'Building Docker image for Test environment...'
                sh 'docker build -t myapp:test .'
            }
        }

        stage('Archive Artifacts') {
            steps {
                echo 'Archiving Docker images...'
                sh 'docker save myapp:dev -o myapp_dev.tar'
                sh 'docker save myapp:test -o myapp_test.tar'
                archiveArtifacts artifacts: '*.tar', fingerprint: true
            }
        }
    }
}
