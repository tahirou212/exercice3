pipeline {
    agent any
    stages {
        stage('Date') {
            steps {
                bat 'date /t && time /t'
            }
        }
        stage('Fichiers') {
            steps {
                bat 'dir'
            }
        }
    }
}
