pipeline {

    agent any

    stages {

        stage('Checkout') {

            steps {

                echo 'Checking out source code'

            }
        }

        stage('Build') {

            steps {

                sh 'javac App.java'

            }
        }

        stage('Run') {

            steps {

                sh 'java App'

            }
        }

        stage('Archive') {

            steps {

                archiveArtifacts artifacts: '*.class'
            }
        }
    }
}
