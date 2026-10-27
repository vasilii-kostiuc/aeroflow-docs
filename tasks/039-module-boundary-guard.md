# Проверка границ модулей core

Status: Done
Bounded context: нет (проверка архитектуры, доменная модель не меняется)
Service: aeroflow-core
Change type: Tests
Depends on: 034 (модуль `SystemStatus`)

## Goal

Границы модулей core сейчас соблюдены. Domain и Application ни одного контекста
не импортируют другой контекст. Межконтекстные связи есть только в адаптерах
портов `Infrastructure/Integration`, а внешних ключей между таблицами разных
контекстов нет.

Это состояние охраняет `tests/Unit/Architecture/BoundedContextDependenciesTest`,
но у теста две дыры:

* в его списке нет `SystemStatus` — модуль появился в задаче 034 позже теста.
  Импорт `SystemStatus` из другого модуля или наоборот тест не видит;
* `Shared` не проверяется вовсе. Сейчас от модулей зависят два места `Shared`:
  `DomainExceptionHttpStatusMapper` (31 исключение из четырёх контекстов) и
  консольные команды `Shared/Infrastructure/Console` (сидеры и
  `app:audio-library:organize`). Новая зависимость `Shared` от модуля пройдёт
  незамеченной, и `Shared` перестанет быть нижним слоем.

Кроме того, `domain-model.md` указывал реализацию порта
`OccurrenceAnnouncementPort` в `Announcements\Infrastructure\Integration`, хотя
она лежит в `FlightOperations\Infrastructure\Integration`. Прав код: в той же фразе
документа сказано, что поставщик не зависит от порта потребителя.

## Decisions

* Новый инструмент (deptrac, phpat) не вводится — расширяется существующий тест.
* Список модулей теста включает `SystemStatus`. Это служебный модуль, а не
  bounded context, но к нему то же правило: вне `Infrastructure/Integration` —
  только свои классы и `Shared`.
* Второй тест: файлы `src/Shared` не импортируют модули. Известные исключения
  перечислены в тесте явно (файл или каталог) и тем самым заморожены:
  * `Shared/Api/Exception/DomainExceptionHttpStatusMapper.php`;
  * `Shared/Infrastructure/Console/`.
* Адаптеры `Infrastructure/Integration` по-прежнему вне проверки — им разрешено
  читать модель поставщика (раздел «Взаимодействие bounded contexts»).

## Out of Scope

* перенос маппинга «исключение → HTTP-статус» в `Api` каждого контекста, чтобы
  `Shared` не знал про их исключения;
* перенос консольных сидеров и обслуживания аудиобиблиотеки из `Shared`;
* разбор `PlaybackHeartbeatReceived` (`SystemStatus`) в сериализаторе очереди
  `playback_events`, который лежит в `Announcements` (сейчас разрешено как адаптер
  `Integration`);
* проверка слоёв внутри модуля (Domain → Application → Infrastructure/Api) —
  сейчас нарушений нет;
* ссылки на классы по полному имени без `use`;
* границы features в `aeroflow-web`.

## Acceptance Criteria

* импорт класса другого модуля, включая `SystemStatus`, вне
  `Infrastructure/Integration` роняет тест;
* импорт модуля из `src/Shared` вне перечисленных исключений роняет тест;
* на текущем коде оба теста проходят;
* `domain-model.md` указывает реальное место реализации `OccurrenceAnnouncementPort`.

## Verification

```bash
# aeroflow-core
php bin/phpunit tests/Unit tests/Application
```

Проверено пробными файлами: импорт `Announcements` из `SystemStatus/Application` и
`FlightOperations` из `Shared/Application` дают по одному нарушению в каждом тесте.

## Documentation Updates

* `domain-model.md`, «Взаимодействие bounded contexts»: реализация порта лежит в
  `Infrastructure/Integration` контекста-потребителя; абзац о тесте и известных
  исключениях `Shared`;
* `domain-model.md`, раздел `Announcements`: реализация `OccurrenceAnnouncementPort`
  лежит в `FlightOperations\Infrastructure\Integration`.
