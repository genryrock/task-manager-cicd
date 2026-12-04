/*
 * Jenkinsfile проекта task-manager-cicd.
 * База: пример из методички (часть 1).
 * Индивидуальное задание, часть 1, вариант 12:
 *   параметризованный запуск с выбором полного или сокращённого набора проверок.
 * Индивидуальное задание, часть 2, вариант 12 (отладка локально перед GitHub Actions):
 *   режим PR_CHECK повторяет проверки отдельного Workflow для Pull Request.
 */
pipeline {
    agent any                       // на стенде с агентом: agent { label 'windows-java21-agent' }

    tools {
        jdk   'jdk21'
        maven 'maven3'
    }

    parameters {
        choice(
            name: 'CHECK_MODE',
            choices: ['FULL', 'QUICK', 'PR_CHECK'],
            description: 'FULL: все тесты, отчёты и JAR; QUICK: только модульные тесты; PR_CHECK: проверки как в Workflow для Pull Request'
        )
    }

    options {
        timestamps()
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '20'))
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Получение исходного кода из Git'
                checkout scm
            }
        }

        stage('Toolchain') {
            steps {
                echo "Режим проверки: ${params.CHECK_MODE}"
                bat 'java -version'
                bat 'mvn -version'
                bat 'git --version'
            }
        }

        // Сокращённый набор: компиляция и модульные тесты (Surefire), без Spring-контекста
        stage('Quick Check (unit tests)') {
            when { expression { params.CHECK_MODE == 'QUICK' } }
            steps {
                bat 'mvn -B -ntp clean test'
            }
        }

        // Полный набор: модульные + интеграционные тесты, JaCoCo, JAR
        stage('Build and Verify') {
            when { expression { params.CHECK_MODE in ['FULL', 'PR_CHECK'] } }
            steps {
                bat 'mvn -B -ntp clean verify'
            }
        }

        stage('Generate Reports') {
            when { expression { params.CHECK_MODE == 'FULL' } }
            steps {
                bat 'mvn -B -ntp surefire-report:report-only'
                bat 'mvn -B -ntp jacoco:report'
            }
        }

        // Аналог отдельного PR-Workflow: проверка, что JAR собран, без публикации
        stage('PR Gate') {
            when { expression { params.CHECK_MODE == 'PR_CHECK' } }
            steps {
                bat 'if not exist target\\task-manager-cicd-1.0.0.jar (echo JAR not found & exit /b 1)'
                echo 'PR-проверка пройдена: изменения можно сливать в main'
            }
        }
    }

    post {
        always {
            junit(
                allowEmptyResults: true,
                testResults: 'target/surefire-reports/TEST-*.xml,target/failsafe-reports/TEST-*.xml'
            )
            archiveArtifacts(
                artifacts: 'target/surefire-reports/**,target/failsafe-reports/**,target/site/**',
                allowEmptyArchive: true
            )
        }
        success {
            script {
                // JAR архивируется только в полном режиме: сокращённая проверка не даёт права на выпуск
                if (params.CHECK_MODE == 'FULL') {
                    archiveArtifacts(artifacts: 'target/task-manager-cicd-1.0.0.jar', fingerprint: true)
                }
            }
            echo "Pipeline выполнен успешно, режим ${params.CHECK_MODE}"
        }
        failure {
            echo 'Pipeline завершился с ошибкой. Изучите Console Output и отчёты.'
        }
        unstable {
            echo 'Pipeline имеет статус UNSTABLE. Проверьте результаты тестирования.'
        }
    }
}
