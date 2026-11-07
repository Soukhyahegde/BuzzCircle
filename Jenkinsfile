pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        COMPOSE_FILE = 'docker-compose.yml'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                echo 'Source code checked out successfully'
            }
        }

        stage('Validate Docker Compose') {
            steps {
                sh 'docker compose -f "$COMPOSE_FILE" config -q'
                echo 'Docker Compose configuration is valid'
            }
        }

        stage('Build Docker images') {
            steps {
                sh 'docker compose -f "$COMPOSE_FILE" build backend frontend'
            }
        }

        stage('Verify Images') {
            steps {
                sh 'docker images --format "table {{.Repository}}\t{{.Tag}}\t{{.ID}}"'
            }
        }
    }

    post {
        always {
            echo 'Pipeline execution finished'
            sh 'docker compose -f "$COMPOSE_FILE" down --remove-orphans || true'
        }

        success {
            echo 'BuzzCircle CI pipeline completed successfully!'
        }

        failure {
            echo 'BuzzCircle CI pipeline failed. Check the console logs.'
        }
    }
}