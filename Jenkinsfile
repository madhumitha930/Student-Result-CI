
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/madhumitha930/Student-Result-CI.git'
            }
        }

        stage('Install Dependencies') {
            steps {
               bat '"C:\\Users\\madhu\\AppData\\Local\\Programs\\Python\\Python314\\python.exe" -m pip install pytest'
            }
        }

        stage(' bat '"C:\\Users\\madhu\\AppData\\Local\\Programs\\Python\\Python314\\python.exe" -m pytest -v'') {
            steps {
                bat 'py -m pytest -v'
            }
        }
    }

    post {
        success {
            echo 'All unit tests passed successfully!'
        }

        failure {
            echo 'Unit testing failed. Please fix the errors.'
        }
    }
}
