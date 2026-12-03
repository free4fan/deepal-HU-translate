# AGENTS.md — правила для AI-агентов

Проект: перевод интерфейса ГУ автомобиля Deepal/Changan S05 (прошивка 3.1.2)
с китайского на русский через RRO-оверлеи. 100 приложений, ~17 840 строк,
100 dynamic + 100 static APK. Язык доков и комментариев — русский;
сообщения пользователю (менеджеры, баннеры) — тоже русский.

## С чего начать

| Файл | Что внутри |
|---|---|
| `WORKFLOW.md` | руководство разработчика: полный пайплайн (декомпиляция → перевод → проверка → сборка → установка), все скрипты, частые проблемы, история версий |
| `MEMORY.md` | накопленный контекст и «якоря» (решения + почему). Новый якорь — сверху, дата в заголовке |
| `CHANGELOG.md` | история изменений, записи `[ГГГГ-ММ-ДД]` (+ суффикс a/b/c для нескольких в день). Новая запись — сверху |
| `TODO.md` | статус проекта (снимок) и открытые задачи |
| `README.md` | пользовательская документация (входит в архив релиза) — писать простым языком, без dev-нюансов |
| `promt.md` | системный промпт для LLM-перевода (импорт в improve_translations.py) |

Правило доков: решив/обнаружив что-то нетривиальное — записать в MEMORY
(якорь) + CHANGELOG (что сделали) + TODO (если статус изменился).

## Команды

```bash
python3 validate.py            # ОБЯЗАТЕЛЬНО перед сборкой/релизом; exit 1 при ошибках
python3 validate.py --app <App>   # точечно
python3 generate_summary.py    # статистика переводов (source of truth: 100/100, CJK-in-ru: 0)
python3 create_db.py           # SQLite-словарь из translations/*.json
python3 apply_db_translations.py --all --dry-run   # ТОЛЬКО с --dry-run (заполняет пустые ru)
./build_go.sh                  # deepl (gofmt+vet+test+linux/windows) + shot
./create_app_pipeline.sh       # полный цикл: create_db → overlays → APK
```

Go: два модуля — `go/` (deepl) и `logshot/` (shot). Перед любым изменением Go:
`cd go && gofmt -l . && go vet ./... && go test -count=1 ./...` (и то же в `logshot/`).
Изменения Go — по TDD: сначала ассерт (RED, посмотреть падение), потом код (GREEN).

## Жёсткие инварианты

**Бинарники в git НЕ коммитить.** `/deepl /deepl.exe /shot /shot.exe`
gitignored: собираются `build_go.sh` и идут только в архив релиза.
`apks_rro_min/` и `apks_rro_static/` (APK + .idsig) — наоборот, **в git**
(единственный способ пересобрать архив без APK в репо).

**Релизный архив (deepal-HU-translate_v3.1.2-N.zip) = ровно 406 файлов + 2 каталога:**
`README.md, deepl, deepl.exe, targets.txt, manage.bat, collect_report.bat,
apks_rro_min/ (200), apks_rro_static/ (200)`. `manage_static.bat`, dev-доки
(WORKFLOW/TODO/CHANGELOG/MEMORY), shot* — НЕ входят. Перед публикацией
сверять: неменяющиеся файлы побайтово == опубликованному предыдущему релизу
(скачать zip с GitHub, сравнить по записям), обновлённые == рабочему дереву.

**Нумерация релизов: `v<прошивка ГУ>-<номер>`** (сейчас v3.1.2-N; при смене
прошивки счётчик заново). Текущий последний: **v3.1.2-17**. Состав: релиз =
предыдущий + только изменённые файлы.

**Процесс релиза:** доки (CHANGELOG/WORKFLOW/MEMORY/TODO) → коммит → тег
`v3.1.2-N` → собрать zip от скачанного предыдущего релиза (подменить
изменённые) → sha256 → GitHub release (POST /releases + загрузка zip
`deepal-HU-translate_v3.1.2-N.zip`) → скачать ассет и сверить sha256 →
`PATCH /releases/{id} {"make_latest":"true"}` и проверить `/releases/latest`
(указатель роняется — всегда re-check). GitHub-токен: `~/.git-credentials`
(строка github.com); заголовки `Authorization: token <tok>` + `User-Agent`.
Ассет релиза в GitHub НЕ переименовывается — только delete+reupload.
Удалять git-тег, на который висит релиз, нельзя — download-ссылки сдохнут
(`untagged-<sha>` → 404).

**`translations/*.json` — source of truth RU-строк.** `extract_cjk.py`
**обнуляет поле `ru`** — гонять только для НОВЫХ приложений.
`apply_db_translations.py` — только с `--dry-run`, пока не завершён
`improve_translations.py --all`.

**Батники (manage.bat / manage_static.bat): UTF-8 + CRLF + `chcp 65001`**
(в начале файла). echo-строки ВНУТРИ блока `if ( ... )` не могут содержать
обычные скобки — cmd исполняет `(X)` как подкоманду («Can't recognize ...»);
выводить скобки как `^(^)` — экранировано. CLI-ветки режимов БЕЗ цели
(status/diag/report/reboot/locale-restore) обязаны иметь `set "TARGETS=ok"`
в ветке аргументов (до `if defined TARGETS goto RUN`), иначе падают в
group-меню.

**adbauth = приложение НА ГУ** (`com.deepal.adbauth`, «ADB Activator»,
`AdbAuth.apk`, uid=system; исходники: `/home/user/projects/deepal-firmware/adbauth`),
НЕ программа на ПК. Ставится заранее, пока adb доступен. Если adb уже
unauthorized (на 3.1.2 авторизация по ключу): откат ГУ на 3.1.1 (нет
авторизации по ключу) → `adb install -r AdbAuth.apk` → скопировать ключ adb
ПК (`adbkey.pub`) на ГУ (кнопка «Добавить ADB-ключ с USB») → OTA до 3.1.2.
Диалог «АВТОРИЗОВАТЬ» на экране ГУ недоступен — в подсказках его НЕ предлагать.

**`WT_Launcher` (пакет `wt_launcher`) — единственный лаунчер-таргет.**
`WT_NewLauncher` нигде не существует — не вводить.

## Валидация bat/менеджеров (wine-smoke)

Wine: `wine cmd /c "manage.bat ..." </dev/null`; фейковый `adb.exe`
компилируется mingw'ом (`x86_64-w64-mingw32-gcc`); состояние задаётся
вариантами фейка (device/unauthorized/none); папка сценария в PATH.
Ограничения wine (патч только в SMOKE-копиях в /tmp, в репо НЕ вносить):
`findstr` игнорирует `/I /R` (заменить на `findstr /I /C:"device"
/C:"unauthorized"`), `timeout` в блоках может не выполняться, `^!` в `set`
ведёт себя не как Windows. Вывод — windows-1251 (iconv) или UTF-8 (chcp).

## Не трогай

- `decompiled/`, `original_apks/`, `overlays/`, `overlays_static/`,
  `overlay_build*/`, `database/`, `logs/` — gitignored рабочие артефакты;
  `overlays*` могут быть СТАРЫМИ (валидатор читает и их — WT_Link CJK-
  «ошибки» из stale-каталога, не регрессия; APK WT_Link побайтово тот же).
- `keys/` (platform-ключи подписи APK), `database/`.
- Публичный GitHub-статус (теги/релизы) — только с явной просьбы пользователя.
- Ручные правки переводов пользователя (WIP в `translations/*.json` /
  `apks_rro_*/`) — коммитить только по запросу, с точным описанием diff.

## Стилистика

- Сообщения пользователю в менеджерах — короткие, без диалога «нажмите на
  экране», с реальной моделью ГУ (см. якорь adbauth в MEMORY.md).
- Доки — русский, без воды; таблицы и списки вместо прозы.
- Код Go: комментарии по-русски, как в существующем коде.
