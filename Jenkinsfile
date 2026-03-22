pipeline {
    agent any

    tools {
        jdk 'JDK'
    }

    stages {
        stage('Build') {
            steps {
                sh './gradlew clean build'
            }
        }
    }
}
