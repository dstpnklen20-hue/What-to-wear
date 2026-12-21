# What to wear — заметки для Claude

Android-приложение: погода (усреднение нескольких моделей) + подбор одежды из гардероба пользователя.
Обзор, структура и алгоритм — в [README.md](README.md). Что делать дальше — в [BACKLOG.md](BACKLOG.md).

## Статус на 2026-10-10

- Готовы все 6 этапов исходного ТЗ: каркас, погода, гардероб, подбор, уведомление и виджет, полировка.
- Репозиторий: https://github.com/dstpnklen20-hue/What-to-wear, ветка `main` (коммиты c561530, c2d542b).
- Выпущен `build-2` — первая сборка для установки на телефон. `build-1` не ставить: в ней автопроверка
  обновлений не включалась (versionCode 1 совпадал с локальной сборкой; исправлено флагом `CI_BUILD`).
- 2026-10-30: исправлена геолокация (build-2 не находил место без сетевой точки), добавлены ECMWF AIFS
  и UK Met Office; выпущен `build-3`, автообновление build-2 → build-3 проверено на эмуляторе. Тестов 62.
- 2026-12-22: обновлён стек и зависимости, добавлена Google WeatherNext 3 — закоммичено локально,
  в `main` не запушено (ждёт одобрения пользователя: push выпустит `build-4`).
- Тестов 57 (domain + data), все зелёные. Проверено на эмуляторе: погода, поиск городов, гардероб и редактор,
  подбор и «другой вариант», уведомление, виджет, тёмная тема, планшет, release-сборка с R8.
- На реальном телефоне ещё не проверено: геолокация по GPS, камера, фото в виджете, автообновление build-2 → build-3.
- Push в `main` = новый релиз у пользователя. Правки только документации лучше копить и пушить вместе с кодом.

## Как работать с пользователем

- Пишет и читает по-русски; не Android-разработчик. Решения по проекту принимать самому, спрашивать только важное.
- Цикл на шаг: сделать → собрать → тесты → проверить на эмуляторе (скриншоты) → коротко отчитаться.
- Коммиты — только когда пользователь попросит.

## GitHub и релизы (как в Tik Tak)

- CI: `.github/workflows/build.yml`. Push в любую ветку — тесты + APK-артефакт; push в `main` — релиз `build-N`,
  который приложение находит само (`app/.../update/AppUpdater.kt`) и предлагает установить.
- `versionCode` = `github.run_number` (`-PbuildNumber`); автопроверка — только при `BuildConfig.CI_BUILD` (сборка с `-PbuildNumber`).
- Подпись: ключ `F:\AndroidDev\keys\what-to-wear.jks`, значения для Secrets — в `what-to-wear-github-secrets.txt` там же.
  Ключ, `applicationId = ru.whattowear.app` и `updateRepo` в `app/build.gradle.kts` у выпущенного приложения не менять.

## Локальная среда (Windows)

- JDK 17 и Android SDK — в `F:\AndroidDev` (`jdk-17*`, `sdk`, AVD в `F:\AndroidDev\avd`). Системный JDK 26 для Gradle не подходит.
- Сборка: задать `JAVA_HOME` на `F:\AndroidDev\jdk-17*`, затем
  `gradlew :domain:test :data:testDebugUnitTest assembleDebug` (и `assembleRelease` — проверка R8).
- Эмулятор телефона: `F:/AndroidDev/sdk/emulator/emulator.exe -avd lp_api34 -no-window -no-audio -no-boot-anim -gpu swiftshader_indirect`
  (с `ANDROID_SDK_ROOT=F:/AndroidDev/sdk ANDROID_AVD_HOME=F:/AndroidDev/avd`). Планшет — `adb shell wm size 2560x1600; wm density 280`.
- В Git Bash для adb ставить `MSYS_NO_PATHCONV=1`. `adb input text` не умеет кириллицу (город искать как «Moscow»).
  Координаты тапов — в пикселях устройства, скриншоты показываются уменьшенными.
- Эмулятор не отдаёт геолокацию — проверять через ручной выбор города.
- `adb root` даёт `sqlite3 /data/data/ru.whattowear.app/databases/what_to_wear.db` (быстро наполнить гардероб).
- Утреннее уведомление вручную: найти id задачи в `dumpsys jobscheduler`, затем
  `cmd jobscheduler run -f -n androidx.work.systemjobscheduler ru.whattowear.app <id>`.

## Важное

- Схема Room v1, `exportSchema` в `data/schemas`. Изменение схемы — новая версия и явная миграция, без destructive.
- Glance: данные наблюдаются Flow внутри `provideContent`; после обновления APK виджет перерисовывает `AppUpdatedReceiver`.
- Задачи Play Services (геолокация) могут не завершаться — всё под тайм-аутами, флаги «обновляется» сбрасываются в `finally`.
- Стек закреплён: AGP 9.5.3 (встроенный Kotlin), Kotlin 2.4.21 (2.5 ждёт поддержки в Hilt), Gradle 9.9.4,
  compileSdk 37.2 (`release(37) { minorApiLevel = 2 }`, нужен Compose 1.13 и Coil 3.7), targetSdk 37.
