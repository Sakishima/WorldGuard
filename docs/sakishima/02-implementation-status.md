# 02 — Что уже сделано и где

Срез состояния: **2026-12-19**. База 26.3 подтверждена просмотром файлов в GitHub; успешная сборка 26.3 **не подтверждена**.

## Репозиторий и ветки

- [EngineHub/WorldGuard](https://github.com/EngineHub/WorldGuard) — оригинальный исходный проект.
- [Sakishima/WorldGuard](https://github.com/Sakishima/WorldGuard) — пользовательский форк с разрешением на запись.
- `version/7.0.x` — upstream-tracking ветка; её не использовать для Sakishima-релиза.
- `sakishima/development` — ранее созданная экспериментальная ветка.
- `sakishima/26.2` — наш первый рабочий вариант (WorldGuard 7.0.19, Minecraft 26.2), фильтрация подтверждена на сервере.
- `sakishima/26.3` — текущий целевой вариант, основанный на **официальном WorldGuard 7.0.22**.
- Коммит переноса на 26.3: [05ca235](https://github.com/Sakishima/WorldGuard/commit/05ca2350373fafa3d5aab1c1eba891ad4ed96afa).

## Реализованные функции

### 1. Фильтрация интерактивного списка флагов

- **worldguard-core/src/main/java/com/sk89q/worldguard/commands/region/FlagVisibility.java** — наш новый helper: `filter(...)`, `canEdit(...)`. Проверяет `RegionPermissionModel.maySetFlag(region)`, общее право, `unset`, затем значения StateFlag (allow/deny) или BooleanFlag (true/false).
- **worldguard-core/src/main/java/com/sk89q/worldguard/commands/region/FlagHelperBox.java** — применяет фильтр при создании меню, рассчитывает `builtInFlagCount` и `hasThirdPartyFlags`, пагинацию, пустой список и отдельный раздел доступных сторонних флагов.
- Внешний вид: русское «Флаги региона ...», компактные «Разр» / «Запр», оригинальные технические имена флагов и прежние цвета.
- Пользователь подтвердил скриншотом: на Minecraft 26.2 лишние флаги скрываются.

### 2. Локализация меню, команд и отказов

Значимые изменённые файлы:

- `.../commands/region/FlagHelperBox.java` — заголовок, кнопки, подсказки, краткие состояния.
- `.../commands/region/RegionPrintoutBuilder.java` — /rg info: «Информация о регионе», «Регион», «Владельцы», «Участники», «Границы», интерактивные действия.
- `.../commands/region/RegionCommands.java` — создание, изменение/удаление региона, /rg flags, приоритет, наследование, списки, загрузка/сохранение, административные ответы.
- `.../commands/region/RegionCommandsBase.java` — выбор области, поиск и проверки региона, пересечения, общие ошибки.
- `.../commands/region/MemberCommands.java` — владельцы и участники.
- `.../commands/task/RegionLister.java`, `RegionRemover.java` — списки и ошибки фоновых операций.
- `.../commands/GeneralCommands.java`, `WorldGuardCommands.java`, `ToggleCommands.java`, `ProtectionCommands.java`, `DebuggingCommands.java` — системные команды, help и часть административных ответов.
- `.../protection/flags/Flags.java` — стандартные шаблоны deny-message и запрет входа/выхода.
- **worldguard-bukkit/src/main/java/com/sk89q/worldguard/bukkit/listener/RegionProtectionListener.java** — русские обозначения действий при стандартном отказе (ломать блоки, PvP, взаимодействие и др.), с сохранением пользовательских deny-message.
- `.../bukkit/listener/WorldGuardPlayerListener.java` — прочие сообщения игрокам: wand, чат, недопустимые стопки, запрет /op.

Пользователь подтвердил применение перевода на сервере 26.2. **Не подтверждено**, что абсолютно все строки WorldGuard переведены: часть ошибок и библиотечные тексты могут остаться английскими.

### 3. Тесты

- **worldguard-core/src/test/java/com/sk89q/worldguard/commands/region/FlagVisibilityTest.java**
- **9 сценариев** в коде: права региона, общие права флага, только allow/deny, BooleanFlag, unset, сохранение порядка, администратор, изменение прав в runtime, отсутствие доступных флагов.
- Эти тесты подтверждены наличием в коде; результаты выполнения тестов/CI неизвестны.

## Перенос с 26.2 на 26.3

- Основа: WorldGuard 7.0.22 (Paper API 26.3, WorldEdit 7.4.6, Java 25).
- Перенесены наши изменения из 18 файлов, без удаления новых исходников upstream.
- **Критично сохранено из 7.0.22:** `WorldGuardPlayerListener` использует `AsyncPlayerPreLoginEvent`, проверку подключения через Paper `PlayerConnectionValidateLoginEvent`; `RegionCommands` использует null-safe `Object parsedValue = setFlag(...)`.
- Workflow `.github/workflows/gradle.yml` слушает `sakishima/26.3`, но запусков CI ранее не было.
- Версия `7.0.22` в `gradle.properties`, `api-version: "26.3"` в `plugin.yml`.

## Что реально проверено

| Возможность | Проверка |
| --- | --- |
| Форк и ветки в GitHub | Да |
| Фильтрация на сервере Minecraft 26.2 | Да, пользователь проверил |
| Русский текст меню на 26.2 | Да, пользователь проверил |
| Код и версия 26.3 в GitHub | Да, просмотрены |
| JUnit 9 сценариев | Код присутствует, выполнение не подтверждено |
| Gradle/JAR 26.3 | Не подтверждены |
| Поведение 26.3 на тестовом сервере | Не подтверждено |
| Автоматический запуск GitHub Actions | Не наблюдался |

Не путать реализованный исходный код и проверенную работу на production.
