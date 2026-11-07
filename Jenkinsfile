pipeline{
    agent any
    options{
        timestamps()
        disableConcurrentBuilds()
    }

    stages{
        stage('checkout'){
            steps{
                echo 'Source code checked out successfully'
            }
        }
        stage('Validate Docker compose'){
            steps{
                sh 'docker compose config -q'
                echo 'Docker Compose configuration is valid'
            }
        }
        stage('Build Docker images'){
            steps{
                sh 'docker compose build backend frontend'
            }
        }
        stage('Verify Images'){
            steps{
                sh 'docker images'
            }
        }
    }
    post{
        success{
            echo 'BuzzCircle CI pipeline completed successfully!'
        }
        failure{
            echo 'BuzzCircle CI pipeline failed. Check the console logs.'
        }
        always{
            echo 'Pipeline execution finished'
        }
    }
}