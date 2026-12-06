pipeline {
    agent any
    tools {
        jdk 'JAVA_HOME'
        maven 'M2_HOME'
    }
    environment {
        IMAGE = 'yassinemami/backend'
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
       stage('SonarQube') {
            steps {
                dir('backend') {
                withSonarQubeEnv('SonarQube') {
                        sh 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:sonar'
                    }
                }
            }
        }
        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') { waitForQualityGate abortPipeline: true }
            }
        }
        stage('Livrable') {
            steps { dir('backend') { sh 'mvn package -DskipTests' } }
            post { success { archiveArtifacts artifacts: 'backend/target/*.jar', fingerprint: true } }
        }
        stage('Build image Docker') {
            steps { dir('backend') { sh 'docker build -t $IMAGE:$BUILD_NUMBER -t $IMAGE:latest .' } }
        }
        stage('Push DockerHub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
                    sh 'echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin'
                    sh 'docker push $IMAGE:$BUILD_NUMBER'
                    sh 'docker push $IMAGE:latest'
                }
            }
            post { always { sh 'docker logout' } }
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
