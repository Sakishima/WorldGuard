# 05 — Сборка, тестирование и выпуск JAR

## Актуальная матрица версий (26.3)

| Компонент | Зафиксировано в коде |
| --- | --- |
| Minecraft / Paper API | 26.3 |
| WorldGuard | 7.0.22 |
| WorldEdit | 7.4.6 |
| JDK для сборки | 25 |
| Целевая Git-ветка | sakishima/26.3 |
| Gradle wrapper | В корне репозитория |
| Bukkit plugin.yml | worldguard-bukkit/src/main/resources/plugin.yml |
| Версии зависимостей | gradle/libs.versions.toml |
| Версия плагина | gradle.properties |

Проверять всё это на момент каждой сборки; здесь зафиксирована база на 2026-12-19.

## Сборка в IntelliJ IDEA

1. Открыть проект из клона https://github.com/Sakishima/WorldGuard.
2. В Settings > Build, Execution, Deployment > Build Tools > Gradle назначить **Gradle JVM = JDK 25**.
3. В терминале IDEA обновить refs и переключиться на нужную ветку.

Первое переключение (если локальной ветки ещё нет):

~~~powershell
git fetch origin
git switch --track origin/sakishima/26.3
~~~

При уже созданной локальной ветке:

~~~powershell
git switch sakishima/26.3
git pull --ff-only
~~~

Сборка на Windows:

~~~powershell
.\gradlew.bat clean build
~~~

На Linux/macOS:

~~~bash
./gradlew clean build
~~~

Команда должна выполнить компиляцию и тесты. Успех подтверждается только логом **BUILD SUCCESSFUL**; при BUILD FAILED прочитать stacktrace, не игнорировать ошибки компиляции или тестов.

## Артефакты

- Ищем Bukkit-версию в `worldguard-bukkit/build/libs/`.
- Для установки нужен **дистрибутив с окончанием -dist.jar** (точное имя зависит от конфигурации Gradle).
- `worldguard-core` JAR и промежуточные / plain JAR не заменяют установочный Bukkit дистрибутив.
- В серверной папке plugins должна быть только одна актуальная копия WorldGuard; исключить дубли с разными именами.
- WorldGuard зависит от WorldEdit; при использовании FAWE отдельно проверить фактическую совместимость и предоставляемую зависимость.

## Проверки перед установкой

- Сделать резервную копию папки WorldGuard / данных регионов и конфигураций.
- На тестовом Purpur **26.3** проверить корректный запуск, версию `/version WorldGuard`, отсутствие ошибок в консоли, зависимость WorldEdit/FAWE, сохранение регионов.
- Проверить собственный регион, чужой, перекрывающиеся, глобальный, наборы флагов, значения и запреты.
- Включить ручные тесты из [09-qa-scenarios.md](09-qa-scenarios.md).
- Не утверждать, что 26.3 работает в production, пока пользователь не подтвердит.

## GitHub Actions

Workflow `.github/workflows/gradle.yml` содержит push-trigger для `sakishima/26.3` и сборку на Ubuntu/Windows с JDK 25. При последней проверке GitHub не возвращал запущенных workflow runs. Наличие YAML **не равно** выполненной CI.

Проверка: https://github.com/Sakishima/WorldGuard/actions.
Если форк требует включить workflows, владелец должен сделать это через интерфейс GitHub. При наличии CI следует смотреть job logs и исправлять ошибки, а не снижать тестовые требования.

## Выпуск следующей версии

1. Зафиксировать базу upstream и номер Minecraft API.
2. Применить совместимые Sakishima-патчи и пройти build/test.
3. Протестировать вручную на отдельном сервере и зафиксировать результаты.
4. Обновить проектную документацию и changelog.
5. Только после этого предлагать готовый JAR для боевого сервера.

Не force-push в `version/7.0.x` и не перезаписывать ветку 26.2.
