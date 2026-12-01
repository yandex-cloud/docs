`parser` — правила конвертации, которые определяются одним из выбранных парсеров:

* `auditTrailsV1Parser` — парсер для логов сервиса [{{ at-name }}](../../../../../audit-trails/).

* `cloudLoggingParser` — парсер для логов сервиса [{{ cloud-logging-short-name }}](../../../../../logging/migration-to-monium.md).

* `jsonParser` или `tskvParser` — парсеры JSON и TSKV, соответственно.

    Поля, задающие параметры их работы, одинаковы для обоих парсеров:

    * `dataSchema` — схема данных, представленная либо в виде JSON-объекта с описанием схемы, либо в виде списка полей:

        * `fields` — схема в виде JSON-объекта. Объект содержит в себе массив JSON-объектов, которые описывают отдельные колонки.

        * `jsonFields` — схема в виде списка JSON-полей.

    * `nullKeysAllowed` — задайте значение `true` для этого поля, чтобы разрешить значение `null` в ключевых колонках.

    * `addRestColumn` — задайте значение `true` для этого поля, чтобы поля, отсутствующие в схеме, попадали в колонку `_rest`.

    * `unescapeStringValues` — задайте значение `true` для этого поля, чтобы убрать кавычки из строковых переменных (если этого не сделать, значения строковых полей останутся без изменений).

* `debeziumCdcParser` — парсер для данных в формате Debezium CDC с поддержкой {{ schema-registry-name }}.

    Парсер поддерживает два типа {{ schema-registry-name }}:

    * `confluentSchemaRegistry` — настройки для Confluent {{ schema-registry-name }}:

        * `url` — URL {{ schema-registry-name }}.
        * `auth` — параметры аутентификации:
            * `username` — имя пользователя.
            * `password` — пароль.
        * `caCertificate` — CA-сертификат для проверки подлинности сервера (опционально).

    * `yandexSchemaRegistry` — настройки для {{ schema-registry-full-name }}:

        * `namespaceId` — идентификатор пространства имен в {{ schema-registry-full-name }}.
