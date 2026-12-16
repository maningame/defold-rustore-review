# defold-rustore-review

Оценки и отзывы RuStore Review SDK для Defold — расширение `RuStoreReview`, Lua-модуль `rustorereview`.
Официальный плагин [rustore-defold-review](https://gitflic.ru/project/rustore/rustore-defold-review),
упакованный в библиотеку Defold: на GitFlic он ставится копированием папок, отсюда — строкой в `dependencies`.

| | |
|---|---|
| SDK | `ru.rustore.sdk:review:10.5.1` |
| Источник | rustore-defold-review, `master` от 08.09.2026 (`9329ada`) |
| Нужен core | [defold-rustore-core](https://github.com/maningame/defold-rustore-core) `10.5.1` |
| Платформы | Android, Defold 1.9+; на остальных — пустой модуль |
| Документация | [rustore.ru/help/sdk/reviews-ratings/defold/10-5-1](https://www.rustore.ru/help/sdk/reviews-ratings/defold/10-5-1) |

## Подключение

В `[project] dependencies` Android-цели (`platforms/<цель>/platform.settings`) —
вместе с core, сам Defold его не подтянет. Манифест и ресурсы не нужны, но `[android] minimum_sdk_version` —
не ниже 23: столько объявляет RuStore SDK (`ru.rustore.sdk:activitylauncher` 10.5.1), и с 21 по умолчанию сборка
падает на слиянии манифестов.

```ini
dependencies#N = https://github.com/maningame/defold-rustore-core/archive/refs/tags/10.5.1.zip
dependencies#M = https://github.com/maningame/defold-rustore-review/archive/refs/tags/10.5.2.zip
```

Только для сборки в RuStore: в Google Play оценку даёт
[extension-review](https://github.com/defold/extension-review).

## Lua

```lua
rustorecore.connect("rustore_request_review_flow_success", on_request_success)
rustorecore.connect("rustore_request_review_flow_failure", on_failure)
rustorecore.connect("rustore_launch_review_flow_success", on_launch_success)
rustorecore.connect("rustore_launch_review_flow_failure", on_failure)

rustorereview.init()
rustorereview.request_review_flow() -- заранее, ответ — в канал request_review_flow
rustorereview.launch_review_flow()  -- показать экран оценки после успешного request
```

Аннотации — `extension_rustore_review/lua/rustorereview_stub.lua`.

## Отличия от GitFlic

- Убран `extension_rustore_review/.gitignore` с правилом `*.jar`: с ним `RuStoreDefoldReview.jar` не попадает
  в git и в zip зависимости, и сборка падает без классов плагина.
- Заглушка `#else` для платформ кроме Android, как у pay: у RuStore без неё проект с плагином не собирался в
  редакторе. Вне Android `rustorereview` — пустая таблица, вызовы держат за проверкой платформы.

## Обновление с GitFlic

Скриптом `tools/rustore.js` из клона defold-kb рядом с этой репой; по шагам — скилл `/rustore-update`.

```
node tools/rustore.js check                   # что нового у RuStore
node tools/rustore.js update review           # папка с GitFlic поверх наших отличий
node tools/rustore.js verify --bob <bob.jar>  # сборка под Linux, Windows, macOS, Android, iOS, HTML5
```

Откуда снята папка — `gitflic.json`. Отличия от GitFlic скрипт переносит трёхсторонним слиянием, конфликт —
только там, где RuStore поменял те же строки. Тег — версия по semver, без суффиксов: новый SDK — его номер,
если он больше последнего тега, наша правка — следующий патч (`10.5.0` → `10.5.1`).

## Лицензия

MIT, © RuStore — [MIT-LICENSE.txt](MIT-LICENSE.txt).
