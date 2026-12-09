/*
 * Pipeline CI/CD — Projet DevOps (ESPRIT 4SSA1)
 * Auteur : Marwan Azaiez
 */

pipeline {
    agent any

    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        disableConcurrentBuilds()
        timeout(time: 30, unit: 'MINUTES')
    }

    stages {
        // ------------------------------------------------------------
        // 1. Récupération du code source depuis le dépôt Git
        // ------------------------------------------------------------
        stage('Checkout Git') {
            steps {
                checkout scm
                sh 'git log -1 --pretty=format:"Commit : %h - %s (%an)"'
            }
        }

        // ------------------------------------------------------------
        // 2. Nettoyage du projet  (mvn clean)
        // ------------------------------------------------------------
        stage('Nettoyage') {
            steps {
                dir('backend') {
                    sh 'chmod +x mvnw'
                    sh './mvnw -B -ntp clean'
                }
            }
        }

        // ------------------------------------------------------------
        // 3. Compilation du projet  (mvn compile)
        // ------------------------------------------------------------
        stage('Compilation') {
            steps {
                dir('backend') {
                    sh './mvnw -B -ntp compile'
                }
            }
        }

        // ------------------------------------------------------------
        // 4. Exécution des tests unitaires  (mvn test)
        // ------------------------------------------------------------
        stage('Tests unitaires') {
            steps {
                dir('backend') {
                    sh './mvnw -B -ntp test'
                }
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'backend/target/surefire-reports/*.xml'
                }
            }
        }

        // ------------------------------------------------------------
        // 5. Génération du fichier JAR  (mvn package)
        // ------------------------------------------------------------
        stage('Package JAR') {
            steps {
                dir('backend') {
                    sh './mvnw -B -ntp package -DskipTests'
                }
            }
            post {
                success {
                    sh 'ls -lh backend/target/*.jar'
                }
            }
        }

        // ------------------------------------------------------------
        // 6. Construction de l'image Docker (CD)
        // ------------------------------------------------------------
        stage('Build Docker Image') {
            steps {
                dir('backend') {
                    sh 'docker build -t backend-app:latest .'
                }
            }
        }
    }

    // ------------------------------------------------------------
    // Actions de fin de pipeline
    // ------------------------------------------------------------
    post {
        success {
            archiveArtifacts artifacts: 'backend/target/*.jar', fingerprint: true, allowEmptyArchive: false
            echo '✅ Pipeline CI/CD réussi : JAR généré et image Docker construite.'
        }
        failure {
            echo '❌ Pipeline en échec : consulter les logs de l’étape concernée.'
        }
        cleanup {
            cleanWs()
        }
    }
}
