pipeline{
    agent any
    stages{
        stage('checkout'){
            steps{
                echo 'Getting code from GitHub'
                checkout scm
            }
        }
        stage('Build'){
            steps{
                echo 'Building the code'
                sh 'python3 --version'
            }
        }
        stage('Test'){
            steps{
                echo 'Running tests'
                sh 'python3 -m unittest -v'
            }
        }
    }
    post{
        success{
            echo 'CI Pipeline completed successfully!'
        }
        failure{
            echo 'CI Pipeline failed!'
        }
    }
}