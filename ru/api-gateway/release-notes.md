---
title: История изменений в {{ api-gw-full-name }}
description: В разделе представлена история изменений сервиса {{ api-gw-name }}.
alternate:
  - href: ru/api-gateway/release-notes.md
    type: text/markdown
    title: Markdown version
---

# История изменений в {{ api-gw-full-name }}

## Ноябрь 2026 {#november-2026}

### Обновления {#updates-november-2026}

* Настроена отправка [логов API-шлюзов](operations/api-gw-logs.md) в {{ monium-name }}.

### Исправления и улучшения {#fixes-improvements-november-2026}

* Ускорена проверка спецификации OpenAPI 3 при инициализации API-шлюза.

## Октябрь 2026 {#october-2026}

### Исправления и улучшения {#fixes-improvements-october-2026}

* Исправлена обработка запросов, тело которых содержит данные в кодировке, отличной от UTF-8.
* Исправлена ошибка, из-за которой в консоли управления не удавалось создать [триггер для {{ container-registry-name }}](concepts/trigger/cr-trigger.md).

## Сентябрь 2026 {#september-2026}

### Исправления и улучшения {#fixes-improvements-september-2026}

* Исправлена ошибка, из-за которой запросы с неверными данными авторизации могли блокировать доставку сообщений [триггеру для Telegram](concepts/trigger/telegram-trigger.md).
* Исправлено заполнение поля `request_parameters.rule` в [аудитных логах](at-ref.md) {{ at-name }} для триггеров.

## Апрель 2026 {#april-2026}

### Исправления и улучшения {#fixes-improvements}

* Исправлена обработка URL со специальными символами в расширении `x-yc-apigateway-integration:http`: объекты в query-параметрах теперь корректно проксируются в целевой бэкенд без искажений.
* Параметр `batch_cutoff` для триггеров в {{ TF }} теперь опциональный, а `terraform plan` больше не предлагает задать нулевые значения для настроек группирования.

## Март 2026 {#march-2026}

### Исправления и улучшения {#fixes-improvements}

* Исправлена проверка наличия прав на сервисный аккаунт в расширениях спецификации: теперь корректно учитывается роль `iam.serviceAccounts.tokenCreator`, а не только `iam.serviceAccounts.user`.
* Исправлены аудитные логи {{ at-name }} для операции изменения API-шлюза (`UpdateApiGateway`): поля `details` и `request_parameters` теперь содержат значения, актуальные на момент завершения операции.
* Исправлена работа триггера для {{ container-registry-name }}, который срабатывает при изменении тегов Docker-образов: теперь в сообщении от триггера передается имя добавленного или удаленного тега.
* Исправлены аудитные логи {{ at-name }} триггеров для {{ objstorage-name }} и {{ yds-name }}: устранены ошибки proto-валидации в полях `request_parameters.rule` и `details.trigger_rule`.

## Февраль 2026 {#february-2026}

### Обновления {#updates}

* Добавлена поддержка сервиса {{ api-gw-name }} в [калькуляторе цен](https://yandex.cloud/ru/prices).

## Январь 2026 {#january-2026}

### Обновления {#updates}

* Добавлена поддержка запуска и остановки API-шлюза.

## Ноябрь 2025 {#november-2025}

### Обновления {#updates}

* Добавлена поддержка версии формата запроса к функции `2.0` в расширении [x-yc-apigateway-integration:cloud_functions](concepts/extensions/cloud-functions.md).
* Добавлена поддержка расширения [x-yc-apigateway-integration:swagger](concepts/extensions/swagger.md).

## Сентябрь 2025 {#september-2025}

### Исправления и улучшения {#fixes-improvements}

* Улучшены формы для добавления расширений [x-yc-apigateway-integration:http](operations/spec-constructor/http.md) и [x-yc-apigateway-integration:dummy](operations/spec-constructor/dummy.md) в конструкторе спецификации: теперь HTTP-заголовки и query-параметры можно указывать не в общем поле, а задавая имена и значения в отдельных полях.
* Исправлена ошибка в работе расширения [x-yc-apigateway-integration:cloud_ymq](concepts/extensions/ymq.md) при вызове API-шлюза с заголовком `Content-Type: application/json; charset=utf-8`: теперь вместо данных, закодированных в Base64, в очередь записываются исходные данные.

## Июль 2025 {#july-2025}

### Обновления {#updates}

* Увеличено количество [пользовательских сетей](concepts/networking.md#user-network) в одном облаке по умолчанию с 1 до 10. Теперь это не лимит, а [квота](concepts/limits.md#api-gw-quotas), которую можно изменить по запросу в техническую поддержку.

## Июнь 2025 {#june-2025}

### Исправления и улучшения {#fixes-improvements}

* Улучшена стабильность работы протокола WebSocket в {{ api-gw-full-name }}: исправлена некорректная обработка ping-событий, устранено зависание долгоживущих соединений, оптимизирована обработка событий.

## Май 2025 {#may-2025}

### Обновления {#updates}

* Добавлена поддержка [интеграции с {{ sw-full-name }}](operations/spec-constructor/workflows.md).

## Март 2025 {#march-2025}

### Обновления {#updates}

* Добавлена настройка таймаута обработки запроса.

## Февраль 2025 {#february-2025}

### Исправления и улучшения {#fixes-improvements}

* Добавлен вывод ошибок в логи работы API-шлюза при использовании [интеграции с {{ yds-full-name }}](concepts/extensions/datastreams.md).

## Январь 2025 {#january-2025}

### Обновления {#updates}

* Обновлен механизм распределения нагрузки:
    * Формат служебного домена API-шлюза изменился с `https://d5ds7sk1ahjl********.apigw.yandexcloud.net` на `{{ api-host-apigw }}` — новый формат содержит на один уровень больше.
    * Увеличилось количество внешних IP-адресов, которые обрабатывают запросы пользователей, — теперь у одного API-шлюза может быть несколько IP-адресов.

    Новый механизм позволяет сохранить стабильность сервиса при растущей нагрузке.

## Ноябрь 2024 {#november-2024}

### Обновления {#updates}

* Добавлена поддержка меток.

## Сентябрь — октябрь 2024 {#sept-oct-2024}

### Обновления {#updates}

* Добавлена поддержка [обработчика ошибок валидации](concepts/extensions/validator.md#errorhandler).

### Исправления и улучшения {#fixes-improvements}

* Улучшена форма для [интеграции с {{ ai-studio-full-name }}](operations/spec-constructor/yagpt.md) в конструкторе спецификаций.
* Обновлена [интеграция с {{ objstorage-full-name }}](operations/spec-constructor/object-storage.md): изменена логика управления кодом ответа, который возвращается, если в указанном бакете отсутствует запрашиваемый объект.

## Август 2024 {#august-2024}

### Обновления {#updates}

* Добавлена поддержка [интеграции с {{ yagpt-name }}](operations/spec-constructor/yagpt.md).
* Добавлена поддержка [интеграции с {{ sws-full-name }}](concepts/extensions/sws.md).
* Добавлена поддержка расширений:
    * `x-yc-status-mapping` — [замена кода ответа](concepts/extensions/status-mapping.md);
    * `x-yc-schema-mapping` — [преобразование тела ответа и запроса](concepts/extensions/schema-mapping.md).

## Июль 2024 {#july-2024}

### Обновления {#updates}

* Добавлена поддержка [триггеров](concepts/trigger/index.md), которые отправляют сообщения в WebSocket-соединения.

### Исправления и улучшения {#fixes-improvements}

* Исправлены ошибки при [выборе обработчика](concepts/index.md#algorithm) в OpenAPI-спецификации.

## Май — июнь 2024 {#may-june-2024}

### Обновления {#updates}

* Добавлена поддержка [конструктора спецификаций](operations/spec-constructor/index.md).

## Апрель 2024 {#april-2024}

### Обновления {#updates}

* В расширение [x-yc-apigateway-authorizer:jwt](concepts/extensions/jwt-authorizer.md) добавлены:
    * альтернативное название параметра `scopes` — `scp`.
    * возможность указать массив в качестве типа данных одного из объектов `scopes`/`scp`.
* Добавлена поддержка автоматической отправки результата вызова интеграции в [WebSocket-соединение](concepts/extensions/websocket.md) при выполнении операции `x-yc-apigateway-websocket-connect`.

### Исправления и улучшения {#fixes-improvements}

* Удалено требование для [пользовательской сети](concepts/networking.md#user-network) иметь подсеть в зоне доступности `ru-central1-c` в связи с [выводом этой зоны из эксплуатации](../overview/concepts/region.md).

## Март 2024 {#march-2024}

### Обновления {#updates}

* Добавлен параметр `default_object` в расширение спецификации OpenAPI для [интеграции с {{ objstorage-full-name }}](concepts/extensions/object-storage.md).
* Добавлена поддержка подстановки параметров в `error_object` и `default_object` в расширении спецификации OpenAPI для интеграции с {{ objstorage-full-name }}.
* Добавлена поддержка передачи заголовков `Via` и `Www-Authenticate` из ответа интеграций.
* Добавлена поддержка автоматической отправки в веб-сокет ответа интеграции в [операции](concepts/extensions/websocket.md#connect) `x-yc-apigateway-websocket-connect`.

## Январь — февраль 2024 {#jan-feb-2024}

### Обновления {#updates}

* Добавлена поддержка настроек логирования для API-шлюза в {{ TF }}.
* Добавлена передача контекста авторизации в интеграции [Обращение по HTTP](concepts/extensions/http.md).
* Добавлено дополнительное сообщение в ответ от API-шлюза при ошибке валидации ответа от [функции {{ sf-name }}, которая используется для авторизации HTTP-запроса](concepts/extensions/function-authorizer.md).

### Исправления и улучшения {#fixes-improvements}

* Исправлена ошибка валидации названий переменных в спецификации API-шлюза.
* Исправлена ошибка передачи массива значений query-параметров в интеграции [Обращение по HTTP](concepts/extensions/http.md).
* Уменьшено время ответа API-шлюза при большом RPS.
