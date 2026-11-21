# Лабораторная работа № 4 (ИППРПО)
## CI/CD конвейеры Java-приложения на Jenkins и GitHub Actions (Вариант № 12)

### 1. Описание проекта
Учебный проект **task-manager-cicd** — микросервис управления задачами с REST API, валидацией входных данных, обработкой ошибок и многоуровневым автоматизированным тестированием.

* **Стек технологий**: Java 21, Spring Boot 3, Apache Maven, JUnit 5, Spring Boot Test, Maven Surefire, Maven Failsafe, JaCoCo.
* **Набор тестов**:
  * **14 модульных тестов** (`TaskServiceTest`) — проверка чистой бизнес-логики сервиса без развёртывания веб-контекста.
  * **11 интеграционных тестов** (`TaskControllerIT`) — проверка HTTP REST API, JSON-сериализации, статус-кодов и обработки исключений в реальном контейнере.
  * **Итого**: 25 тестов (0 failures, 0 errors, 0 skipped).

---

### 2. Реализация Части 1 (Jenkins Pipeline — Вариант 12)
**Задание варианта**: Реализовать параметризованный запуск с выбором полного или сокращённого набора проверок.

Файл конфигурации: [`Jenkinsfile`](./Jenkinsfile)
* Объявлен параметр сборки:
  ```groovy
  parameters {
      choice(
          name: 'TEST_MODE',
          choices: ['FULL', 'UNIT_ONLY'],
          description: 'Режим выполнения проверок: FULL или UNIT_ONLY'
      )
  }
  ```
* **Логика ветвления этапов (Stages)**:
  * `Checkout` & `Toolchain` — проверка Java, Maven, Git.
  * `Unit Tests Only` (`when { expression { params.TEST_MODE == 'UNIT_ONLY' } }`):
    Выполняет `mvn -B -ntp clean test`. Запускаются только 14 модульных тестов Surefire. Интеграционные тесты и упаковка JAR пропускаются.
  * `Full Build and Verify` (`when { expression { params.TEST_MODE == 'FULL' } }`):
    Выполняет `mvn -B -ntp clean verify`. Запускаются все 25 тестов, генерируется файл данных JaCoCo (`jacoco.exec`), собирается исполняемый JAR.
  * `Generate Reports`: формирует отчет Surefire; отчёт JaCoCo генерируется только в режиме `FULL`.
* **Пост-действия (`post`)**:
  * `always`: публикация JUnit XML отчётов и архивация отчетов.
  * `success`: архивация `target/task-manager-cicd-1.0.0.jar` выполняется **только** в режиме `FULL` (в `UNIT_ONLY` архив не создается и не архивируется).

---

### 3. Реализация Части 2 (GitHub Actions Workflow — Вариант 12)
**Задание варианта**: Разработать отдельный Workflow для проверки Pull Request с минимальными правами доступа.

Файл конфигурации: [`.github/workflows/pr-check.yml`](./.github/workflows/pr-check.yml)
* **Событие запуска**:
  ```yaml
  on:
    pull_request:
      branches: [ main ]
      types: [opened, synchronize, reopened]
  ```
* **Принцип минимальных привилегий (Least Privilege)**:
  ```yaml
  permissions:
    contents: read
  ```
  Токен `GITHUB_TOKEN` ограничен только чтением кода. Сторонние PR не могут производить запись в репозиторий, создавать релизы или пушить пакеты.
* **Управление конкурентными сборками (`concurrency`)**:
  Автоматически отменяет устаревший запуск при пуше нового коммита в PR:
  ```yaml
  concurrency:
    group: pr-${{ github.event.pull_request.number }}
    cancel-in-progress: true
  ```
* **Изоляция артефактов**:
  В PR проверяется качество (`mvn clean verify`), генерируются отчёты и выгружаются как `pr-test-reports-${PR_NUMBER}`, но релизный JAR намеренно не публикуется.

Дополнительно в основном файле [`.github/workflows/ci.yml`](./.github/workflows/ci.yml) реализована поддержка ручного запуска с выбором режима `test_mode: FULL | UNIT_ONLY` через `workflow_dispatch`.

---

### 4. Команды для локальной проверки
1. **Сокращённый режим (UNIT_ONLY)**:
   ```powershell
   mvn -B -ntp clean test
   mvn -B -ntp surefire-report:report-only
   ```
2. **Полный режим (FULL)**:
   ```powershell
   mvn -B -ntp clean verify
   mvn -B -ntp surefire-report:report-only
   mvn -B -ntp jacoco:report
   ```
