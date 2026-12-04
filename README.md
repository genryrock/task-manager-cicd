# task-manager-cicd: ЛР4, Jenkins Pipeline + GitHub Actions (вариант 12)

## 1. Локальная проверка
    mvn -B -ntp clean verify
Ожидается: 14 модульных + 11 интеграционных тестов, BUILD SUCCESS,
target\task-manager-cicd-1.0.0.jar, target\site\jacoco\index.html.

## 2. Jenkins (часть 1, вариант 12)
1. Создай репозиторий на GitHub (например task-manager-cicd), залей проект:
       git init
       git add .
       git commit -m "Initial project with Jenkinsfile and workflows"
       git branch -M main
       git remote add origin https://github.com/<логин>/task-manager-cicd.git
       git push -u origin main
2. Jenkins: New Item -> TaskManager-CI -> Pipeline -> Pipeline script from SCM,
   Git, URL репозитория, ветка */main, Script Path Jenkinsfile -> Save.
3. Первый Build Now (Jenkins прочитает параметры). Дальше появится Build with Parameters:
   - FULL: все стадии, тесты 25, JaCoCo, JAR в артефактах;
   - QUICK: только Quick Check, 14 модульных тестов, JAR не архивируется;
   - PR_CHECK: полная проверка + PR Gate (локальная отладка Workflow части 2).
4. Негативный сценарий: в TaskServiceTest поменяй ожидаемое значение,
   запусти FULL -> Build and Verify красный, JAR не архивирован. Верни тест.

## 3. GitHub Actions (часть 2, вариант 12)
- .github/workflows/ci.yml: push в main и feature/**, ручной запуск (FULL/QUICK).
- .github/workflows/pr-check.yml: отдельный Workflow только для Pull Request в main,
  права contents: read, persist-credentials: false, своя группа concurrency.

Проверка PR:
    git checkout -b feature/pr-demo
    (любое изменение, например комментарий в TaskService.java)
    git commit -am "feature: PR demo"
    git push -u origin feature/pr-demo
На GitHub: Compare & pull request -> Create pull request.
Во вкладке Actions запустится Pull Request Check, в PR появится зелёная галочка.
pr demo