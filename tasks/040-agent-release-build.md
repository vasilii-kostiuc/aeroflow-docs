# Сборка агента под Windows и Linux

Status: Done
Bounded context: нет (сборка и поставка, доменная модель не меняется)
Service: aeroflow-agent
Change type: Infrastructure
Depends on: нет

## Goal

Агент работает на машине у динамиков, а поставить его туда сейчас нечем. В dev
он запускается через `dotnet run` (`dev.sh`), и для этого нужен .NET SDK.
Docker-образ собирается локально и нужен только для режима без звука. CI в
`aeroflow-agent` нет.

При этом `domain-model.md` («Audio Execution», решения задачи 016) и README
агента говорят, что агент «публикуется self-contained бинарником». Ни настроек
публикации, ни сборки такого бинарника в проекте нет.

Нужна сборка готовых архивов под Windows и Linux. Архив распаковывается на
машине без .NET, рядом с бинарником правится конфиг, и агент запускается.

С задачей 038 эта задача не связана: 038 подключает агента к серверу через
интернет, 040 даёт то, что ставится на машину. Нужны обе, но проверяются они
по отдельности.

## Decisions

* **Self-contained, один файл.** В csproj задаются `SelfContained`,
  `PublishSingleFile`, `EnableCompressionInSingleFile` и
  `IncludeNativeLibrariesForSelfExtract`, но только при заданном
  `RuntimeIdentifier`. Тогда сборка — это `dotnet publish -r <rid>`, а
  `dotnet run`, `dotnet test` и Docker-образ (публикация без RID) не меняются.

  Проверено черновой сборкой с Linux: `win-x64` даёт `AeroFlow.Agent.exe`
  (PE32+, ~38 МБ), `linux-x64` — `AeroFlow.Agent` (ELF, ~40 МБ). Linux-версия
  запускается в окружении без `dotnet`. Сборка под другую ОС штатная для .NET,
  отдельный раннер на Windows не нужен.
* **`DebugType=embedded`.** Отладочные символы вшиваются в бинарник, отдельного
  `.pdb` в архиве нет, а номера строк в стеке исключений остаются.
* **Trimming и Native AOT не используются.** Привязка конфигурации и
  RabbitMQ.Client работают через рефлексию, и trimming рискует сломаться только
  во время выполнения ради ~20 МБ. Native AOT нужно собирать на каждой ОС
  отдельно, с Linux Windows-бинарник так не собрать.
* **Конфиг лежит рядом с бинарником и читается оттуда.** В архив входит только
  `appsettings.json`. Настройки подключения с паролем и токеном лежат рядом в
  `appsettings.Production.json` (задача 038); его нет в архиве, поэтому
  обновление его не затирает. Переменные `AGENT_Agent__…` по-прежнему
  перекрывают файлы. `appsettings.Development.json` не публикуется: он нужен
  только `dotnet run`.

  Корень конфигурации — папка бинарника (`AppContext.BaseDirectory`), а не
  текущий каталог. Без этого агент, запущенный не из своей папки, не находит
  конфиг и молча подключается к `localhost`. При `dotnet run` это папка сборки,
  куда `appsettings*.json` копируются.
* **`InvariantGlobalization`.** Без него .NET на Linux не стартует там, где нет
  `libicu`: так ведёт себя чистый Debian. Агент ничего не форматирует для людей,
  региональные данные ему не нужны. `libssl` и `ca-certificates` остаются
  требованиями на Linux: без них не работают `amqps` и `https`. На обычных
  дистрибутивах и в Raspberry Pi OS они уже стоят.
* **Три платформы: `win-x64`, `linux-x64` и `linux-arm64`.** `linux-arm64` —
  одна строка matrix без кода, зато агентом у динамиков может работать Raspberry
  Pi. Его сборку проверяет CI, а запуск — только устройство.
* **Workflow `release.yml` в `aeroflow-agent`:**
  * запускается по тегу `v*` и вручную (`workflow_dispatch`);
  * один `ubuntu-latest`, matrix по RID;
  * перед публикацией выполняется `dotnet test`. В workflow образов задачи 037
    тестов нет, но здесь бинарник уходит на машину у динамиков, где
    разбираться с ошибкой дорого;
  * версия берётся из тега (`v1.2.3` → `-p:Version=1.2.3`) и видна в свойствах
    файла. Ручной запуск с ветки собирает архивы с версией `0.0.0-dev.<sha>` как
    артефакты workflow и Release не создаёт;
  * архивы: `aeroflow-agent-<версия>-win-x64.zip`,
    `aeroflow-agent-<версия>-linux-x64.tar.gz` и
    `aeroflow-agent-<версия>-linux-arm64.tar.gz`. Для Linux `tar.gz`, потому что
    он сохраняет права на запуск;
  * файлы лежат в корне архива, без записи `./`, владелец в `tar.gz` — root.
    Архив распаковывается поверх установленного агента: бинарник и
    `appsettings.json` заменяются, права и владелец папки не меняются;
  * GitHub Release создаётся через `gh release create` (есть на раннерах), без
    сторонних actions, `permissions: contents: write`.
* **Выпуск по тегу, а не на каждый push.** Агент ставят на машину руками, поэтому
  нужны явные версии. Образы сервисов из задачи 037 собираются на каждый push —
  там это деплой, здесь выпуск.
* **ffplay в архив не входит.** Это внешний плеер (`PlayerCommand`), большой и
  со своей лицензией. На Linux он ставится из пакета `ffmpeg`. На Windows сборку
  ffmpeg кладут в `PATH` или прописывают полный путь в `PlayerCommand`.
* **Docker-образ агента не меняется.** Он по-прежнему нужен только для dev-режима
  без звука и в GHCR не публикуется.

## Out of Scope

* запуск как служба Windows (`AddWindowsService`) или systemd (`AddSystemd`) с
  автозапуском — уже записан в Out of Scope задачи 038. Повтор подключения для
  этого уже есть: с задачи 038 агент при недоступном брокере не завершается, а
  повторяет попытку каждые 5 с;
* разрешение относительного `CacheDir` от папки бинарника. Сейчас путь считается
  от текущего каталога процесса, поэтому для установленного агента README
  советует абсолютный путь;
* повторный выпуск того же тега: `gh release create` падает, если Release уже
  есть, — его удаляют и запускают workflow снова;
* подпись кода. Неподписанный `.exe` при скачивании вызывает предупреждение
  SmartScreen;
* установщик (MSI, deb) и автообновление агента;
* вывод версии агента в лог и на экран «Состояние системы»;
* macOS и `win-arm64`.

## Acceptance Criteria

* `dotnet publish src/AeroFlow.Agent -c Release -r <rid>` без дополнительных
  флагов даёт один исполняемый файл и `appsettings.json`;
* тег `v*` в `aeroflow-agent` создаёт GitHub Release с архивами `win-x64` (zip),
  `linux-x64` и `linux-arm64` (tar.gz);
* если `dotnet test` падает, Release не создаётся;
* распакованный агент запускается на Windows и Linux без установленного .NET и
  читает `appsettings.json` из своей папки;
* версия в свойствах файла совпадает с тегом;
* `dotnet run`, `dotnet test` и Docker-образ агента работают как раньше.

## Verification

```bash
# aeroflow-agent, локально
dotnet publish src/AeroFlow.Agent -c Release -r win-x64 -o out/win-x64
dotnet publish src/AeroFlow.Agent -c Release -r linux-x64 -o out/linux-x64
dotnet publish src/AeroFlow.Agent -c Release -r linux-arm64 -o out/linux-arm64
ls out/*      # в каждой папке бинарник и appsettings.json, без .pdb
# чистый Debian без .NET и libicu; конфиг читается из папки агента
docker run --rm -v "$PWD/out/linux-x64:/opt/agent:ro" -e AGENT_Agent__Simulate=true \
    -e AGENT_Agent__CacheDir=/tmp/cache debian:bookworm-slim /opt/agent/AeroFlow.Agent

# выпуск
git tag v0.1.0 && git push origin v0.1.0   # Release с архивами

# на машине с Windows без .NET: распаковать zip, set AGENT_Agent__Simulate=true,
# запустить AeroFlow.Agent.exe — агент стартует и пишет лог
```

Проверено локально 30.11.2026:

* `dotnet test` — 32 теста проходят;
* публикация под три RID даёт один файл и `appsettings.json`: `win-x64` — PE32+
  ~38 МБ, `linux-x64` — ELF ~40 МБ, `linux-arm64` — ELF aarch64 ~38 МБ;
  публикация без RID, как в Dockerfile, прежняя, без
  `appsettings.Development.json`;
* в ресурсах `.exe`, собранного на Linux, File version `0.1.0.0` и Product
  version `0.1.0+<sha коммита>`;
* `linux-x64`, запущенный из чужого каталога, берёт конфиг из своей папки
  (`Content root path` — папка бинарника, брокер — из положенного рядом
  `appsettings.Production.json`);
* в чистом `debian:bookworm-slim` без .NET агент без `InvariantGlobalization`
  падает на отсутствии ICU, с ним стартует. Без `libssl` `amqps` не работает
  («No usable version of libssl was found»), с `libssl3` и `ca-certificates`
  доходит до проверки сертификата брокера сервера;
* шаги Publish и Archive workflow, выполненные локально, дают архивы с файлами в
  корне и владельцем root; распаковка поверх папки сохраняет
  `appsettings.Production.json`.

Не проверено: выпуск по тегу на GitHub и запуск на Windows.

## Documentation Updates

* `aeroflow-agent/README.md`: сборка (`dotnet publish -r …`) и установка —
  архив из Releases, распаковка, `appsettings.json` и переменные окружения,
  ffplay, абсолютный `CacheDir`;
* `domain-model.md`, «Audio Execution»: к «self-contained бинарник» добавить,
  что агент выпускается архивами в GitHub Releases по тегу;
* `architecture.md`, «Развёртывание»: агент в стек не входит и распространяется
  архивами из Releases `aeroflow-agent`.
