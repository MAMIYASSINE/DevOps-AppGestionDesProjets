pipeline {
    agent any
    tools {
        jdk 'JAVA_HOME'
        maven 'M2_HOME'
    }
    triggers { pollSCM('* * * * *') }

    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Tests unitaires') {
            steps { dir('backend') { sh 'mvn test' } }
            post { always { junit allowEmptyResults: true, testResults: 'backend/target/surefire-reports/*.xml' } }
        }
        stage('Livrable') {
            steps { dir('backend') { sh 'mvn package -DskipTests' } }
            post { success { archiveArtifacts artifacts: 'backend/target/*.jar', fingerprint: true } }
        }
    }
    post {
        failure {
            mail to: 'mamiyassine313@gmail.com',
                 subject: "ÉCHEC : ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                 body: "Le build a échoué.\nDétails : ${env.BUILD_URL}"
        }
    }
}
