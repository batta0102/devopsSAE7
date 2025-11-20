pipeline {
    agent any

    stages {
        stage('Checkout from GitHub') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/batta0102/devopsSAE7.git'
            }
        }

        stage('Build with Maven Wrapper') {
            steps {
                // On utilise le wrapper pour que ça fonctionne sur tous les environnements
                sh './mvnw clean package -DskipTests'
            }
        }

        stage('Archive Artifact') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }
    }
}

