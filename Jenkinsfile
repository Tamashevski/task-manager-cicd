pipeline {
    /*
     * Конвейер выполняется на Windows Agent,
     * которому присвоена метка windows-java21-agent.
     */
    agent {
        label 'windows-java21-agent'
    }

    /*
     * Индивидуальное задание № 12:
     * Параметризованный запуск с выбором полного (FULL) или
     * сокращённого (UNIT_ONLY) набора проверок.
     */
    parameters {
        choice(
            name: 'TEST_MODE',
            choices: ['FULL', 'UNIT_ONLY'],
            description: 'Режим выполнения проверок: FULL (полный цикл с компиляцией, модульными и интеграционными тестами, отчётами JaCoCo и сборкой JAR) или UNIT_ONLY (быстрая проверка только модульными тестами)'
        )
    }

    /*
     * Общие настройки Pipeline.
     */
    options {
        // Добавление временных меток в журнал.
        timestamps()
        // Запрет одновременного выполнения нескольких сборок этого Pipeline.
        disableConcurrentBuilds()
        // Хранение последних 20 запусков.
        buildDiscarder(
            logRotator(numToKeepStr: '20')
        )
    }

    stages {
        /*
         * Этап 1. Получение исходного кода.
         */
        stage('Checkout') {
            steps {
                echo "Получение исходного кода из Git. Выбранный режим: ${params.TEST_MODE}"
                checkout scm
            }
        }

        /*
         * Этап 2. Проверка программного окружения.
         */
        stage('Toolchain') {
            steps {
                echo '=== Проверка версий установленных инструментов ==='
                echo 'Проверка Java'
                bat 'java -version'
                echo 'Проверка Maven'
                bat 'mvn -version'
                echo 'Проверка Git'
                bat 'git --version'
            }
        }

        /*
         * Этап 3. Сборка и тестирование в зависимости от TEST_MODE.
         * Ветка 1: Режим UNIT_ONLY — только модульные тесты Surefire.
         */
        stage('Unit Tests Only') {
            when {
                expression { params.TEST_MODE == 'UNIT_ONLY' }
            }
            steps {
                echo '=== [UNIT_ONLY] Запуск только модульных тестов (Surefire) ==='
                bat 'mvn -B -ntp clean test'
            }
        }

        /*
         * Ветка 2: Режим FULL — полный жизненный цикл сборки до фазы verify
         * (компиляция, модульные тесты Surefire, интеграционные тесты Failsafe, JaCoCo, упаковка JAR).
         */
        stage('Full Build and Verify') {
            when {
                expression { params.TEST_MODE == 'FULL' }
            }
            steps {
                echo '=== [FULL] Запуск полной проверки проекта до фазы verify ==='
                bat 'mvn -B -ntp clean verify'
            }
        }

        /*
         * Этап 4. Формирование HTML-отчётов.
         */
        stage('Generate Reports') {
            steps {
                echo 'Формирование HTML-отчёта Surefire'
                bat 'mvn -B -ntp surefire-report:report-only'
                script {
                    if (params.TEST_MODE == 'FULL') {
                        echo 'Формирование HTML-отчёта JaCoCo (доступно только в режиме FULL)'
                        bat 'mvn -B -ntp jacoco:report'
                    } else {
                        echo 'Режим UNIT_ONLY: генерация отчёта JaCoCo пропускается'
                    }
                }
            }
        }
    }

    /*
     * Действия после выполнения Pipeline.
     */
    post {
        /*
         * Публикация XML-отчётов тестирования и диагностических материалов.
         * Выполняется всегда (включая случаи падения тестов).
         */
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

        /*
         * Архивирование исполняемого JAR-файла.
         * Выполняется только при успешной сборке и ТОЛЬКО в режиме FULL,
         * так как в режиме UNIT_ONLY упаковка JAR не производится.
         */
        success {
            script {
                if (params.TEST_MODE == 'FULL') {
                    echo 'Архивирование исполняемого JAR-архива'
                    archiveArtifacts(
                        artifacts: 'target/task-manager-cicd-1.0.0.jar',
                        fingerprint: true
                    )
                } else {
                    echo 'Режим UNIT_ONLY: архивирование JAR пропущено по конфигурации режима.'
                }
            }
        }

        failure {
            echo "Pipeline завершился с ошибкой в режиме ${params.TEST_MODE}."
            echo 'Необходимо изучить Console Output и отчёты.'
        }

        unstable {
            echo "Pipeline имеет статус UNSTABLE в режиме ${params.TEST_MODE}."
            echo 'Необходимо проверить результаты тестирования.'
        }
    }
}
