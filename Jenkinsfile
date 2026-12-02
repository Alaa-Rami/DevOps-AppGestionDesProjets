/*
 * Pipeline CI — Projet DevOps (ESPRIT 4SSA1)
 * Auteur : Marwan Azaiez
 *
 * Enchaînement demandé :
 *   Git Checkout -> Nettoyage -> Compilation -> Tests unitaires -> Génération du JAR
 *
 * On utilise le Maven Wrapper fourni par le projet (backend/mvnw) :
 * il télécharge et utilise Maven 3.9.x, ce qui évite de dépendre de la
 * version de Maven installée sur la machine Jenkins.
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
            post {
                success {
                    echo 'Compilation terminée : classes Java générées dans backend/target/classes'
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
                    // Publie le rapport Surefire dans Jenkins (onglet "Tests")
                    junit allowEmptyResults: true,
                          testResults: 'backend/target/surefire-reports/*.xml'
                }
            }
        }

        // ------------------------------------------------------------
        // 5. Génération du fichier JAR  (mvn package)
        //    Les tests ont déjà été exécutés à l'étape précédente.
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
    }

    post {
        success {
            // Le livrable est conservé par Jenkins après le build
            archiveArtifacts artifacts: 'backend/target/*.jar',
                             fingerprint: true,
                             allowEmptyArchive: false
            echo '✅ Pipeline CI réussi : JAR généré et archivé.'
        }
        failure {
            echo '❌ Pipeline en échec : consulter les logs de l’étape concernée.'
        }
        cleanup {
            // Nettoie l’espace de travail à la fin (optionnel)
            cleanWs()
        }
    }
}
