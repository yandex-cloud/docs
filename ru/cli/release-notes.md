---
title: Список релизов CLI
description: На странице представлены релизы CLI, а также изменения в каждом из них.
alternate:
  - href: ru/cli/release-notes.md
    type: text/markdown
    title: Markdown version
---

# Релизы {{ yandex-cloud }} CLI

## Текущая версия {#latest-release}

### Версия 1.59.0 (25.12.26) {#v-1-59-0}

#### {{ mtr-name }} {#v-1-59-0-mtr-name}

* Добавлены настройки автомасштабирования воркеров `cpu-utilization-target`, `query-memory-utilization-target`, `scale-down-stabilization-window`, `scale-to-zero-idle-timeout` и `drain-timeout` в параметр `--worker` команд для управления кластерами:
  * `yc managed-trino cluster create`;
  * `yc managed-trino cluster update`.

#### {{ org-full-name }} {#v-1-59-0-org-name}

* Исправлен выбор субъекта при назначении ролей для OAuth и SAML-приложений и пулов пользователей. Команда `set-access-bindings` теперь предупреждает о замене всех назначений.

## Предыдущие релизы {#previous-release}

### Версия 1.58.0 (24.12.26) {#v-1-58-0}

#### {{ cloud-registry-name }} {#v-1-58-0-cloud-registry-name}

* Добавлена команда `yc cloud-registry create-long-token` для получения токена доступа к артефактам через браузерную авторизацию.

#### {{ mpg-name }} {#v-1-58-0-mpg-name}

* Добавлены параметры `--balancer-enabled` и `--balancer-port` в команды для настройки внутреннего балансировщика {{ PG }}:
  * `yc managed-postgresql cluster create`;
  * `yc managed-postgresql cluster update`;
  * `yc managed-postgresql cluster restore`.

#### {{ org-full-name }} {#v-1-58-0-org-name}

* Добавлены команды для управления ролями и назначениями пользователей в приложениях со ссылкой:
  * `yc organization-manager idp application linked application list-access-bindings`;
  * `yc organization-manager idp application linked application set-access-bindings`;
  * `yc organization-manager idp application linked application add-access-bindings`;
  * `yc organization-manager idp application linked application remove-access-bindings`;
  * `yc organization-manager idp application linked application list-assignments`;
  * `yc organization-manager idp application linked application add-assignments`;
  * `yc organization-manager idp application linked application remove-assignments`.

### Версия 1.57.0 (23.12.26) {#v-1-57-0}

#### {{ metastore-name }} {#v-1-57-0-metastore-name}

* Добавлены параметры `--maintenance-window-slot` и `--maintenance-anytime` в команды для настройки слотов обслуживания:
  * `yc managed-metastore cluster create`;
  * `yc managed-metastore cluster update`.

#### {{ maf-name }} {#v-1-57-0-maf-name}

* Добавлены параметры `--maintenance-window-slot` и `--maintenance-anytime` в команды для настройки слотов обслуживания:
  * `yc managed-airflow cluster create`;
  * `yc managed-airflow cluster update`.

#### {{ mkf-name }} {#v-1-57-0-mkf-name}

* Добавлены параметры `--maintenance-window-slot` и `--maintenance-anytime` в команды для настройки слотов обслуживания:
  * `yc managed-kafka cluster create`;
  * `yc managed-kafka cluster update`.

#### {{ mmy-name }} {#v-1-57-0-mmy-name}

* Добавлены параметры `--maintenance-window-slot` и `--maintenance-anytime` в команды для настройки слотов обслуживания:
  * `yc managed-mysql cluster create`;
  * `yc managed-mysql cluster update`;
  * `yc managed-mysql cluster restore`.

#### {{ mos-name }} {#v-1-57-0-mos-name}

* Добавлены параметры `--maintenance-window-slot` и `--maintenance-anytime` в команды для настройки слотов обслуживания:
  * `yc managed-opensearch cluster create`;
  * `yc managed-opensearch cluster update`;
  * `yc managed-opensearch cluster restore`.

#### {{ mrd-name }} {#v-1-57-0-mrd-name}

* Добавлены параметры `--maintenance-window-slot` и `--maintenance-anytime` в команды для настройки слотов обслуживания:
  * `yc managed-redis cluster create`;
  * `yc managed-redis cluster update`;
  * `yc managed-redis cluster restore`.

#### {{ msp-name }} {#v-1-57-0-msp-name}

* Добавлены параметры `--maintenance-window-slot` и `--maintenance-anytime` в команды для настройки слотов обслуживания:
  * `yc managed-spark cluster create`;
  * `yc managed-spark cluster update`.

#### {{ mtr-name }} {#v-1-57-0-mtr-name}

* Добавлены параметры `--maintenance-window-slot` и `--maintenance-anytime` в команды для настройки слотов обслуживания:
  * `yc managed-trino cluster create`;
  * `yc managed-trino cluster update`.

#### {{ org-full-name }} {#v-1-57-0-org-name}

* Добавлена группа команд `yc organization-manager idp application linked application` для управления приложениями со ссылкой:
  * `yc organization-manager idp application linked application get`;
  * `yc organization-manager idp application linked application list`;
  * `yc organization-manager idp application linked application create`;
  * `yc organization-manager idp application linked application update`;
  * `yc organization-manager idp application linked application delete`;
  * `yc organization-manager idp application linked application suspend`;
  * `yc organization-manager idp application linked application reactivate`.

### Версия 1.56.0 (22.12.26) {#v-1-56-0}

#### {{ metastore-name }} {#v-1-56-0-metastore-name}

* Для отправки логов в {{ monium-name }} используйте `--logging` и `--logging-min-level` вместо `--log-enabled` и `--log-min-level`. Параметры `--log-folder-id` и `--log-group-id` удалены из команд:
  * `yc managed-metastore cluster create`;
  * `yc managed-metastore cluster update`.

#### {{ at-name }} {#v-1-56-0-at-name}

* Добавлен параметр `--destination-serverless-trigger-id` в команды создания и изменения трейла для отправки событий аудита в триггер Serverless:
  * `yc audit-trails trail create`;
  * `yc audit-trails trail update`.

#### {{ maf-name }} {#v-1-56-0-maf-name}

* Для отправки логов в {{ monium-name }} используйте `--logging` и `--logging-min-level` вместо `--log-enabled` и `--log-min-level`. Параметры `--log-folder-id` и `--log-group-id` удалены из команд:
  * `yc managed-airflow cluster create`;
  * `yc managed-airflow cluster update`.

#### {{ mkf-name }} {#v-1-56-0-mkf-name}

* Добавлен параметр `--dedicated` в команду `yc managed-kafka connector-iceberg-sink create` для размещения воркеров коннектора на выделенных хостах.
* Добавлены параметры `--bucket-name`, `--service-account-id` в команды для подключения Iceberg Sink коннектора на выделенных хостах к {{ objstorage-name }} через сервисный аккаунт:
  * `yc managed-kafka connector-iceberg-sink create`;
  * `yc managed-kafka connector-iceberg-sink update`.

#### {{ msp-name }} {#v-1-56-0-msp-name}

* Для отправки логов в {{ monium-name }} используйте `--logging` вместо `--log-enabled`. Параметры `--log-folder-id` и `--log-group-id` удалены из команд:
  * `yc managed-spark cluster create`;
  * `yc managed-spark cluster update`.

#### {{ mtr-name }} {#v-1-56-0-mtr-name}

* Для отправки логов в {{ monium-name }} используйте `--logging` и `--logging-min-level` вместо `--log-enabled` и `--log-min-level`. Параметры `--log-folder-id` и `--log-group-id` удалены из команд:
  * `yc managed-trino cluster create`;
  * `yc managed-trino cluster update`.

#### {{ org-full-name }} {#v-1-56-0-org-name}

* Добавлен параметр `--expires-at` для указания срока действия учетной записи пользователя в командах:
  * `yc organization-manager idp user create`;
  * `yc organization-manager idp user update`;
  * `yc organization-manager idp user suspend`.

### Версия 1.55.0 (18.12.26) {#v-1-55-0}

#### {{ org-full-name }} {#v-1-55-0-org-name}

Добавлены параметры `--visible-in-my-apps`, `--display-name` и `--sign-on-url` для настройки SAML-приложения на портале «Мои приложения» в командах:
  
  * `yc organization-manager idp application saml application create`;
  * `yc organization-manager idp application saml application update`.

#### Изменения в системных командах CLI {#v-1-55-0-yc}

* Если указанный в `--config` файл отсутствует, `yc` сообщает путь к нему до обращения к сервису. Команды `init`, `config set` и `config profile create` по-прежнему могут создать новый файл.
* Добавлены автоматические проверки установки обновления `yc` и сохранения предыдущей версии при ошибке загрузки или запуска новой версии.

### Версия 1.54.0 (17.12.26) {#v-1-54-0}

#### {{ container-registry-name }} {#v-1-54-0-container-registry-name}

Исправлена ошибка при выполнении команды `yc container registry configure-docker`, если переменная окружения `HOME` пуста или не задана.

#### {{ cr-name }} {#v-1-54-0-cr-name}

Добавлен параметр `--limit` в команду `yc cloudrouter v2 routing-instance list-peerings` для ограничения количества пирингов в выдаче.

#### {{ iam-name }} {#v-1-54-0-iam-name}

Добавлен параметр `--initiate-login-uri` для настройки адреса входа в OAuth-клиент по инициативе третьей стороны в командах:
  
  * `yc iam oauth-client create`;
  * `yc iam oauth-client update`.

#### {{ iot-name }} {#v-1-54-0-iot-name}

Удалена группа команд `yc iot` в связи с отключением публичного API IoT Core и выведением сервиса из эксплуатации.

#### {{ mkf-name }} {#v-1-54-0-mkf-name}

Восстановлены команды управления техническим обслуживанием в коротком пути и в дереве `v0`:
  
  * `yc managed-kafka maintenance get`;
  * `yc managed-kafka maintenance list`;
  * `yc managed-kafka maintenance reschedule`.

#### {{ mmg-name }} {#v-1-54-0-mmg-name}

Восстановлены команды управления техническим обслуживанием в коротком пути и в дереве `v0`:
  
  * `yc managed-mongodb maintenance get`;
  * `yc managed-mongodb maintenance list`;
  * `yc managed-mongodb maintenance reschedule`.

#### {{ org-full-name }} {#v-1-54-0-org-name}

* Добавлены команды для просмотра и снятия блокировки входа после неудачных попыток ввода пароля:
  
  * `yc organization-manager idp user get-block`;
  * `yc organization-manager idp user remove-block`.
    
* Добавлены параметры `--visible-in-my-apps`, `--display-name` и `--target-link-uri` для настройки OAuth-приложения на портале «Мои приложения» в командах:
  
  * `yc organization-manager idp application oauth application create`;
  * `yc organization-manager idp application oauth application update`.

#### {{ sws-name }} {#v-1-54-0-sws-name}

Добавлена группа команд `yc smartwebsecurity solid-waf` для управления профилями Solid WAF:
  
  * `yc smartwebsecurity solid-waf solid-waf-profile get`;
  * `yc smartwebsecurity solid-waf solid-waf-profile list`;
  * `yc smartwebsecurity solid-waf solid-waf-profile create`;
  * `yc smartwebsecurity solid-waf solid-waf-profile update`;
  * `yc smartwebsecurity solid-waf solid-waf-profile delete`;
  * `yc smartwebsecurity solid-waf solid-waf-profile list-operation`.

#### Изменения в системных командах CLI {#v-1-54-0-yc}

* Скрипт `install.sh` теперь сохраняет установленную версию `yc`, если загруженный файл пуст или команда `yc version` завершается с ошибкой.
* Исправлена обработка слишком больших чисел в составных параметрах. Если значение выходит за пределы `int32` или размер в байтах превышает максимум `int64`, команда сообщает об ошибке.
* Уточнены сообщения об ошибках записи скриптов автодополнения для Bash и Zsh и скриптов `yc auto-prompt shell-init`.
* В справке по `--subject` для команд управления правами добавлен пример с типом `federatedUser` для указания федеративного пользователя.
* После установки `yc` скрипт запускает `components post-update` для любой оболочки, включая fish, даже если настройка профиля отключена.
* Если каталог логов недоступен, `yc` удаляет временный лог после завершения команды. Файлы, путь к которым показан при ошибке, сохраняются для диагностики.

### Версия 1.53.0 (14.12.26) {#v-1-52-0}

#### {{ baremetal-name }} {#v-1-53-0-baremetal-name}

* В списках образов, подключений Private Cloud Connection, кластеров и версий {{ stackland-name }} в {{ baremetal-name }} v2 теперь видны идентификаторы.

#### {{ compute-name }} {#v-1-53-0-compute-name}

* Добавлены команды для управления правами доступа к пулам резервов ВМ:

  * `yc compute reserved-instance-pool list-access-bindings`;
  * `yc compute reserved-instance-pool set-access-bindings`;
  * `yc compute reserved-instance-pool add-access-binding`;
  * `yc compute reserved-instance-pool remove-access-binding`.
  
* Добавлены параметры `--placement-group-id` и `--placement-group-partition` в команду `yc compute reserved-instance-pool create` для настройки группы размещения пула.

#### {{ org-full-name }} {#v-1-53-0-org-name}

* Добавлена поддержка условий CEL через флаг `--cel-expression` и поле `cel-expression` параметра `--access-binding` в командах:

  * `yc organization-manager organization add-access-binding`;
  * `yc organization-manager organization remove-access-binding`;
  * `yc organization-manager organization set-access-bindings`.

#### {{ resmgr-name }} {#v-1-53-0-resmgr-name}

* Добавлена поддержка условий Common Expression Language (CEL) через флаг `--cel-expression` и поле `cel-expression` параметра `--access-binding` в командах:

  * `yc resource-manager cloud add-access-binding`;
  * `yc resource-manager cloud remove-access-binding`;
  * `yc resource-manager cloud set-access-bindings`;
  * `yc resource-manager folder add-access-binding`;
  * `yc resource-manager folder remove-access-binding`;
  * `yc resource-manager folder set-access-bindings`.

#### {{ serverless-containers-name }} {#v-1-53-0-serverless-containers-name}

* Добавлена опция `aws-v2-http-endpoint` параметра `--metadata-options` в команду `yc serverless container revision deploy` для настройки IMDSv2 при развертывании ревизии контейнера.

#### {{ sf-name }} {#v-1-53-0-sf-name}

* Добавлена опция `aws-v2-http-endpoint` параметра `--metadata-options` в команду `yc serverless function version create` для настройки IMDSv2 при создании версии функции.

### Версия 1.52.0 (10.12.26) {#v-1-52-0}

#### {{ cr-name }} {#v-1-52-0-cr-name}

* Добавлена группа команд `yc cloudrouter zonal-shift` для снятия нагрузки с экземпляров маршрутизации в зоне:

  * `yc cloudrouter zonal-shift disable-routing-instances`;
  * `yc cloudrouter zonal-shift enable-routing-instances`;
  * `yc cloudrouter zonal-shift list-disabled-routing-instances`.

* Из команд `yc cloudrouter v2 peering create` и `yc cloudrouter v2 routing-instance create` удален параметр `--region-id`. Сервис выбирает регион по умолчанию. Поле `region_id` удалено из вывода пирингов и экземпляров маршрутизации.

#### {{ sws-name }} {#v-1-52-0-sws-name}

Исправлен подсчет наборов правил в выводе команды `yc smartwebsecurity waf waf-profile list` для профилей с основным набором правил старого формата.

#### Изменения в системных командах CLI {#v-1-52-0-yc}

При одновременном запуске нескольких команд с истекшим токеном федеративного аккаунта браузер для аутентификации открывается один раз. Остальные команды ожидают завершения аутентификации и используют полученный токен.

### Версия 1.51.0 (07.12.26) {#v-1-51-0}

#### {{ cr-name }} {#v-1-51-0-cr-name}

Добавлена команда `yc cloudrouter v2 routing-instance list-peerings` для просмотра списка пирингов экземпляра маршрутизации.

#### {{ mmy-name }} {#v-1-51-0-mmy-name}

Добавлена поддержка чтения и изменения настроек кластеров MySQL 9.7 в командах:

* `yc managed-mysql cluster get`;
* `yc managed-mysql cluster update-config`.

#### {{ mpg-name }} {#v-1-51-0-mpg-name}

* Добавлен параметр `--client-tls-mode` для настройки режима TLS клиентских подключений к Odyssey в команды:

  * `yc managed-postgresql cluster create`;
  * `yc managed-postgresql cluster update`;
  * `yc managed-postgresql cluster restore`.

  Режим `CLIENT_TLS_MODE_ALLOW` требует TLS для подключений к хостам с публичным доступом и допускает подключения с TLS и без него к остальным хостам. Режим `CLIENT_TLS_MODE_REQUIRE` требует TLS для всех клиентских подключений.

  Если параметр не указан, пуст или равен `CLIENT_TLS_MODE_UNSPECIFIED`, при создании кластера используется `CLIENT_TLS_MODE_REQUIRE`, при изменении сохраняется текущий режим, а при восстановлении наследуется режим исходного кластера.

* В табличный вывод команд для просмотра нескольких кластеров добавлен столбец `CLIENT TLS MODE`:

  * `yc managed-postgresql cluster get`;
  * `yc managed-postgresql cluster list`.

  При просмотре одного кластера команда `yc managed-postgresql cluster get` выводит режим TLS в поле `config.client_tls_mode`, если значение отличается от `CLIENT_TLS_MODE_UNSPECIFIED`.

#### {{ objstorage-name }} {#v-1-51-0-objstorage-name}

* Добавлен параметр `--encoding-type` со значением `url` в команду `yc storage s3api list-objects` для получения ключей объектов в URL-кодировке.
* В пример конфигурации жизненного цикла, генерируемый с помощью параметра `--generate-lifecycle-skeleton` команды `yc storage bucket update`, добавлен параметр `newer_noncurrent_versions`.

#### {{ sf-name }} {#v-1-51-0-sf-name}

Удалены команды создания и изменения триггеров для IoT Core в связи с прекращением поддержки источников IoT Core и IoT Core Broker:

* `yc serverless trigger create internet-of-things`;
* `yc serverless trigger create iot-broker`;
* `yc serverless trigger update internet-of-things`;
* `yc serverless trigger update iot-broker`;
* `yc serverless trigger v2 create internet-of-things`;
* `yc serverless trigger v2 create iot-broker`;
* `yc serverless trigger v2 update internet-of-things`;
* `yc serverless trigger v2 update iot-broker`.

#### {{ sws-name }} {#v-1-51-0-sws-name}

Исправлен табличный вывод списков профилей ARL и WAF в командах:

* `yc smartwebsecurity advanced-rate-limiter advanced-rate-limiter-profile list`;
* `yc smartwebsecurity waf waf-profile list`.

### Версия 1.50.0 (03.12.26) {#v-1-50-0}

#### {{ baremetal-name }} {#v-1-50-0-baremetal-name}

* Добавлены команды для просмотра и изменения прав доступа к приватным подсетям и VRF в API v2:
  * `yc baremetal v2 private-subnet list-access-bindings`;
  * `yc baremetal v2 private-subnet set-access-bindings`;
  * `yc baremetal v2 private-subnet update-access-bindings`;
  * `yc baremetal v2 vrf list-access-bindings`;
  * `yc baremetal v2 vrf set-access-bindings`;
  * `yc baremetal v2 vrf update-access-bindings`.

#### {{ cr-name }} {#v-1-50-0-cr-name}

* Из команд `yc cloudrouter v2 peering create` и `yc cloudrouter v2 peering update` удалены параметры `--import-routing-policy-ids` и `--export-routing-policy-ids`. Значение `VPC_VIRTUAL_NETWORK` больше не поддерживается параметром `--peer-type` команды `yc cloudrouter v2 peering create`.
* В командах `yc cloudrouter v2 routing-instance create` и `yc cloudrouter v2 peering create` параметр `--region-id` стал необязательным: если он не указан, используется регион по умолчанию.

#### {{ interconnect-name }} {#v-1-50-0-interconnect-name}

* Исправлена ошибка при выводе списков партнеров и точек присутствия в табличном формате:
  * `yc cic partner list`;
  * `yc cic point-of-presence list`.

#### {{ mch-name }} {#v-1-50-0-mch-name}

* Добавлена генерируемая команда `yc managed-clickhouse v1 version list` для просмотра доступных версий ClickHouse с поддержкой пагинации.
* Добавлены генерируемые команды `yc managed-clickhouse v1 resource-preset list` и `yc managed-clickhouse v1 resource-preset get` для просмотра доступных конфигураций ресурсов ClickHouse.
* Добавлены генерируемые команды `yc managed-clickhouse v1 extension list` и `yc managed-clickhouse v1 extension get` для просмотра доступных расширений ClickHouse.
* В команде `yc managed-clickhouse cluster add-external-dictionary` параметр `--structure-attribute` теперь обязателен только для типов размещения `SSD_CACHE` и `COMPLEX_KEY_SSD_CACHE`.

#### {{ mgp-name }} {#v-1-50-0-mgp-name}

* Для выбора каталога доставки логов используйте `--log-folder-id`. Параметр `--log-group-id` удален из следующих команд:
  * `yc managed-greenplum cluster create`;
  * `yc managed-greenplum cluster update`.

#### {{ resmgr-name }} {#v-1-50-0-resmgr-name}

* Исправлен резолвинг агентских сервисных аккаунтов в командах управления доступом `yc resource-manager cloud` и `yc resource-manager folder`.

#### {{ sf-name }} {#v-1-50-0-sf-name}

* Добавлены команды создания и обновления триггеров для сообществ ВКонтакте:
  * `yc serverless trigger v2 create vk`;
  * `yc serverless trigger v2 update vk`.
* Удалена группа команд `yc serverless mdbproxy` в связи с прекращением поддержки MDB Proxy.

#### Изменения в системных командах CLI {#v-1-50-0-yc}

* Добавлен параметр `--agent` для работы с `yc` через JSON. Агенты могут получать список команд, узнавать их параметры и обрабатывать результаты и ошибки в одном формате.
* Команда `yc components update` использует меньше оперативной памяти при скачивании обновления.
* Команда `yc --version` снова выводит версию CLI вместо справки.

### Версия 1.49.0 (30.11.26) {#v-1-49-0}

#### {{ api-gw-name }} {#v-1-49-0-api-gw-name}

* Убран вывод операции после успешного синхронного выполнения команд:
  * `yc serverless api-gateway add-domain`;
  * `yc serverless api-gateway remove-domain`.

#### Изменения в системных командах CLI {#v-1-49-0-yc}

* Исправлена обработка глобальных параметров `--token`, `--endpoint`, `--jq` и `--format` для команд версии `v0`, в том числе при выборе версии сервиса через конфигурацию.

### Версия 1.48.0 (26.11.26) {#v-1-48-0}

#### {{ mch-name }} {#v-1-48-0-mch-name}

Добавлены параметры `--maintenance-window-slot` и `--maintenance-anytime` в команды для настройки слотов обслуживания:
* `yc managed-clickhouse cluster create`;
* `yc managed-clickhouse cluster restore`;
* `yc managed-clickhouse cluster update`.

#### {{ mgp-name }} {#v-1-48-0-mgp-name}

Добавлены параметры `--maintenance-window-slot` и `--maintenance-anytime` в команды для настройки слотов обслуживания:
* `yc managed-greenplum cluster create`;
* `yc managed-greenplum cluster restore`;
* `yc managed-greenplum cluster update`.

#### {{ mkf-name }} {#v-1-48-0-mkf-name}

Добавлены параметры `--zookeeper-zone-ids` и `--controller-zone-ids` для размещения узлов ZooKeeper и выделенных контроллеров KRaft независимо от зон брокеров в командах:
* `yc managed-kafka cluster create`;
* `yc managed-kafka cluster update`.

#### {{ mmg-name }} {#v-1-48-0-mmg-name}

* Добавлена команда `yc managed-mongodb connect` для подключения к кластеру с IAM-аутентификацией.
* Добавлены параметры `--maintenance-window-slot` и `--maintenance-anytime` в команды для настройки слотов обслуживания:
  * `yc managed-mongodb cluster create`;
  * `yc managed-mongodb cluster restore`;
  * `yc managed-mongodb cluster update`.

#### {{ mpg-name }} {#v-1-48-0-mpg-name}

* Добавлен параметр `--backup-priority` для задания приоритета хоста как источника резервной копии в команду `yc managed-postgresql hosts update`.
* Добавлен ключ `backup-priority` для параметра `--host`, задающий приоритет хоста как источника резервной копии, в команды:
  * `yc managed-postgresql cluster create`;
  * `yc managed-postgresql cluster restore`;
  * `yc managed-postgresql hosts add`.

#### {{ mrd-name }} {#v-1-48-0-mrd-name}

Добавлена команда `yc managed-redis connect` для подключения к кластеру с IAM-аутентификацией.

#### {{ mspqr-name }} {#v-1-48-0-mspqr-name}

Добавлены параметры `--maintenance-window-slot` и `--maintenance-anytime` в команды для настройки слотов обслуживания:
* `yc managed-sharded-postgresql cluster create`;
* `yc managed-sharded-postgresql cluster restore`;
* `yc managed-sharded-postgresql cluster update`.

#### {{ vpc-name }} {#v-1-48-0-vpc-name}

Добавлена команда `yc vpc private-endpoint list-yandex-cloud-services` для просмотра списка сервисов {{ yandex-cloud }}, доступных через сервисные подключения.

#### Изменения в системных командах CLI {#v-1-48-0-yc}

Уменьшен размер статического Bash-автодополнения и ускорено его подключение при запуске оболочки.

### Версия 1.47.0 (19.11.26) {#v-1-47-0}

#### {{ cloud-desktop-name }} {#v-1-47-0-cloud-desktop-name}

* Удалена группа команд `yc desktops`.

#### {{ mgl-name }} {#v-1-47-0-mgl-name}

* Добавлена команда `yc managed-gitlab instance list-backups` для просмотра списка резервных копий инстанса.
* Добавлены команды для подготовки загрузки и получения ссылок для скачивания резервной копии:
  * `yc managed-gitlab instance prepare-backup-upload`;
  * `yc managed-gitlab instance get-backup-download-urls`.

#### {{ mkf-name }} {#v-1-47-0-mkf-name}

* Добавлена группа команд `yc managed-kafka connector-mirror-checkpoint` для добавления коннектора MirrorMaker Checkpoint:
  * `yc managed-kafka connector-mirror-checkpoint create`;
  * `yc managed-kafka connector-mirror-checkpoint update`.

#### {{ org-full-name }} {#v-1-47-0-org-name}

* Добавлен параметр `--sspr-policies` в команды `yc organization-manager mfa-enforcement create` и `yc organization-manager mfa-enforcement update` для задания способа самостоятельного сброса пароля пользователями.

### Версия 1.46.0 (16.11.26) {#v-1-46-0}

#### Изменения в системных командах CLI {#v-1-46-0-yc}

* Исправлена ошибка при одновременном сохранении конфигурации из нескольких процессов CLI.

### Версия 1.45.0 (12.11.26) {#v-1-45-0}

#### {{ at-name }} {#v-1-45-0-at-name}

* Добавлен параметр `--destination-monium` в команды для отправки событий аудита в Monium:
  * `yc audit-trails trail create`;
  * `yc audit-trails trail update`.

#### {{ mgp-name }} {#v-1-45-0-mgp-name}

* В команду `yc managed-greenplum cluster update` добавлен параметр `--connection-pooling-discard` для управления очисткой серверных соединений при возврате в пул. В команду `yc managed-greenplum cluster create` добавлены все параметры управления пулом — `--connection-pooling-mode`, `--connection-pooling-size`, `--connection-pooling-client-idle-timeout`, `--connection-pooling-idle-in-transaction-timeout` и `--connection-pooling-discard`:
  * `yc managed-greenplum cluster create`;
  * `yc managed-greenplum cluster update`.

### Версия 1.44.0 (05.11.26) {#v-1-44-0}

#### {{ mch-name }} {#v-1-44-0-mch-name}

* Добавлен параметр `--cloud-storage-bucket-max-size` в команды для задания максимального размера бакета гибридного хранилища:
  * `yc managed-clickhouse cluster create`;
  * `yc managed-clickhouse cluster update`;
  * `yc managed-clickhouse cluster restore`.

#### {{ mmg-name }} {#v-1-44-0-mmg-name}

* Добавлена группа команд `yc managed-mongodb balancer` для управления балансировщиком шардированного кластера:
  * `yc managed-mongodb balancer enable`;
  * `yc managed-mongodb balancer disable`.

#### {{ ydb-name }} {#v-1-44-0-ydb-name}

* Добавлен параметр `--paths-to-restore` в команду `yc ydb database restore` для восстановления выбранных путей из резервной копии.

### Версия 1.43.0 (02.11.26) {#v-1-43-0}

#### {{ mch-name }} {#v-1-43-0-mch-name}

* Добавлена команда `yc managed-clickhouse database update` для изменения режима защиты базы данных от удаления.
* Добавлен параметр `--deletion-protection` со значениями `inherited` (по умолчанию), `enabled`, `disabled` в команды для управления защитой от удаления баз данных и пользователей:
  * `yc managed-clickhouse database create`;
  * `yc managed-clickhouse user create`;
  * `yc managed-clickhouse user update`.

#### {{ mpg-name }} {#v-1-43-0-mpg-name}

* Команды управления окнами запрета изменений перенесены в группу `maintenance change-freeze`; старый путь `change-freeze` оставлен для совместимости и помечен устаревшим.

### Версия 1.42.0 (26.10.26) {#v-1-42-0}

#### {{ dataproc-name }} {#v-1-42-0-dataproc-name}

* Удалены группы команд `yc dataproc change-freeze` и `yc dataproc v0 change-freeze`, поскольку плановое обслуживание не поддерживается.

### Версия 1.41.0 (12.10.26) {#v-1-41-0}

#### {{ org-full-name }} {#v-1-41-0-org-name}

* Добавлена группа команд `yc organization-manager authentication-policy-rule` для управления правилами политики аутентификации:
  * `yc organization-manager authentication-policy-rule get`;
  * `yc organization-manager authentication-policy-rule list`;
  * `yc organization-manager authentication-policy-rule create`;
  * `yc organization-manager authentication-policy-rule update`;
  * `yc organization-manager authentication-policy-rule delete`;
  * `yc organization-manager authentication-policy-rule activate`;
  * `yc organization-manager authentication-policy-rule deactivate`.

### Версия 1.40.0 (05.10.26) {#v-1-40-0}

#### {{ at-name }} {#v-1-40-0-at-name}

* Добавлен параметр `--destination-bucket-aggregation-period` в команды управления трейлами для настройки периода выгрузки событий в {{ objstorage-name }}:
  * `yc audit-trails trail create`;
  * `yc audit-trails trail update`.

#### {{ iam-name }} {#v-1-40-0-iam-name}

* Исправлено аварийное завершение команды `yc iam revoke-token` после успешного отзыва IAM-токена.

#### {{ mos-name }} {#v-1-40-0-mos-name}

* Добавлены команды для защиты кластера от опасных изменений:
  * `yc managed-opensearch cluster disable-protection`;
  * `yc managed-opensearch cluster enable-protection`.

#### Изменения в системных командах CLI {#v-1-40-0-yc}

* Добавлено предупреждение об устаревании аутентификации с помощью OAuth-токена Yandex ID.

### Версия 1.39.0 (01.10.26) {#v-1-39-0}

#### Сервисы управляемых баз данных {#v-1-39-0-mdb}

* Добавлена группа команд `yc adviser` (псевдоним `yc recommendation`) для просмотра рекомендаций и их временного скрытия:
  * `yc adviser issue list`;
  * `yc adviser issue dismiss`;
  * `yc adviser issue get-dismissal-info`.

#### {{ sf-name }} {#v-1-39-0-sf-name}

* Добавлены команды управления триггерами для Яндекс Форм:
  * `yc serverless trigger v2 create yandex-forms`;
  * `yc serverless trigger v2 update yandex-forms`.

#### {{ iam-name }} {#v-1-39-0-iam-name}

* Добавлен параметр `--post-logout-redirect-uris` в команды для настройки адресов перенаправления после выхода из OAuth-клиента:
  * `yc iam oauth-client create`;
  * `yc iam oauth-client update`.
* В вывод команды `yc iam oauth-client get` добавлено поле `POST LOGOUT REDIRECT URIS` с адресами перенаправления после выхода из OAuth-клиента.

#### {{ mgp-name }} {#v-1-39-0-mgp-name}

* Добавлен параметр `--login` в команды управления пользователями:
  * `yc managed-greenplum users create`;
  * `yc managed-greenplum users update`.

### Версия 1.38.0 (28.09.26) {#v-1-38-0}

#### {{ sf-name }} {#v-1-38-0-sf-name}

* Добавлены команды управления триггерами для мессенджера MAX:
  * `yc serverless trigger v2 create max`;
  * `yc serverless trigger v2 update max`.

#### {{ cloud-registry-name }} {#v-1-38-0-cloud-registry-name}

* Добавлена команда `yc cloud-registry migration get-folder-migration-status-dashboard` для получения сводного статуса миграции реестров в каталоге.

### Версия 1.37.0 (24.09.26) {#v-1-37-0}

#### {{ baremetal-name }} {#v-1-37-0-baremetal-name}

* Добавлена команда `yc baremetal image list-compatible` для получения списка образов, совместимых с конфигурацией.

#### {{ cr-name }} {#v-1-37-0-cr-name}

* Добавлена группа команд `yc cloudrouter v2` для управления экземплярами маршрутизации и пирингом:
  * `yc cloudrouter v2 routing-instance`;
  * `yc cloudrouter v2 peering`.

#### {{ managed-k8s-name }} {#v-1-37-0-managed-k8s-name}

* В команды создания и изменения кластера добавлены параметры `--cluster-ipv4-range-list` и `--cluster-ipv6-range-list`, которые позволяют указать списки IPv4 и IPv6 CIDR-диапазонов для кластера {{ k8s }}:
  * `yc managed-kubernetes cluster create`;
  * `yc managed-kubernetes cluster update`.

#### {{ mmy-name }} {#v-1-37-0-mmy-name}

* В следующие команды добавлены параметры для настройки каталога создания подключений и их секретов в интеграции {{ connection-manager-name }} для {{ mmy-name }}:
  * `yc managed-mysql cluster create`;
  * `yc managed-mysql cluster restore`;
  * `yc managed-mysql cluster update`;
  * `yc managed-mysql user create`.
* В выводе следующих команд удалено устаревшее поле `connection_manager`; вместо него используется `user_connection_manager`:
  * `yc managed-mysql user get`;
  * `yc managed-mysql user list`;
  * `yc managed-mysql user create`.

#### {{ mpg-name }} {#v-1-37-0-mpg-name}

* В команды создания, изменения и восстановления кластера добавлены параметры `--maintenance-anytime` и `--maintenance-window-slot` для настройки нескольких слотов обслуживания с временем начала, длительностью и разрешением временной недоступности:
  * `yc managed-postgresql cluster create`;
  * `yc managed-postgresql cluster update`;
  * `yc managed-postgresql cluster restore`.

#### {{ mtr-name }} {#v-1-37-0-mtr-name}

* Добавлен параметр `--additional-properties` в команды для настройки дополнительных свойств кластера {{ TR }}:
  * `yc managed-trino cluster create`;
  * `yc managed-trino cluster update`.

### Версия 1.36.0 (21.09.26) {#v-1-36-0}

#### {{ mkf-name }} {#v-1-36-0-mkf-name}

* Добавлены параметры `--password-file` и `--password-from-stdin` в команды `managed-kafka user create` и `managed-kafka user update` для указания источника пароля:
  * `yc managed-kafka user create`;
  * `yc managed-kafka user update`.

#### {{ mmy-name }} {#v-1-36-0-mmy-name}

* Добавлены параметры `--password-file` и `--password-from-stdin` в команды `managed-mysql user create` и `managed-mysql user update` для указания источника пароля:
  * `yc managed-mysql user create`;
  * `yc managed-mysql user update`.

#### {{ mtr-name }} {#v-1-36-0-mtr-name}

* Добавлен параметр `--event-listener-data-catalog-enabled` в команды для управления обработчиком событий {{ data-catalog-name }}:
  * `yc managed-trino cluster create`;
  * `yc managed-trino cluster update`.

### Версия 1.35.1 (17.09.26) {#v-1-35-1}

#### Изменения в системных командах CLI {#v-1-35-1-yc}

Исправлено определение каталога при использовании глобального параметра `--folder-name`.

### Версия 1.35.0 (17.09.26) {#v-1-35-0}

#### {{ compute-name }} {#v-1-35-0-compute-name}

В команду `yc compute gpu-cluster create` добавлен параметр `--subnets` для указания количества подсетей GPU-кластера.

#### {{ iam-name }} {#v-1-35-0-iam-name}

В команде `yc iam subject-details get` параметр `--subject-id` заменен на `--subject-ids` для передачи списка идентификаторов через запятую.

#### {{ mch-name }} {#v-1-35-0-mch-name}

* Добавлена команда `yc managed-clickhouse cluster migrate-to-keeper`.
* Добавлена группа команд `yc managed-clickhouse maintenance` для просмотра запланированного технического обслуживания и переноса его сроков.
* Добавлены параметры для чтения пароля из файла (`--password-file`) и стандартного ввода (`--password-from-stdin`) в командах:

  * `yc managed-clickhouse user create`;
  * `yc managed-clickhouse user update`.

* Исправлено ограничение по роли при IAM-аутентификации пользовательских аккаунтов в команде `yc managed-clickhouse connect`.

#### {{ mgp-name }} {#v-1-35-0-mgp-name}

* Добавлена группа команд `yc managed-greenplum maintenance` для просмотра запланированного технического обслуживания и переноса его сроков.
* Добавлены параметры для чтения пароля из файла (`--password-file`) и стандартного ввода (`--password-from-stdin`) в командах:

  * `yc managed-greenplum user create`;
  * `yc managed-greenplum user update`.

#### {{ mkf-name }} {#v-1-35-0-mkf-name}

Добавлена группа команд `yc managed-kafka maintenance` для просмотра запланированного технического обслуживания и переноса его сроков.

#### {{ mmg-name }} {#v-1-35-0-mmg-name}

* Добавлена группа команд `yc managed-mongodb maintenance` для просмотра запланированного технического обслуживания и переноса его сроков.
* Добавлены параметры для чтения пароля из файла (`--password-file`) и стандартного ввода (`--password-from-stdin`) в командах:

  * `yc managed-mongodb user create`;
  * `yc managed-mongodb user update`.

#### {{ mmy-name }} {#v-1-35-0-mmy-name}

Добавлена группа команд `yc managed-mysql maintenance` для просмотра запланированного технического обслуживания и переноса его сроков.

#### {{ mos-name }} {#v-1-35-0-mos-name}

* Добавлена группа команд `yc managed-opensearch maintenance` для просмотра запланированного технического обслуживания и переноса его сроков.

#### {{ mpg-name }} {#v-1-35-0-mpg-name}

* Добавлена группа команд `yc managed-postgresql maintenance` для просмотра запланированного технического обслуживания и переноса его сроков.
* Добавлены параметры для чтения пароля из файла (`--password-file`) и стандартного ввода (`--password-from-stdin`) в командах:

  * `yc managed-postgresql user create`;
  * `yc managed-postgresql user update`.

#### {{ mrd-name }} {#v-1-35-0-mrd-name}

* Добавлена группа команд `yc managed-redis maintenance` для просмотра запланированного технического обслуживания и переноса его сроков.
* Добавлены параметры для чтения пароля из файла (`--password-file`) и стандартного ввода (`--password-from-stdin`) в командах:

  * `yc managed-redis user create`;
  * `yc managed-redis user update`.

#### {{ mspqr-name }} {#v-1-35-0-mspqr-name}

* Добавлена группа команд `yc managed-sharded-postgresql maintenance` для просмотра запланированного технического обслуживания и переноса его сроков.
* Добавлены параметры для чтения пароля из файла (`--password-file`) и стандартного ввода (`--password-from-stdin`) в командах:

  * `yc managed-sharded-postgresql user create`;
  * `yc managed-sharded-postgresql user update`.

### Версия 1.34.0 (10.09.26) {#v-1-34-0}

#### {{ billing-name }} {#v-1-34-0-billing-name}

* Добавлены группы команд `yc billing consumption-core` и `yc billing metadata` для получения детализированных отчетов о потреблении и расходах по платежным аккаунтам, облакам, каталогам, сервисам, SKU, ресурсам, меткам и экземплярам сервисов, а также метаданных для построения отчетов:
  * `yc billing consumption-core get-billing-account-usage-report`;
  * `yc billing consumption-core get-cloud-usage-report`;
  * `yc billing consumption-core get-folder-usage-report`;
  * `yc billing consumption-core get-service-usage-report`;
  * `yc billing consumption-core get-sku-usage-report`;
  * `yc billing consumption-core get-resource-usage-report`;
  * `yc billing consumption-core get-label-key-usage-report`;
  * `yc billing consumption-core get-service-instance-usage-report`;
  * `yc billing metadata get-usage`;
  * `yc billing metadata get-service-instance`;
  * `yc billing metadata get-label`;
  * `yc billing metadata get-cloud`;
  * `yc billing metadata get-resources`.

#### {{ dataproc-name }} {#v-1-34-0-dataproc-name}

* Добавлена группа команд `yc dataproc change-freeze` для управления мораториями на изменения и техническое обслуживание:
  * `yc dataproc change-freeze create`;
  * `yc dataproc change-freeze get`;
  * `yc dataproc change-freeze list`;
  * `yc dataproc change-freeze terminate`;
  * `yc dataproc change-freeze get-limits`.

#### {{ iam-name }} {#v-1-34-0-iam-name}

* Команда `yc iam subject-details get` поддерживает несколько идентификаторов в позиционных аргументах и параметр `--filter`, заменяя команду `yc iam subject-details batch-get`.

#### {{ maf-name }} {#v-1-34-0-maf-name}

* Добавлена группа команд `yc managed-airflow change-freeze` для управления мораториями на изменения и техническое обслуживание:
  * `yc managed-airflow change-freeze create`;
  * `yc managed-airflow change-freeze get`;
  * `yc managed-airflow change-freeze list`;
  * `yc managed-airflow change-freeze terminate`;
  * `yc managed-airflow change-freeze get-limits`.
* Добавлены ключи `username`, `password` и `password-path` для параметра `--gitsync`:
  * `yc managed-airflow cluster create`;
  * `yc managed-airflow cluster update`.

#### {{ mch-name }} {#v-1-34-0-mch-name}

* Добавлена группа команд `yc managed-clickhouse change-freeze` для управления мораториями на изменения и техническое обслуживание:
  * `yc managed-clickhouse change-freeze create`;
  * `yc managed-clickhouse change-freeze get`;
  * `yc managed-clickhouse change-freeze list`;
  * `yc managed-clickhouse change-freeze terminate`;
  * `yc managed-clickhouse change-freeze get-limits`.

#### {{ metastore-name }} {#v-1-34-0-metastore-name}

* Добавлена группа команд `yc managed-metastore change-freeze` для управления мораториями на изменения и техническое обслуживание:
  * `yc managed-metastore change-freeze create`;
  * `yc managed-metastore change-freeze get`;
  * `yc managed-metastore change-freeze list`;
  * `yc managed-metastore change-freeze terminate`;
  * `yc managed-metastore change-freeze get-limits`.

#### {{ mgp-name }} {#v-1-34-0-mgp-name}

* Добавлена группа команд `yc managed-greenplum change-freeze` для управления мораториями на изменения и техническое обслуживание:
  * `yc managed-greenplum change-freeze create`;
  * `yc managed-greenplum change-freeze get`;
  * `yc managed-greenplum change-freeze list`;
  * `yc managed-greenplum change-freeze terminate`;
  * `yc managed-greenplum change-freeze get-limits`.

#### {{ mkf-name }} {#v-1-34-0-mkf-name}

* Добавлена группа команд `yc managed-kafka change-freeze` для управления мораториями на изменения и техническое обслуживание:
  * `yc managed-kafka change-freeze create`;
  * `yc managed-kafka change-freeze get`;
  * `yc managed-kafka change-freeze list`;
  * `yc managed-kafka change-freeze terminate`;
  * `yc managed-kafka change-freeze get-limits`.

#### {{ mmg-name }} {#v-1-34-0-mmg-name}

* Добавлена группа команд `yc managed-mongodb change-freeze` для управления мораториями на изменения и техническое обслуживание:
  * `yc managed-mongodb change-freeze create`;
  * `yc managed-mongodb change-freeze get`;
  * `yc managed-mongodb change-freeze list`;
  * `yc managed-mongodb change-freeze terminate`;
  * `yc managed-mongodb change-freeze get-limits`.

#### {{ mmy-name }} {#v-1-34-0-mmy-name}

* Добавлена группа команд `yc managed-mysql change-freeze` для управления мораториями на изменения и техническое обслуживание:
  * `yc managed-mysql change-freeze create`;
  * `yc managed-mysql change-freeze get`;
  * `yc managed-mysql change-freeze list`;
  * `yc managed-mysql change-freeze terminate`;
  * `yc managed-mysql change-freeze get-limits`.
* Исправлено подключение к кластеру от имени сервисного аккаунта через `yc managed-mysql cluster connect`.

#### {{ mos-name }} {#v-1-34-0-mos-name}

* Добавлена группа команд `yc managed-opensearch change-freeze` для управления мораториями на изменения и техническое обслуживание:
  * `yc managed-opensearch change-freeze create`;
  * `yc managed-opensearch change-freeze get`;
  * `yc managed-opensearch change-freeze list`;
  * `yc managed-opensearch change-freeze terminate`;
  * `yc managed-opensearch change-freeze get-limits`.
* Улучшено описание параметра `roles` для групп хостов:
  * `yc managed-opensearch node-group add`;
  * `yc managed-opensearch node-group update`.

#### {{ mpg-name }} {#v-1-34-0-mpg-name}

* Добавлена группа команд `yc managed-postgresql change-freeze` для управления мораториями на изменения и техническое обслуживание:
  * `yc managed-postgresql change-freeze create`;
  * `yc managed-postgresql change-freeze get`;
  * `yc managed-postgresql change-freeze list`;
  * `yc managed-postgresql change-freeze terminate`;
  * `yc managed-postgresql change-freeze get-limits`.
* Исправлено подключение к кластеру от имени сервисного аккаунта через `yc managed-postgresql cluster connect`.
* Добавлена поддержка PostgreSQL 19:
  * `yc managed-postgresql cluster create`;
  * `yc managed-postgresql cluster update`;
  * `yc managed-postgresql cluster restore`.

#### {{ mrd-name }} {#v-1-34-0-mrd-name}

* Добавлена группа команд `yc managed-redis change-freeze` для управления мораториями на изменения и техническое обслуживание:
  * `yc managed-redis change-freeze create`;
  * `yc managed-redis change-freeze get`;
  * `yc managed-redis change-freeze list`;
  * `yc managed-redis change-freeze terminate`;
  * `yc managed-redis change-freeze get-limits`.

#### {{ msp-name }} {#v-1-34-0-msp-name}

* Добавлена группа команд `yc managed-spark change-freeze` для управления мораториями на изменения и техническое обслуживание:
  * `yc managed-spark change-freeze create`;
  * `yc managed-spark change-freeze get`;
  * `yc managed-spark change-freeze list`;
  * `yc managed-spark change-freeze terminate`;
  * `yc managed-spark change-freeze get-limits`.

#### {{ mspqr-name }} {#v-1-34-0-mspqr-name}

* Добавлена группа команд `yc managed-sharded-postgresql change-freeze` для управления мораториями на изменения и техническое обслуживание:
  * `yc managed-sharded-postgresql change-freeze create`;
  * `yc managed-sharded-postgresql change-freeze get`;
  * `yc managed-sharded-postgresql change-freeze list`;
  * `yc managed-sharded-postgresql change-freeze terminate`;
  * `yc managed-sharded-postgresql change-freeze get-limits`.

#### {{ mtr-name }} {#v-1-34-0-mtr-name}

* Добавлена группа команд `yc managed-trino change-freeze` для управления мораториями на изменения и техническое обслуживание:
  * `yc managed-trino change-freeze create`;
  * `yc managed-trino change-freeze get`;
  * `yc managed-trino change-freeze list`;
  * `yc managed-trino change-freeze terminate`;
  * `yc managed-trino change-freeze get-limits`.

#### {{ org-full-name }} {#v-1-34-0-org-name}

* Добавлен параметр `--group-attribute-value` в команды для выбора имени, ID или external ID группы, передаваемых приложению:
  * `yc organization-manager idp application saml application create`;
  * `yc organization-manager idp application saml application update`.
* Добавлен параметр `--group-claim-value` в команды для выбора имени, ID или external ID группы, передаваемых приложению:
  * `yc organization-manager idp application oauth application create`;
  * `yc organization-manager idp application oauth application update`.

#### {{ sws-name }} {#v-1-34-0-sws-name}

* Добавлена поддержка действия CAPTCHA в статических и динамических квотах Advanced Rate Limiter:
  * `yc smartwebsecurity advanced-rate-limiter profile create`;
  * `yc smartwebsecurity advanced-rate-limiter profile update`.

### Версия 1.33.0 (07.09.26) {#v-1-33-0}

#### {{ baremetal-name }} {#v-1-33-0-baremetal-name}

* Добавлена команда получения списка доступных версий {{ stackland-full-name }}:
  * `yc baremetal v2 extend stackland-cluster list-stackland-versions`.

#### {{ cloud-registry-name }} {#v-1-33-0-cloud-registry-name}

* Разрешено отключать редиректы при миграции:
  * `yc cloud-registry migration toggle-registry-redirects`;
  * `yc cloud-registry migration toggle-folder-redirects`;
  * `yc cloud-registry migration toggle-cloud-redirects`.

#### {{ mgp-name }} {#v-1-33-0-mgp-name}

* Добавлен параметр `--disk-encryption-key-id` для настройки шифрования дисков кластера:
  * `yc managed-greenplum cluster create`;
  * `yc managed-greenplum cluster restore`.
* Добавлены параметры `--pool-mode`, `--pool-size`, `--pool-client-idle-timeout`, `--pool-idle-in-transaction-timeout` для установки настроек пользователя:
  * `yc managed-greenplum user create`;
  * `yc managed-greenplum user update`.

### Версия 1.32.0 (03.09.26) {#v-1-32-0}

#### {{ alb-name }} {#v-1-32-0-alb-name}

В следующие команды добавлены параметры `--tls-client-certificate-id`, `--tls-sni` и `--tls-trusted-ca-from-file` для использования клиентского сертификата в группах бэкендов:
* `yc application-load-balancer backend-group add-http-backend`;
* `yc application-load-balancer backend-group add-grpc-backend`;
* `yc application-load-balancer backend-group add-stream-backend`;
* `yc application-load-balancer backend-group update-http-backend`;
* `yc application-load-balancer backend-group update-grpc-backend`;
* `yc application-load-balancer backend-group update-stream-backend`.

#### {{ baremetal-name }} {#v-1-32-0-baremetal-name}

В следующих командах убрано ограничение на минимальное количество приватных подсетей при аренде и изменении параметров сервера:
* `yc baremetal server create`;
* `yc baremetal server update`.

#### {{ mch-name }} {#v-1-32-0-mch-name}

Добавлена возможность выбрать каталоги для подключений и секретов {{ connection-manager-name }}:
* Для следующих команд используется параметр `--connection-manager`:
  * `yc managed-clickhouse cluster create`;
  * `yc managed-clickhouse cluster update`;
  * `yc managed-clickhouse cluster restore`.
* Для команды `yc managed-clickhouse user create` используются параметры `--connection-folder-id` и `--secret-folder-id`.

#### {{ mgp-name }} {#v-1-32-0-mgp-name}

Добавлена команда `yc managed-greenplum hba-rules batch-update` для полной замены правил HBA из файла в формате YAML или JSON либо очистки списка правил.

#### {{ mos-name }} {#v-1-32-0-mos-name}

Добавлена команда `yc managed-opensearch cluster move` для переноса кластера в другой каталог.

#### Сервисы управляемых баз данных {##v-1-32-0-mdb}

В команде `yc managed-zonalshift config update` добавлена поддержка значений параметра `--cluster-id`, разделенных запятыми.

### Версия 1.31.0 (31.08.26) {#v-1-31-0}

#### {{ mgp-name }} {#v-1-31-0-mgp-name}

* Добавлен параметр управления TLS для `gpfdist` в команды создания и обновления кластера:
  * `yc managed-greenplum cluster create`;
  * `yc managed-greenplum cluster update`;
  * `yc managed-greenplum cluster restore`.
* Добавлено отображение размеров WAL и общего хранилища для резервных копий {{ GP }} и {{ CB }}:
  * `yc managed-greenplum backup get`;
  * `yc managed-greenplum backup list`;
  * `yc managed-greenplum cluster list-backups`.

#### {{ sf-name }} {#v-1-31-0-sf-name}

* Добавлены команды для создания и редактирования триггеров для Яндекс Мессенджера:
  * `yc serverless trigger v2 create yandex-messenger`;
  * `yc serverless trigger v2 update yandex-messenger`.

### Версия 1.30.0 (27.08.26) {#v-1-30-0}

#### {{ mgp-name }} {#v-1-30-0-mgp-name}

* Исправлено аварийное завершение CLI при вызове команд управления правилами HBA без указания приоритета правила:
  * `yc managed-greenplum hba-rules create`;
  * `yc managed-greenplum hba-rules delete`;
  * `yc managed-greenplum hba-rules get`;
  * `yc managed-greenplum hba-rules update`.

#### {{ sws-name }} {#v-1-30-0-sws-name}

* Исправлено отображение документации команд `yc smartwebsecurity`: скрыто дублирующее поддерево `v1` и добавлены описания групп.

### Версия 1.29.0 (24.08.26) {#v-1-29-0}

#### {{ sf-name }} {#v-1-29-0-sf-name}

* Добавлена группа команд `yc serverless trigger v2` для управления триггерами версии 2.

#### {{ cloud-registry-name }} {#v-1-29-0-cloud-registry-name}

* Добавлены команды для запуска миграции папки и просмотра статуса миграции:
  * `yc cloud-registry migration start-folder`;
  * `yc cloud-registry migration get-cloud-migration-status-dashboard`.

#### {{ container-registry-name }} {#v-1-29-0-container-registry-name}

* Добавлена команда `yc container registry force-delete`.

#### {{ mch-name }} {#v-1-29-0-mch-name}

* Добавлен параметр `--external-shard` для управления внешними шардами в группах шардов:
  * `yc managed-clickhouse shard-groups create`;
  * `yc managed-clickhouse shard-group update`.

#### {{ mpg-name }} {#v-1-29-0-mpg-name}

* Добавлен параметр `--extended-filter` в команду `yc managed-postgresql performance-diagnostics list-raw-sessions` для фильтрации сессий.

### Версия 1.28.0 (20.08.26) {#v-1-28-0}

#### {{ baremetal-name }} {#v-1-28-0-baremetal-name}

* Добавлена возможность заказать кластер Stackland с доступом в публичную сеть. Также добавлена возможность собрать кластер из существующих серверов.

### Версия 1.27.0 (17.08.26) {#v-1-27-0}

#### {{ mgp-name }} {#v-1-27-0-mgp-name}

* Исправлено обновление пользователей командой `yc managed-greenplum users update`: теперь изменяются только поля, явно заданные параметрами.

#### {{ mrd-name }} {#v-1-27-0-mrd-name}

* Добавлен параметр `--shard-autoscaling` в команды для настройки автоскейлинга шардов Valkey:
  * `yc managed-redis cluster create`;
  * `yc managed-redis cluster update`.

### Версия 1.25.0 (10.08.26) {#v-1-25-0}

#### {{ mch-name }} {#v-1-25-0-mch-name}

* Добавлено свойство `engine` в параметр `--database` команды `yc managed-clickhouse cluster create` — позволяет выбрать движок базы данных `atomic` или `replicated`.
* Добавлен флаг `--default-user-settings` для управления настройками, которые применяются ко всем пользователям кластера ClickHouse по умолчанию:
  * `yc managed-clickhouse cluster create`;
  * `yc managed-clickhouse cluster update`;
  * `yc managed-clickhouse cluster restore`.
* В вывод команды `yc managed-clickhouse user list` добавлен метод аутентификации.
* Команда `yc managed-clickhouse cluster connect` поддерживает подключение к кластеру как через отдельный исполняемый файл `clickhouse-client`, так и через команду `clickhouse client`.
* В команде `yc managed-clickhouse hosts add` поддержано значение `keeper` для свойства `type` параметра `--host` — позволяет добавлять хосты ClickHouse Keeper.

#### {{ mpg-name }} {#v-1-25-0-mpg-name}

* Добавлен параметр `--owner` в команду `yc managed-postgresql database update` для смены владельца базы данных.

#### {{ sws-name }} {#v-1-25-0-sws-name}

* Добавлены группы команд для управления балансировщиками Smart Web Security и их доменами в v2:
  * `yc smartwebsecurity load-balancer load-balancer`;
  * `yc smartwebsecurity load-balancer domain`.

### Версия 1.24.0 (06.08.26) {#v-1-24-0}

#### {{ baremetal-name }} {#v-1-24-0-baremetal-name}

* Добавлена команда `yc baremetal v2 server skip-quarantine` для досрочного завершения карантина.
* Добавлены новые группы команд `boot-image`, `image` и `private-cloud-connection` в `v2`:
  * `yc baremetal v2 image`;
  * `yc baremetal v2 boot-image`;
  * `yc baremetal v2 private-cloud-connection`.

#### {{ msp-name }} {#v-1-24-0-msp-name}

Добавлен параметр `--executor-preemptible` для запуска узлов исполнителей на прерываемых ВМ:
  * `yc managed-spark cluster create`;
  * `yc managed-spark cluster update`.

#### {{ org-full-name }} {#v-1-24-0-org-name}

Исправлен формат вывода `yc organization-manager idp synchronization-settings list-supported-attributes` при `--format text`, теперь возвращаются таблицы.

### Версия 1.23.0 (03.08.26) {#v-1-23-0}

#### {{ alb-name }} {#v-1-23-0-alb-name}

В команды {{ alb-name }} добавлена поддержка параметров верификации клиентских сертификатов:
  * `yc application-load-balancer add-listener`;
  * `yc application-load-balancer add-http-listener`;
  * `yc application-load-balancer add-stream-listener`;
  * `yc application-load-balancer update-listener`;
  * `yc application-load-balancer update-http-listener`;
  * `yc application-load-balancer update-stream-listener`;
  * `yc application-load-balancer add-sni`;
  * `yc application-load-balancer add-http-sni`;
  * `yc application-load-balancer add-stream-sni`;
  * `yc application-load-balancer update-sni`;
  * `yc application-load-balancer update-http-sni`;
  * `yc application-load-balancer update-stream-sni`.

#### {{ mpg-name }} {#v-1-23-0-mpg-name}

При создании и обновлении кластера теперь можно указывать параметры для управления диагностикой производительности:
  * `yc managed-postgresql cluster create`;
  * `yc managed-postgresql cluster update`.

#### {{ org-full-name }} {#v-1-23-0-org-name}

* Добавлена группа команд `yc organization-manager idp synchronization-session` для просмотра сессий синхронизации:
  * `yc organization-manager idp synchronization-session get`;
  * `yc organization-manager idp synchronization-session list`.

* Добавлена группа команд `yc organization-manager idp synchronization-settings` для управления настройками LDAP/AD-синхронизации:
  * `yc organization-manager idp synchronization-settings get`;
  * `yc organization-manager idp synchronization-settings create`;
  * `yc organization-manager idp synchronization-settings update`;
  * `yc organization-manager idp synchronization-settings delete`;
  * `yc organization-manager idp synchronization-settings reset-replication-token`;
  * `yc organization-manager idp synchronization-settings list-supported-attributes`.

#### {{ sws-name }} {#v-1-23-0-sws-name}

* В правила профиля безопасности добавлено действие CAPTCHA:
  * `yc smartwebsecurity security-profile create`;
  * `yc smartwebsecurity security-profile update`;

* В динамические квоты Advanced Rate Limiter добавлена возможность указать продолжительность временной блокировки:
  * `yc smartwebsecurity advanced-rate-limiter-profile create`;
  * `yc smartwebsecurity advanced-rate-limiter-profile update`.

### Версия 1.22.0 (30.07.26) {#v-1-22-0}

#### {{ compute-name }} {#v-1-22-0-compute-name}

* Добавлена поддержка ключей `secure_boot_template_id` и `vtpm_enabled` в параметре `--hardware-features` для следующих команд:
  * `yc compute image create`;
  * `yc compute disk create`;
  * `yc compute snapshot create`.

### Версия 1.21.0 (29.07.26) {#v-1-21-0}

#### {{ baremetal-name }} {#v-1-21-0-baremetal-name}

* Добавлена команда `yc baremetal image resolve` для получения доступных опубликованных образов по каждому family.

#### {{ iam-name }} {#v-1-21-0-iam-name}

* В команду `yc iam access-key issue-ephemeral` добавлены параметры `--aws-profile` и `--aws-credentials-file`, позволяющие записывать эфемерный ключ напрямую в файл учетных данных AWS вместо вывода в STDOUT.

#### {{ mkf-name }} {#v-1-21-0-mkf-name}

* Добавлена поддержка параметра `--log-message-timestamp-type` для управления типом временной метки сообщений на уровне кластера Kafka:
  * `yc managed-kafka cluster create`;
  * `yc managed-kafka cluster update`.

#### {{ mmy-name }} {#v-1-21-0-mmy-name}

* В команду `yc managed-mysql cluster restore` добавлен параметр `--source-cluster-id`, который позволяет выбирать кластер для восстановления.

#### {{ mpg-name }} {#v-1-21-0-mpg-name}

* В команду `yc managed-greenplum cluster restore` добавлены параметры `--restore-pxf` и `--restore-hba` для восстановления настроек PXF и аутентификации пользователя при восстановлении кластера {{ GP }} из резервной копии.

* Добавлена группа команд для получения данных диагностики производительности в {{ mpg-name }}:
  * `yc managed-postgresql performance-diagnostics list-raw-sessions`;
  * `yc managed-postgresql performance-diagnostics list-raw-statements`.

#### {{ sws-name }} {#v-1-21-0-sws-name}

* Добавлена группа команд `yc smartwebsecurity custom-page` для управления пользовательскими страницами:
  * `yc smartwebsecurity custom-page get`;
  * `yc smartwebsecurity custom-page list`;
  * `yc smartwebsecurity custom-page create`;
  * `yc smartwebsecurity custom-page update`;
  * `yc smartwebsecurity custom-page delete`.

### Версия 1.20.0 (23.07.26) {#v-1-20-0}

#### {{ cloud-registry-name }} {#v-1-20-0-cloud-registry-name}

* Добавлена группа команд `yc cloud-registry registry lifecycle-policy` для проверки правил политик жизненного цикла: получение результата по идентификатору, список результатов политики и список артефактов, попадающих под удаление:
  * `yc cloud-registry registry lifecycle-policy get-dry-run-result`;
  * `yc cloud-registry registry lifecycle-policy list-dry-run-results`;
  * `yc cloud-registry registry lifecycle-policy list-dry-run-artifacts`.
* Исправлено отсутствие команды `yc cloud-registry tools debian reindex-packages` в дереве команд.

#### {{ cr-name }} {#v-1-20-0-cr-name}

* Добавлен параметр `--folder-id` в команду `yc cloudrouter routing-instance create`.

#### {{ mmg-name }} {#v-1-20-0-mmg-name}

* Добавлен параметр `--votes` в командах:
  * `yc managed-mongodb hosts add`;
  * `yc managed-mongodb hosts update`.

#### Изменения в системных командах CLI {#v-1-20-0-yc}

* Добавлена подпись macOS-бинарных файлов с entitlement `com.apple.security.smartcard`.

### Версия 1.19.0 (21.07.26) {#v-1-19-0}

#### {{ baremetal-name }} {#v-1-19-0-baremetal-name}

* Добавлено описание для команды `yc baremetal v2 extend`.

#### {{ captcha-name }} {#v-1-19-0-captcha-name}

* Добавлена команда `yc smartcaptcha captcha get-keys` для получения ключей.

#### {{ cloud-desktop-name }} {#v-1-19-0-cloud-desktop-name}

* Добавлены параметры `time-zone`, `cron-start`, `cron-stop` для атрибута `group-config`:
  * `yc desktops group create`;
  * `yc desktops group update`.

#### {{ cloud-registry-name }} {#v-1-19-0-cloud-registry-name}

* Добавлены параметры `--include-patterns`, `--exclude-patterns` для управления паттернами фильтрации в команды:
  * `yc cloud-registry registry create`;
  * `yc cloud-registry registry update`.
* Версия команд v1 для сервиса `cloud-registry` используется по умолчанию.

#### {{ iam-name }} {#v-1-19-0-iam-name}

* Добавлен параметр `expires-at` в команды:
  * `yc iam service-account create`;
  * `yc iam service-account update`.

#### {{ compute-name }} {#v-1-19-0-compute-name}

* Добавлен параметр `--subnets` в команду `yc compute gpu-cluster create` создания пользовательских GPU кластеров.

#### {{ maf-name }} {#v-1-19-0-maf-name}

* Добавлен параметр `--datacatalog-enabled` для включения интеграции с {{ data-catalog-name }}:
  * `yc managed-airflow cluster create`;
  * `yc managed-airflow cluster update`.

#### {{ mmy-name }} {#v-1-19-0-mmy-name}

* Добавлена команда `yc managed-mysql cluster stream-logs`, полный аналог текущей `yc managed-mysql cluster list-logs`.
* Команда `yc managed-mysql cluster list-logs` устарела, используйте новую команду `yc managed-mysql cluster stream-logs`.

#### {{ mos-name }} {#v-1-19-0-mos-name}

* Добавлен параметр `--read-admin-password` в команду `yc managed-opensearch cluster update` для получения сгенерированного пароля.
* Добавлены флаги `--log-authenticated-requests`, `--log-index-events`, `--log-bad-headers` для гранулярного управления дополнительными событиями, которые отображаются в аудитных логах, в команды:
  * `yc managed-opensearch cluster create`;
  * `yc managed-opensearch cluster update`.
* Исправлено задание нового случайного пароля в команде `yc managed-opensearch cluster update --generate-admin-password`.

#### {{ mpg-name }} {#v-1-19-0-mpg-name}

* Добавлена команда `yc managed-postgresql cluster stream-logs`, полный аналог текущей `yc managed-postgresql cluster list-logs`.
* Команда `yc managed-postgresql cluster list-logs` устарела, используйте новую команду `yc managed-postgresql cluster stream-logs`.

#### {{ mtr-name }} {#v-1-19-0-mtr-name}

* Добавлен параметр `--metastore-hive-cluster-id` в команды для подключения {{ metastore-name }} по идентификатору кластера {{ metastore-name }}:
  * `yc managed-trino catalog create hive`;
  * `yc managed-trino catalog create iceberg`;
  * `yc managed-trino catalog create delta-lake`;
  * `yc managed-trino catalog create hudi`;
  * `yc managed-trino catalog update hive`;
  * `yc managed-trino catalog update iceberg`;
  * `yc managed-trino catalog update delta-lake`;
  * `yc managed-trino catalog update hudi`.
* Добавлен параметр `--metastore-rest-uri` в команды для подключения Iceberg-каталога к {{ metastore-name }} REST Catalog:
  * `yc managed-trino catalog create iceberg`;
  * `yc managed-trino catalog update iceberg`.
* Добавлен параметр `--metastore-hive-protocol` в команды для выбора протокола подключения к {{ metastore-name }} (thrift или Iceberg REST) в Iceberg-каталоге:
  * `yc managed-trino catalog create iceberg`;
  * `yc managed-trino catalog update iceberg`.

#### {{ objstorage-name }} {#v-1-19-0-objstorage-name}

* Добавлен флаг `--validate-same-s3-paths` для команды `yc storage s3 mv`, который проверяет, что источник и назначение не указывают на один и тот же объект, и не дает случайно удалить объект при перемещении его в самого себя.

#### Изменения в системных командах CLI {#v-1-19-0-yc}

* Исправлено появление служебных escape-последовательностей в выводе терминала при запуске команд в `screen`.

### Версия 1.18.0 (09.07.26) {#v-1-18-0}

#### {{ interconnect-name }} {#v-1-18-0-cic}

* Добавлена команда `yc cic revoke`.
* Добавлены параметры `--spec`, `--ticket-id` и `--trunk-connection-id` в команды:
  * `yc cic create`;
  * `yc cic get`;
  * `yc cic listoperations`.
* Удалены параметры `--description`, `--ipv4-peering`, `--ipv4-static-routes`, `--labels`, `--name`, `--private-connection-id`, `--trunk-connection-id` и `--vlan-id` в командах:
  * `yc cic create`;
  * `yc cic get`;
  * `yc cic listoperations`.

#### {{ iam-name }} {#v-1-18-0-iam}

* Добавлена новая команда `list-profiles`: `yc iam oauth-client list-profiles`.
* Добавлены новые параметры при создании OAuthClient: `authentication_methods`, `profile-id` и `pkce_required`:
  * `yc iam oauth-client create`;
  * `yc iam oauth-client update`.
* Добавлены команды блокировки и разблокировки сервисных аккаунтов:
  * `yc iam service-account suspend`;
  * `yc iam service-account reactivate`.

#### {{ mpg-name }} {#v-1-18-0-mpg}

* Добавлена группа команд управления `pg_repack` в кластерах {{ mpg-name }}:
  * `yc managed-postgresql repack list-running`;
  * `yc managed-postgresql repack launch`;
  * `yc managed-postgresql repack terminate`.
* Добавлен параметр управления `pg_repack` в кластерах {{ mpg-name }}:
  * `yc managed-postgresql cluster create`;
  * `yc managed-postgresql cluster update`.
* Добавлен тип сервиса `repack` для просмотра логов `pg_repack` в кластерах {{ mpg-name }}: `yc managed-postgresql cluster list-logs`.

#### {{ mmg-name }} {#v-1-18-0-mmg}

* Добавлен новый параметр для создания пользователей с IAM-авторизацией в {{ mmg-name }}: `yc managed-mongodb user create`.
* Добавлен новый параметр для создания и обновления пользователей `deletion-protection` в {{ mmg-name }}: `yc managed-mongodb user create`, `yc managed-mongodb user update`.
* Добавлен новый параметр для создания и обновления баз данных `deletion-protection` в {{ mmg-name }}: `yc managed-mongodb database create, yc managed-mongodb database update`.

#### {{ cloud-registry-name }} {#v-1-18-0-cloud-registry}

* Добавлены параметры фильтрации по имени, виду, типу и статусу реестра в команду: `yc cloud-registry registry list`.

### Версия 1.17.0 (06.07.26) {#v-1-17-0}

#### {{ backup-name }} {#v-1-17-0-backup-name}

* Добавлена команда `yc backup agent install-external` для получения команды установки агента резервного копирования на внешние ресурсы: `yc backup agent install-external`.
* Добавлена поддержка внешних ресурсов в команды `yc backup`:
  * `yc backup resources list`;
  * `yc backup backups list`.

### Версия 1.16.0 (02.07.26) {#v-1-16-0}

#### {{ cloud-registry-name }} {#v-1-16-0-cloud-registry-name}

Добавлена команда `yc cloud-registry artifact list` для получения списка артефактов.

#### {{ mmg-name }} {#v-1-16-0-mmg-name}

Добавлены параметры `--autocompact`, `--autocompact-bloat-percent`, `--autocompact-target-free-space` и `--autocompact-compaction-type` в команды:
* `yc managed-mongodb cluster create`;
* `yc managed-mongodb cluster update`;
* `yc managed-mongodb cluster restore`.

### Версия 1.15.0 (30.06.26) {#v-1-15-0}

#### {{ mch-name }} {#v-1-15-0-mch-name}

* Добавлена команда `yc managed-clickhouse connect` для подключения к кластерам {{ mch-name }} от имени IAM-пользователя.
* В команду `yc managed-clickhouse user create` добавлен параметр для создания пользователей с IAM-аутентификацией.
* Для внешних словарей добавлены типы размещения `ssd_cache` и `complex_key_ssd_cache` в команды:
  * `yc managed-clickhouse cluster add-external-dictionary`;
  * `yc managed-clickhouse cluster update-external-dictionary`.
* Исправлено создание однохостового кластера без сервиса координации в команде `yc managed-clickhouse cluster create`.

#### {{ mmy-name }} {#v-1-15-0-mmy-name}

Добавлена группа команд `yc managed-mysql backup-retention-policy` для управления LTR-политиками:
* `yc managed-mysql backup-retention-policy create`;
* `yc managed-mysql backup-retention-policy list`;
* `yc managed-mysql backup-retention-policy list-by-folder`;
* `yc managed-mysql backup-retention-policy delete`.

#### {{ cloud-registry-name }} {#v-1-15-0-cloud-registry-name}

Добавлена ветка команд `yc cloud-registry v1` на новом синтаксисе CLI.

#### {{ sws-name }} {#v-1-15-0-sws-name}

Добавлены команды для управления списками адресов, профилями ARL, WAF-профилями и наборами правил WAF:
* `yc smartwebsecurity match-list`;
* `yc smartwebsecurity advanced-rate-limiter`;
* `yc smartwebsecurity waf`.

#### {{ objstorage-name }} {#v-1-15-0-objstorage-name}

Исправлено определение типа содержимого в команде `yc storage s3 cp`.

#### Load Testing {#v-1-15-0-load-testing-name}

Удалена группа команд `yc loadtesting`, так как сервис Load Testing прекращает работу.

### Версия 1.14.0 (18.06.26) {#v-1-14-0}

#### {{ mrd-name }} {#v-1-14-0-mrd-name}

Добавлена группа команд `yc managed-redis backup-retention-policy` для управления LTR-политиками:
* `yc managed-redis backup-retention-policy create`;
* `yc managed-redis backup-retention-policy list`;
* `yc managed-redis backup-retention-policy delete`.

#### {{ mmg-name }} {#v-1-14-0-mmg-name}

Добавлена группа команд `yc managed-mongodb backup-retention-policy` для управления LTR-политиками:
* `yc managed-mongodb backup-retention-policy create`;
* `yc managed-mongodb backup-retention-policy list`;
* `yc managed-mongodb backup-retention-policy delete`.

#### {{ cloud-registry-name }} {#v-1-14-0-cloud-registry-name}

Добавлена команда вызова инструментов для работы с debian-реестрами `yc cloud-registry tools debian reindex-packages`.

#### {{ baremetal-name }} {#v-1-14-0-baremetal-name}

Добавлена ветка команд сервиса на новом синтаксисе `yc baremetal v2`.

#### {{ mtr-name }} {#v-1-14-0-mtr-name}

Добавлен параметр `--retry-policy-exchange-manager-s3-bucket` в команды для использования S3-бакета в качестве хранилища Exchange Manager:
* `yc managed-trino cluster create`;
* `yc managed-trino cluster update`.

#### {{ mgp-name }} {#v-1-14-0-mgp-name}

Добавлена поддержка Apache Cloudberry в команду обновления конфигурации СУБД `yc managed-greenplum cluster update-config`.

### Версия 1.13.0 (09.06.26) {#v-1-13-0}

#### Изменения в системных командах CLI {#v-1-13-0-yc}

* Добавлено удаление старого профиля при реинициализации `yc init`.

#### {{ mrd-name }} {#v-1-13-0-mrd-name}

Добавлен параметр `--databases` в команды для добавления/обновления пользователей в Valkey ACL:
* `yc managed-redis user create`;
* `yc managed-redis user update`.

#### {{ mos-name }} {#v-1-13-0-mos-name}

Добавлены новые флаги для гранулярного управления событиями, которые отображаются в аудитных логах:
* `--compliance-enabled`;
* `--log-request-body`;
* `--log-search-queries`;
* `--log-data-modifications`;
* `--log-index-metadata-access`;
* `--log-monitoring-checks`;
* `--log-index-maintenance`;
* `--log-backup-operations`.

### Версия 1.12.0 (04.06.26) {#v-1-12-0}

#### Изменения в системных командах CLI {#v-1-12-0-yc}

* Добавлено удаление кешированных учетных данных при повторной инициализации профиля в `yc init`.
* OAuth-токены больше не принимаются в команде `yc init` без параметров.

#### {{ interconnect-name }} {#v-1-12-0-interconnect-name}

* Версия v1 для сервиса `cic` используется по умолчанию. 
* Изменены параметры команд `yc cic`:
  * В команды `list` добавлены параметры `--filter`, `--page-token` и `--folder-id`:
    * `yc cic partner list`;
    * `yc cic point-of-presence list`;
    * `yc cic private-connection list`;
    * `yc cic private-connection list-operations`;
    * `yc cic public-connection list`;
    * `yc cic public-connection list-operations`;
    * `yc cic trunk-connection list`;
    * `yc cic trunk-connection list-operations`;
    * `yc cic trunk-connection list-private-connections`;
    * `yc cic trunk-connection list-public-connections`.

  * В команды `get` добавлен параметр `--id`:
    * `yc cic partner get`;
    * `yc cic point-of-presence get`.

  * В командах `batch-get` вместо параметров `--id` и `--name` используются `--private-connection-ids` и `--trunk-connection-ids`:
    * `yc cic private-connection batch-get`;
    * `yc cic trunk-connection batch-get`.

  * В командах `move` удален параметр `--destination-folder-name`:
    * `yc cic private-connection move`;
    * `yc cic public-connection move`;
    * `yc cic trunk-connection move`.

  * В команды `update` добавлен параметр `--update-mask`:
    * `yc cic private-connection update`;
    * `yc cic trunk-connection update`.

#### {{ cr-name }} {#v-1-12-0-cr-name}

* Версия v1 для сервиса `cloud-router` используется по умолчанию.

* Изменены параметры команд:  
  * `yc cloud-router routing-instance list` — добавлены `--filter`, `--page-token` и `--folder-id`;
  * `yc cloud-router routing-instance list-operations` — добавлен `--page-token`;
  * `yc cloud-router routing-instance move` — удален `--destination-folder-name`;
  * `yc cloud-router routing-instance update` — добавлен `--update-mask`;
  * `yc cloud-router routing-instance update-prefix-mask` — изменен тип `--new-mask` с `int32` на `int64`.

#### {{ mmy-name }} {#v-1-12-0-managed-mysql}

* Поддержаны ресурсные группы для {{ CB }}. Добавлены новые параметры `--cpu-max-percent`, `--cpu-weight`, `--memory-quota`, `--min-cost` и `--io-limit` для команд:

* Добавлен параметр `--deletion-protection` для защиты от удаления пользователей {{ MY }} для следующих команд:
  * `yc managed-mysql user create`;
  * `yc managed-mysql user update`.

#### {{ mgp-name }} {#v-1-12-0-mgp-name}

Добавлена поддержка ресурс-групп Apache Cloudberry: новые параметры `--cpu-max-percent`, `--cpu-weight`, `--memory-quota`, `--min-cost`, `--io-limit` для команд:
  * `yc managed-greenplum resource-groups create`;
  * `yc managed-greenplum resource-groups update`.

### Версия 1.11.0 (28.05.26) {#v-1-11-0}

#### {{ interconnect-name }} {#v-1-11-0-cic-name}

* Добавлена команда `yc cic v1 private-connection batch-get` для получения списка приватных соединений по списку идентификаторов.

#### {{ vpc-name }} {#v-1-11-0-vpc-name}

* Добавлен параметр `--service-name` в команду `yc vpc private-endpoint create`.

### Версия 1.10.0 (25.05.26) {#v-1-10-0}

#### {{ mos-name }} {#v-1-10-0-mos-name}

* Добавлена поддержка ролей `WARM` и `INGEST` для групп хостов.

### Версия 1.9.0 (21.05.26) {#v-1-9-0}

#### {{ dns-name }} {#v-1-9-0-dns-name}

* Добавлена группа команд `yc dns inbound-endpoint` для управления inbound endpoint:
  * `yc dns inbound-endpoint get`;
  * `yc dns inbound-endpoint list`;
  * `yc dns inbound-endpoint create`;
  * `yc dns inbound-endpoint update`;
  * `yc dns inbound-endpoint delete`;
  * `yc dns inbound-endpoint add-labels`;
  * `yc dns inbound-endpoint remove-labels`;
  * `yc dns inbound-endpoint list-access-bindings`;
  * `yc dns inbound-endpoint set-access-bindings`;
  * `yc dns inbound-endpoint add-access-binding`;
  * `yc dns inbound-endpoint remove-access-binding`;
  * `yc dns inbound-endpoint list-operations`.

### Версия 1.8.1 (20.05.26) {#v-1-8-1}

#### {{ sws-name }} {#v-1-8-1-sws-name}

* Добавлена группа команд `yc sws waf waf-profile` для управления WAF-профилями (create, get, list, update, delete) в syntax-2 CLI:
  * `yc sws waf waf-profile create`;
  * `yc sws waf waf-profile get`;
  * `yc sws waf waf-profile list`;
  * `yc sws waf waf-profile update`;
  * `yc sws waf waf-profile delete`.

#### {{ mrd-name }} {#v-1-8-1-mrd-name}

* Добавлен параметр `failover-type` для команды `start-failover`%
  * `yc redis cluster start-failover`.

#### {{ mpg-name }} {#v-1-8-1-managed-postgresql}

* Добавлены параметры для настройки `folder-id` для создания соединений и их секретов в интеграции Connection Manager для {{ mpg-name }}:
  * `yc managed-postgresql cluster create`;
  * `yc managed-postgresql cluster restore`;
  * `yc managed-postgresql cluster update`;
  * `yc managed-postgresql user create`.

* При детальном выводе одного пользователя удалено устаревшее поле `connection_manager` и добавлено заменяющее его u`ser_connection_manager`:
  * `yc managed-postgresql user get`;
  * `yc managed-postgresql user list`;
  * `yc managed-postgresql user create`.

* Прекращена поддержка устаревших версий {{ PG }} (13, 13-1c):
  * `yc managed-postgresql cluster update`;
  * `yc managed-postgresql cluster create`.

### Версия 1.8.0 (18.05.26) {#v-1-8-0}

#### Изменения в системных командах CLI {#v-1-8-0-yc}

* В `yc` добавлены деревья команд версий `v0` и `v1` на уровне сервиса. В поддереве `v1` используется новый интерфейс CLI. Деревья `v1` доступны для сервисов `yc cic`, `yc cloudrouter`, `yc smartcaptcha` и `yc smartwebsecurity`.
* Флаг `--syntax` удален и больше не поддерживается. Для выбора интерфейса используйте версии `v0` и `v1`, а также настройку в конфигурации `services.<service>.version`.

#### {{ mgp-name }} {#v-1-8-0-mgp-name}

* Добавлен флаг `--port` для указания конкретного порта запуска прокси для {{ mgp-name }}:
  * `yc managed-greenplum connect`.

#### {{ mpg-name }} {#v-1-8-0-mpg-name}

* Добавлен флаг `--port` для указания конкретного порта запуска прокси для {{ mpg-name }}:
  * `yc managed-postgresql connect`.

#### {{ interconnect-name }} {#v-1-8-0-cic-name}

* Добавлены поля `name`, `url`, `pop_ids` в вывод следующих команд:
  * `yc cic partner get`;
  * `yc cic partner list`.

#### {{ sf-name }} {#v-1-8-0-sf-name}

* В команде `yc serverless function version create` параметры `--subnet-id` и `--subnet-name` помечены как **DEPRECATED**. Для указания доступа к сети используйте только `--network-id` или `--network-name`.

#### {{ serverless-containers-name }} {#v-1-8-0-serverless-containers-name}

* Параметр `--subnets` помечен как **DEPRECATED**, для указания доступа к сети используйте только `--network-id` или `--network-name`:
  * `yc serverless container revision deploy`.

### Версия 1.7.0 (12.05.26) {#v-1-7-0}

#### {{ baremetal-name }} {#v-1-7-0-baremetal-name}

Добавлены параметры `--network-interface-id` и `--configuration-network-interface-id` в команды:
* `yc baremetal server create`;
* `yc baremetal server update`.

#### {{ dns-name }} {#v-1-7-0-dns-name}

Исправлено описание команд:
* `yc dns zone create`;
* `yc dns firewall create`.

#### {{ cr-name }} {#v-1-7-0-cloudrouter-name}

Команды сервиса `yc cloudrouter` доступны в новом синтаксисе. Для вызова используйте `yc --syntax=2 cloudrouter ...` либо задайте `default-syntax: 2` или `services.cloudrouter.syntax: 2` в профиле:
  * `yc cloudrouter routing-instance add-private-connection`;
  * `yc cloudrouter routing-instance create`;
  * `yc cloudrouter routing-instance delete`;
  * `yc cloudrouter routing-instance get`;
  * `yc cloudrouter routing-instance get-by-cic-private-connection-id`;
  * `yc cloudrouter routing-instance get-by-vpc-network-id`;
  * `yc cloudrouter routing-instance list`;
  * `yc cloudrouter routing-instance list-operations`;
  * `yc cloudrouter routing-instance move`;
  * `yc cloudrouter routing-instance move-prefix`;
  * `yc cloudrouter routing-instance remove-prefixes`;
  * `yc cloudrouter routing-instance remove-private-connection`;
  * `yc cloudrouter routing-instance update`;
  * `yc cloudrouter routing-instance update-networks`;
  * `yc cloudrouter routing-instance update-prefix-mask`;
  * `yc cloudrouter routing-instance upsert-prefixes`.

#### {{ mgp-name }} {#v-1-7-0-mgp-name}

В команде `yc managed-greenplum cluster create` удалена зависимость от версии {{ GP }}.

#### {{ alb-name }} {#v-1-7-0-alb-name}

Добавлен параметр `--external-address` в команды:
  * `yc application-load-balancer target-group create`;
  * `yc application-load-balancer target-group update`;
  * `yc application-load-balancer target-group add-targets`.

#### {{ mch-name }} {#v-1-7-0-mch-name}

Добавлены параметры `--performance-diagnostics-enabled` и `--performance-diagnostics-processes-refresh-interval` в команды:
  * `yc managed-clickhouse cluster create`;
  * `yc managed-clickhouse cluster update`;
  * `yc managed-clickhouse cluster restore`.

#### {{ interconnect-name }} {#v-1-7-0-cic-name}

* Добавлен параметр `--trunk-connection-id` в команды:
  * `yc cic get`;
  * `yc cic listoperations`.

* Удален параметр `--private-connection-id` в командах:
  * `yc cic get`;
  * `yc cic listoperations`.

* Удалено поле `cloud_bgp_asn` параметра `--ipv4-peering` в командах:
  * `yc cic private-connection create`;
  * `yc cic private-connection update`.

* В вывод команд `yc cic point-of-presence get` и `yc cic point-of-presence list` добавлены поля `name`, `address` и `connection points` с дополнительной информацией о точках присутствия.

* Изменен вывод команд:
  * `yc cic get`;
  * `yc cic list`.

* Команды сервиса `yc cic` доступны в новом синтаксисе. Для вызова используйте `yc --syntax=2 cic ...` либо задайте `default-syntax: 2` или `services.cic.syntax: 2` в профиле:
  * `yc cic partner get`;
  * `yc cic partner list`;
  * `yc cic point-of-presence get`;
  * `yc cic point-of-presence list`;
  * `yc cic private-connection create`;
  * `yc cic private-connection delete`;
  * `yc cic private-connection get`;
  * `yc cic private-connection list`;
  * `yc cic private-connection list-operations`;
  * `yc cic private-connection move`;
  * `yc cic private-connection remove-static-route`;
  * `yc cic private-connection update`;
  * `yc cic private-connection upsert-static-route`;
  * `yc cic public-connection get`;
  * `yc cic public-connection list`;
  * `yc cic public-connection move`;
  * `yc cic trunk-connection delete`;
  * `yc cic trunk-connection get`;
  * `yc cic trunk-connection list`;
  * `yc cic trunk-connection list-operations`;
  * `yc cic trunk-connection list-private-connections`;
  * `yc cic trunk-connection list-public-connections`;
  * `yc cic trunk-connection move`;
  * `yc cic trunk-connection update`.

### Версия 1.6.0 (27.04.26) {#v-1-6-0}

#### {{ cloud-registry-name }} {#v-1-6-0-cloud-registry-name}

Добавлена команда `yc cloud-registry registry lifecycle-policy dry-run` для симуляции выполнения политики жизненного цикла.

#### {{ iam-name }} {#v-1-6-0-iam-name}

В вывод команды `yc iam api-key list` добавлено поле `MASKED KEY`, содержащее последние 6 символов секретной части ключа.

### Версия 1.5.0 (23.04.26) {#v-1-5-0}

#### Изменения в системных командах CLI {#v-1-5-0-yc}

* В командах CLI появилось версионирование. Оно реализовано посервисно в виде дерева дочерних команд c номером версии, например `yc compute v0`.

#### {{ interconnect-name }} {#v-1-5-0-cic-name}

* Удален параметр `--region` в командах:
  * `yc cic private-connection create`;
  * `yc cic private-connection update`;
  * `yc cic trunk-connection update`.

* Удален параметр `--point_of_presence_id` в команде `yc cic trunk-connection update`.

* Удалено значение `cloud-bgp-asn` параметра `--ipv4-peering` в командах:
  * `yc cic private-connection create`;
  * `yc cic private-connection update`.


#### {{ cr-name }} {#v-1-5-0-cr-name}

* Удален параметр `--region` в командах:
  * `yc cloudrouter routing-instance create`;
  * `yc cloudrouter routing-instance update`.

#### {{ mkf-name }} {#v-1-5-0-mkf-name}

* Добавлен параметр `--transactional-id-expiration-ms` в команды:
  * `yc kafka cluster create`;
  * `yc kafka cluster update`.

### Версия 1.4.0 (20.04.26) {#v-1-4-0}

#### {{ cloud-registry-name }} {#v-1-4-0-cloud-registry-name}

* Добавлена команда `yc cloud-registry artifact get-by-path` для получения артефакта по его пути в реестре.

* Добавлены команды для управления политиками сканирований реестров в {{ cloud-registry-name }}:
  * `yc cloud-registry registry scan-policy get`;
  * `yc cloud-registry registry scan-policy get-by-registry`;
  * `yc cloud-registry registry scan-policy create`;
  * `yc cloud-registry registry scan-policy upd`.

### Версия 1.3.0 (16.04.26) {#v-1-3-0}

#### {{ mos-name }} {#v-1-3-0-mos-name}

* Добавлены команды для управления плагинами:
  * `yc managed-opensearch plugins add`;
  * `yc managed-opensearch plugins delete`.

#### {{ alb-name }} {#v-1-3-0-alb-name}

* Добавлен параметр `--preserve-http1-header-casing` для сохранения регистра HTTP/1-заголовков для определенного обработчика в команды:
  * `yc application-load-balancer add-listener`;
  * `yc application-load-balancer add-http-listener`;
  * `yc application-load-balancer update-listener`;
  * `yc application-load-balancer update-http-listener`;
  * `yc application-load-balancer add-sni`;
  * `yc application-load-balancer add-http-sni`;
  * `yc application-load-balancer update-sni`;
  * `yc application-load-balancer update-http-sni`.

#### {{ quota-manager-name }} {#v-1-3-0-quota-manager-name}

* В команде `yc quota-manager quota-request list` изменен способ вывода на постраничную загрузку.

#### {{ org-full-name }} {#v-1-3-0-org-name}

* В командах `yc organization-manager idp user list`, `yc organization-manager idp userpool list` и `yc organization-manager idp userpool domain list` изменен способ вывода на постраничную загрузку.
* Добавлен параметр `--password-blacklist-check-common` для установки ограничений на использование пользователями утекших паролей в команды:
  * `yc organization-manager idp userpool create`;
  * `yc organization-manager idp userpool update`.

#### {{ mmy-name }} {#v-1-3-0-mmy-name}

* В команду `yc managed-mysql cluster create` добавлена поддержка версии MySQL 8.4.

#### {{ dns-name }} {#v-1-3-0-Cloud DNS}

* Добавлены команды для работы с DNS Firewall:
  * `yc dns firewall get`;
  * `yc dns firewall list`;
  * `yc dns firewall create`;
  * `yc dns firewall move`;
  * `yc dns firewall update`;
  * `yc dns firewall delete`;
  * `yc dns firewall add-labels`;
  * `yc dns firewall remove-labels`;
  * `yc dns firewall list-access-bindings`;
  * `yc dns firewall set-access-bindings`;
  * `yc dns firewall add-access-binding`;
  * `yc dns firewall remove-access-binding`;
  * `yc dns firewall list-operations`.

#### {{ interconnect-name }} {#v-1-3-0-cic-name}

* Удалена команда `yc cic trunk-connection create`.

#### {{ mch-name }} {#v-1-3-0-mch-name}

* В команду `yc managed-clickhouse cluster restore` добавлены параметры `--include-patterns` и `--exclude-patterns` для частичного восстановления кластера.

### Версия 1.2.0 (13.04.26) {#v-1-2-0}

#### {{ mkf-name }} {#v-1-2-0-mkf-name}

* Добавлены команды для управления коннектором Iceberg Sink:
  * `yc managed-kafka connector-iceberg-sink create`;
  * `yc managed-kafka connector-iceberg-sink update`.

#### {{ org-full-name }} {#v-1-2-0-org-name}

* Добавлены команды для управления метками групп организации:
  * `yc organization-manager group add-labels`;
  * `yc organization-manager group remove-labels`.
* В команды `yc organization-manager group create` и `yc organization-manager group update` добавлен параметр `--labels` для управления метками групп организации.

#### {{ vpc-name }} {#v-1-2-0-vpc-name}

* В команде `yc vpc security-group` удалена проверка длины CIDR-блоков.

#### {{ mch-name }} {#v-1-2-0-mch}

* В команде `yc managed-clickhouse cluster add-zookeeper` параметр `--convert-tables-to-replicated` включен по умолчанию. 

#### {{ mmy-name }} {#v-1-2-0-mmy}

* Добавлен новый режим работы прокси `--daemon` для `yc managed-mysql connect`.

### Версия 1.1.0 (06.04.26) {#v-1-1-0}

#### {{ sf-name }} {#v-1-1-0-sf-name}

* В команду `yc serverless trigger create` для запуска {{ sw-name }} по событию триггера добавлены параметры `--start-workflow-id`, `--start-workflow-name`, `--start-workflow-service-account-id` и `--start-workflow-service-account-name` :
  * `yc serverless trigger create timer`;
  * `yc serverless trigger create message-queue`;
  * `yc serverless trigger create object-storage`;
  * `yc serverless trigger create conteiner-registry`;
  * `yc serverless trigger create logging`;
  * `yc serverless trigger create billing-budget`;
  * `yc serverless trigger create yds`;
  * `yc serverless trigger create mail`.

#### Сервисы управляемых баз данных {#v-1-1-0-managed-db}

Добавлен параметр конфигурации `idle_session_timeout`.

#### {{ managed-k8s-name }} {#v-1-1-0-managed-k8s-name}

* В команды `yc managed-kubernetes marketplace helm-release install` и `yc managed-kubernetes marketplace helm-release update` добавлены параметры `--value` и `--value-from-file` для передачи значений Helm Release; параметр `--values` помечен устаревшим:
  * `yc managed-kubernetes marketplace helm-release install --value --value-from-file`;
  * `yc managed-kubernetes marketplace helm-release update --value --value-from-file`.

* В команду `yc managed-kubernetes marketplace helm-release install` добавлены параметры `--name` и `--namespace`: `yc managed-kubernetes marketplace helm-release install --name --namespace`.

* В команды `yc managed-kubernetes marketplace helm-release install` и `yc managed-kubernetes marketplace helm-release update` добавлены примеры передачи сложных значений (списков, объектов) через `--value` и `--value-from-file`:
  * `yc managed-kubernetes marketplace helm-release install`;
  * `yc managed-kubernetes marketplace helm-release update`.

### Версия 1.0.0 (02.04.26) {#version1.0.0}

#### Изменения в системных командах CLI {#yc-1.0.0}

* Отключен gRPC Service Discovery для ускорения работы CLI у пользователей с большим количеством поисковых доменов в {{ dns-name }}.

#### Изменения в сервисах {{ yandex-cloud }} {#services-1.0.0}

##### {{ compute-name }} {#compute-1.0.0}

В команды `yc compute instance create` и `yc compute instance update` добавлен параметр `--metadata-options` для получения метаданных IMDSv2 экземпляра, например `--metadata-options aws-v2-http-endpoint=enabled,aws-v2-http-token=enabled`.

##### {{ mch-name }} {#mch-1.0.0}

Опция `--copy-schema` форсированно включена и объявлена `deprecated` в команде `yc managed-clickhouse host add`.

##### {{ mos-name }} {#mos-1.0.0}

Добавлена возможность изменения `disk-type-id` в команде `yc managed-opensearch node-group update`.

##### {{ captcha-name }} {#captcha-1.0.0}

Команды `yc smartcaptcha` переведены на новый синтаксис. Для использования старого синтаксиса используйте параметр `--syntax=1` при выполнении команд:
* `yc smartcaptcha captcha create`;
* `yc smartcaptcha captcha delete`;
* `yc smartcaptcha captcha get`;
* `yc smartcaptcha captcha get-secret-key`;
* `yc smartcaptcha captcha list`;
* `yc smartcaptcha captcha update`.

##### {{ sws-name }} {#sws-1.0.0}

* Команды `yc smartwebsecurity` переведены на новый синтаксис. Для использования старого синтаксиса используйте параметр `--syntax=1` при выполнении команд:
  * `yc smartwebsecurity security-profile create`;
  * `yc smartwebsecurity security-profile delete`;
  * `yc smartwebsecurity security-profile get`;
  * `yc smartwebsecurity security-profile list`;
  * `yc smartwebsecurity security-profile update`.
* Изменен вывод команды `yc smartwebsecurity get`.

##### {{ metadata-hub-name }} {#metadata-hub-1.0.0}

Добавлены параметры `--warehouse-bucket` и `--warehouse-path` для настройки бакета {{ objstorage-name }}, который будет использоваться в качестве хранилища данных Hive Metastore (`warehouse`):
* `yc managed-metastore cluster create --warehouse-bucket --warehouse-path`;
* `yc managed-metastore cluster update --warehouse-bucket --warehouse-path`.

### Версия 0.204.0 (30.03.26) {#version0.204.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services-0.204.0}

##### {{ org-full-name }} {#organizations-0.204.0}

Добавлены команды для просмотра и обновления списка пользователей и групп, к которым не применяется политика MFA:
* `yc organization-manager mfa-enforcement list-excluded-audience`;
* `yc organization-manager mfa-enforcement update-excluded-audience`.

### Версия 0.203.0 (26.03.26) {#version0.203.0}

#### Изменения в CLI {#cli-0.203.0}

* Исправлена ошибка при инициализации CLI, связанная с лимитом количества облаков и каталогов.

#### Изменения в сервисах {{ yandex-cloud }} {#services-0.203.0}

##### {{ baremetal-name }} {#baremetal-0.203.0}

Добавлены параметры для выбора метода аллокации CIDR-блока при создании публичной подсети:
* `yc baremetal public-subnet create --cidr-auto-allocation`;
* `yc baremetal public-subnet create --cidr-manual-allocation`.

### Версия 0.202.0 (23.03.26) {#version0.202.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services-0.202.0}

##### {{ mch-name }} {#mch-0.202.0}

Добавлен параметр `--allow-host-recreation` для пересоздания хостов в следующие команды:
* `yc managed-clickhouse cluster update`;
* `yc managed-clickhouse shard update`.

### Версия 0.201.0 (19.03.26) {#version0.201.0}

#### Изменения в сервисах {{ yandex-cloud }}

##### {{ baremetal-name }}

Добавлена команда `yc baremetal vrf update` для управления статическими маршрутами VRF.

### Версия 0.200.0 (18.03.26) {#version0.200.0}

#### Изменения в сервисах {{ yandex-cloud }}

##### {{ interconnect-name }}

Добавлены команды для получения списков приватных и публичных соединений в указанном транковом подключении:
* `yc cic trunk-connection list-private-connections`;
* `yc cic trunk-connection list-public-connections`.

##### {{ baremetal-name }}

Добавлена команда `yc baremetal public-prefix-pool` для управления набором публичных IP‑префиксов (диапазонов адресов) в {{ baremetal-name }}.

##### {{ mgp-name }}

Исправлена опечатка в команде `yc managed-greenplum pxf update`.

##### {{ sws-name }}

Сервис {{ sws-name }} добавлен в бета-дерево команд и доступен по команде `yc beta smartwebsecurity`.

### Версия 0.199.0 (16.03.26) {#version0.199.0}

#### Изменения в сервисах {{ yandex-cloud }}

##### {{ compute-name }}

Добавлен параметр `--os-nvidia-driver` в команду создания образа:

```bash
yc compute image create --os-nvidia-driver <nvidia-driver>
```

##### {{ mos-name }}

Добавлен параметр конфигурации `http-max-initial-line-length` в команды управления кластером:
* `yc managed-opensearch cluster create`;
* `yc managed-opensearch cluster update`.


##### {{ mch-name }}

В команду `add-zookeeper` добавлена возможность указывать тип хоста:

```bash
yc managed-clickhouse cluster add-zookeeper --host type=<host_type>
```

##### {{ mpg-name }}

Из команды создания кластера `yc managed-postgresql cluster create` удалены устаревшие версии PostgreSQL (9.6, 10, 10-1c, 11, 11-1c, 12, 12-1c), версия по умолчанию изменена на `16`.

##### {{ mmy-name }}

* Добавлена команда `yc managed-mysql database update` для обновления баз данных. 
* Поддержана защита от удаления `deletion protection` для баз данных MySQL.

##### {{ captcha-name }}

Сервис {{ captcha-name }} добавлен в бета-дерево команд и доступен по команде `yc beta smartcaptcha`.


### Версия 0.199.0 (12.03.26) {#version0.199.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services-0.199.0}

##### {{ mch-name }} {#mch-01.199.0}

В команду `managed-clickhouse cluster add-zookeeper` добавлена возможность указывать тип хоста:

* `yc managed-clickhouse cluster add-zookeeper --host type=<host_type>`

##### {{ mpg-name }} {#mpg-01.199.0}

* Удалены устаревшие и неподдерживаемые версии {{ PG }}: 9.6, 10, 10-1c, 11, 11-1c, 12, 12-1c.
* При создании кластера {{ mpg-name }} командой `yc managed-postgresql cluster create` по умолчанию используется версия 16.

### Версия 0.198.0 (09.03.26) {#version0.198.0}

#### Изменения в CLI {#cli} {#cli-0.198.0}

Исправлена проблема, связанная с проверкой обновлений.

#### Изменения в сервисах {{ yandex-cloud }} {#services-0.198.0}

##### {{ compute-name }} {#compute-0.198.0}

В команду `yc compute image create` добавлен флаг `--os-nvidia-driver`, который позволяет указать версию драйвера NVIDIA при создании ВМ:

* `yc compute image create --os-nvidia-driver <nvidia-driver>`

### Версия 0.197.0 (05.03.26) {#version0.197.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services-0.197.0}

##### {{ alb-name }} {#alb-0.197.0}

Добавлена поддержка клиентских сертификатов в следующих командах:
* `yc application-load-balancer add-listener`;
* `yc application-load-balancer add-http-listener`;
* `yc application-load-balancer add-stream-listener`;
* `yc application-load-balancer update-listener`;
* `yc application-load-balancer update-http-listener`;
* `yc application-load-balancer update-stream-listener`;
* `yc application-load-balancer add-sni`;
* `yc application-load-balancer add-http-sni`;
* `yc application-load-balancer add-stream-sni`;
* `yc application-load-balancer update-sni`;
* `yc application-load-balancer update-http-sni`;
* `yc application-load-balancer update-stream-sni`;
* `yc application-load-balancer append-http-route`;
* `yc application-load-balancer prepend-http-route`;
* `yc application-load-balancer insert-http-route`;
* `yc application-load-balancer update-http-route`;
* `yc application-load-balancer append-grpc-route`;
* `yc application-load-balancer prepend-grpc-route`;
* `yc application-load-balancer insert-grpc-route`;
* `yc application-load-balancer update-grpc-route`.

##### {{ baremetal-name }} {#baremetal-0.197.0}

Добавлены команды управления дополнительными приватными подсетями в следующих командах:
* `yc baremetal server create`;
* `yc baremetal server update`.

##### {{ dns-name }} {#dns-0.197.0}

Добавлена поддержка описаний DNS-записей в следующих командах:
* `yc dns zone list-records`;
* `yc dns zone add-records`;
* `yc dns zone delete-records`;
* `yc dns zone replace-records`.

##### {{ org-full-name }} {#org-0.197.0}

Добавлена поддержка флага `--parameters` в команде `yc organization-manager organization bind-access-policy`.

##### {{ mos-name }} {#managed-opensearch-0.197.0}

Добавлен параметр конфигурации `search_max_buckets` в следующих командах:
* `yc managed-opensearch cluster create`;
* `yc managed-opensearch cluster update`.

##### {{ resmgr-name }} {#resmgr-0.197.0}

Добавлена поддержка флага `--parameters` в следующих командах:
* `yc resource-manager folder bind-access-policy`;
* `yc resource-manager cloud bind-access-policy`.

##### {{ vpc-name }} {#vpc-0.197.0}

* В команду `yc vpc address create` добавлена возможность создания внутренних IPv4-адресов с помощью параметра `--internal-ipv4 subnet=<subnet>`.
* В `yc vpc address` добавлена команда `list-by-subnet` для листинга адресов по подсети: `yc vpc address list-by-subnet --subnet-id <subnet-id>`.

### Версия 0.196.0 (02.03.26) {#version0.196.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services-0.196.0}

##### {{ cloud-desktop-name }} {#cloud-desktop-0.196.0}

Добавлена полная поддержка параметров `labels`, `description` и `name` в следующих командах:
* `yc desktops desktop create`;
* `yc desktops desktop update-properties`;
* `yc desktops group create`;
* `yc desktops image copy`;
* `yc desktops image update`.

##### {{ captcha-full-name }} {#smartcaptcha-0.196.0}

Добавлена поддержка параметра `labels`.

### Версия 0.195.0 (26.02.26) {#version0.195.0}

#### Изменения в сервисах {{ yandex-cloud }}


##### {{ mmg-name }}
Добавлены настройки автоскейлинга и окна обслуживания для команд `create` и `restore`:
* `yc managed-mongodb cluster create`;
* `yc managed-mongodb cluster restore --maintenance-window --disk-size-autoscaling`.


##### {{ mpg-name }}
* Добавлены настройки автоскейлинга и окна обслуживания для команд `create` и `restore`:
  * `yc managed-postgresql cluster create`;
  * `yc managed-postgresql cluster restore --maintenance-window --disk-size-autoscaling`.
* Удален флаг для выключения `autofailover`.

##### {{ mrd-name }}
Добавлены настройки автоскейлинга и окна обслуживания для команд `create` и `restore`:
  * `yc managed-redis cluster create`;
  * `yc managed-redis cluster restore --maintenance-window --disk-size-autoscaling`.

##### {{ managed-k8s-name }}
В методы управления NodeGroup добавлены параметры '--reserved-instance-pool-id' и '--variables', которые позволяют указать пулы резервов ВМ и пользовательские переменные соответственно:
  * `yc managed-kubernetes node-group create`;
  * `yc managed-kubernetes node-group update`.

### Версия 0.195.0 (23.02.26) {#version0.195.0}

#### Изменения в сервисах {{ yandex-cloud }}

##### {{ mmg-name }}

Добавлены настройки автоскейлинга и окна обслуживания для команд `create` и `restore`:
* `yc managed-mongodb cluster create`;
* `yc managed-mongodb cluster restore --maintenance-window --disk-size-autoscaling`.

##### {{ mrd-name }}

Добавлены настройки автоскейлинга и окна обслуживания для команд create и restore
* `yc managed-redis cluster create`
* `restore --maintenance-window --disk-size-autoscaling`

### Версия 0.194.0 (19.02.26) {#version0.194.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services-0.194.0}

##### {{ compute-name }} {#compute-0.194.0}

В параметр `--attach-local-disk` команд для создания ВМ на выделенных хостах добавлены опции `kms-key-id` и `kms-key-name` для подключения к ВМ зашифрованных локальных дисков:
* `yc compute instance create --attach-local-disk kms-key-id=<идентификатор_ключа_KMS>`;
* `yc compute instance create-with-container --attach-local-disk kms-key-name=<имя_ключа_KMS>`.

### Версия 0.193.0 (16.02.26) {#version0.193.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services-0.193.0}

##### {{ cloud-registry-name }} {#cloud-registry-0.192.0}

Добавлены команды для управления правами доступа к артефактам в {{ cloud-registry-name }}:
* `yc cloud-registry artifact list-access-bindings`;
* `yc cloud-registry artifact set-access-bindings`;
* `yc cloud-registry artifact add-access-binding`;
* `yc cloud-registry artifact remove-access-binding`.

##### {{ mos-name }} {#mos-0.192.0}

Изменено описание параметров конфигурации {{ mos-name }} в командах:
* `yc managed-opensearch cluster create`;
* `yc managed-opensearch cluster update`.

##### {{ objstorage-name }} {#objstorage-0.192.0}

Добавлены команды для настройки выгрузки метаданных объектов (S3 Inventory):
* `yc storage bucket create-inventory-configuration`;
* `yc storage bucket delete-inventory-configuration`;
* `yc storage bucket get-inventory-configuration`;
* `yc storage bucket list-inventory-configurations`.

##### {{ mpg-full-name }} {#mpg-0.192.0}

Исправлена проблема с дублированием вывода в команде `yc managed-postgresql connect`.

##### {{ mgp-full-name }} {#mgp-0.192.0}

Исправлена проблема с дублированием вывода в команде `yc managed-greenplum connect`.

### Версия 0.192.0 (12.02.26) {#version0.192.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services-0.192.0}

##### {{ si-name }}  {#si-name-0.192.0}

В следующие команды для управления рабочим процессом добавлены параметры `--set-is-public` и `--remove-is-public`, с помощью которых можно включить или выключить публичный доступ к запуску процесса:
* `yc serverless workflow create`;
* `yc serverless workflow update`.

### Версия 0.191.0 (06.02.26) {#version0.191.0}

#### Изменения в CLI {#cli-0.191.0}

* Изменен способ получения эндпоинта для авторизации.
* Удалены команды для работы с {{ mms-full-name }}.

#### Изменения в сервисах {{ yandex-cloud }} {#services-0.191.0}

##### {{ managed-k8s-full-name }} {#managed-k8s-name-0.191.0}

В следующие команды для управления группой узлов добавлен параметр `--enable-workload-identity-federation`, с помощью которого можно включить или выключить [интеграцию с федерацией сервисных аккаунтов](../iam/concepts/workload-identity.md) {{ iam-name }}:
* `yc managed-kubernetes node-group create`;
* `yc managed-kubernetes node-group update`.

### Версия 0.190.0 (05.02.26) {#version0.190.0}

#### Изменения в сервисах {{ yandex-cloud }}

##### {{ connection-manager-name }}
Добавлен флаг `--secret-folder-id` для команд создания подключения `yc metadata-hub connection-manager connection create`.

##### {{ sw-name }}
Исправлен пример cron-выражения для расписания:
  * `yc serverless workflow create`

### Версия 0.189.0 (02.02.26) {#version0.189.0}

#### Изменения в сервисах {{ yandex-cloud }}

##### {{ connection-manager-name }}
Добавлен флаг `--secret-folder-id` для команд создания подключения:
  * `yc metadata-hub connection-manager connection create`

### Версия 0.188.0 (26.01.26) {#version0.188.0}

#### Изменения в сервисах {{ yandex-cloud }}

##### {{ mkf-name }}

Добавлен параметр `message-timestamp-type` для управления топиками {{ KF }} в следующие команды:
* `yc managed-kafka topic create`;
* `yc managed-kafka topic update`.

### Версия 0.187.0 (23.01.26) {#version0.187.0}

#### Изменения в CLI {#cli}

Для инструментов командной строки YC CLI добавлено обращение к сервису инициализации.

#### Изменения в сервисах {{ yandex-cloud }}

##### {{ mpg-name }}

Добавлен параметр выбора типа шифрования пароля пользователя `--user_password_encryption` в следующие команды:
* `yc managed-postgresql user create`;
* `yc managed-postgresql user update`.

##### {{ objstorage-name }}

В команду получения подписанной ссылки `yc storage s3 presign` добавлен параметр `--http-method` для указания метода HTTP (GET/PUT).

##### {{ mtr-name }}

Добавлен параметр `private-access` в команды управления кластером:
* `yc managed-trino cluster create`;
* `yc managed-trino cluster update`;
* `yc managed-trino cluster get`.

### Версия 0.186.0 (19.01.26) {#version0.186.0}

#### Изменения в CLI {#cli-0.186.0}

Исправлено отображение цветов при использовании параметра `--pager` со значением `less` в `yc beta`.

#### Изменения в сервисах {{ yandex-cloud }} {#services-0.186.0}

##### {{ cloud-registry-full-name }} {#cloud-registry-full-name-0.186.0}

Добавлена команда `configure-docker` для Docker credential helper.

##### {{ data-transfer-name }} {#data-transfer-name-0.186.0}

Добавлен параметр `--labels` в следующие команды:
* `datatransfer transfer create`;
* `datatransfer transfer update`;
* `datatransfer endpoint <ENDPOINT_TYPE> create`;
* `datatransfer endpoint <ENDPOINT_TYPE> update`.

##### {{ dataproc-name }} {#dataproc-name-0.186.0}

Добавлены команды для назначения прав доступа в {{ dataproc-name }}:
* `yc dataproc cluster list-access-bindings`;
* `yc dataproc cluster set-access-bindings`;
* `yc dataproc cluster add-access-binding`;
* `yc dataproc cluster remove-access-binding`.
  
##### {{ org-full-name }} {#org-full-name-0.186.0}

Добавлены параметры для настройки сложности пароля в следующие команды:
* `yc organization-manager idp userpool create`;
* `yc organization-manager idp userpool update`.

### Версия 0.185.0 (22.12.25) {#version0.185.0}

#### Изменения в CLI {#cli} {#cli-0.185.0}

Исправлена ошибка при вызове команд `yc beta`.

### Версия 0.184.0 (22.12.25) {#version0.184.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services-0.184.0}

##### {{ container-registry-name }} {#container-registry-name-0.184.0}

В команде `yc container registry configure-docker` исправлен парсинг версии Docker.

### Версия 0.183.0 (18.12.25) {#version0.183.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services-0.183.0}

##### {{ objstorage-name }} {#objstorage-name-0.183.0}

* В команду `yc storage bucket update` добавлены следующие параметры:
  * `--disable-statickey-auth=<true_или_false>` — управление возможностью аутентификации в бакете с помощью статических ключей;
  * `--private-endpoints-force-cloudconsole-access=<true_или_false>` — управление возможностью доступа из консоли управления к бакету, доступ к которому разрешен только из сервисных подключений {{ vpc-short-name }}.
 
##### {{ mtr-name }} {#mtr-name-0.183.0}

* Добавлены команды для создания и обновления каталогов {{ GP }} в {{ mtr-name }}:
  * `yc managed-trino catalog create greenplum`;
  * `yc managed-trino catalog update greenplum`.

### Версия 0.182.0 (15.12.25) {#version0.182.0}

#### Изменения в CLI {#cli-0.182.0}

* В команду `yc init` добавлен параметр `--username`.

#### Изменения в сервисах {{ yandex-cloud }} {#services-0.182.0}

##### {{ iam-name }} {#iam-name-0.182.0}

* Для команды `yc iam whoami` исправлена ошибка, которая возникала при получении идентификатора текущего субъекта.

##### {{ mkf-name }} {#mkf-name-0.182.0}

* Добавлена поддержка {{ KF }} версии 4.0.

##### {{ objstorage-full-name }} {#objstorage-0.182.0}

* Добавлены команды для управления выгрузкой метаданных объектов в табличном виде (S3 Inventory):
  * `yc storage bucket get-inventory-configuration`;
  * `yc storage bucket create-inventory-configuration`;
  * `yc storage bucket delete-inventory-configuration`;
  * `yc storage bucket list-inventory-configurations`.

### Версия 0.181.0 (11.12.25) {#version0.181.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services-0.181.0}

##### {{ api-gw-name }} {#api-gw-name-0.181.0}

Добавлены команды для остановки и возобновления работы API-шлюза:
* `yc serverless api-gateway stop`;
* `yc serverless api-gateway resume`.

##### {{ baremetal-name }} {#baremetal-name-0.181.0}

В команды `yc baremetal server create` и `yc baremetal server update` для параметра `--network-interfaces` добавлена опция `ephemeral-public-subnet` для явного указания эфемерной публичной подсети, также добавлена валидация числа передаваемых подсетей.

##### {{ interconnect-name }} {#interconnect-name-0.181.0}

В команде `yc cic private-connection update` исправлено обновление составных полей.

##### {{ cloud-registry-name }} {#cloud-registry-name-0.181.0}

Добавлены команды для управления политиками жизненного цикла артефактов в реестрах:
* `yc cloud-registry registry lifecycle-policy get`;
* `yc cloud-registry registry lifecycle-policy list`;
* `yc cloud-registry registry lifecycle-policy create`;
* `yc cloud-registry registry lifecycle-policy update`;
* `yc cloud-registry registry lifecycle-policy delete`;
* `yc cloud-registry registry lifecycle-policy change-state`.

##### {{ iam-name }} {#iam-name-0.181.0}

Добавлена команда `yc iam access-key issue-ephemeral` для выпуска эфемерных статических ключей доступа.

##### {{ org-full-name }} {#org-full-name-0.181.0}

В командах `yc organization-manager mfa-enforcement create` и `yc organization-manager mfa-enforcement update` добавлен список поддерживаемых значений для параметра `--acr-id`.

##### {{ maf-name }} {#maf-name-0.181.0}

В команды `yc managed-airflow cluster create` и `yc managed-airflow cluster update` добавлен параметр `--gitsync` для использования git-репозитория в качестве источника для DAG.

##### {{ msp-name }} {#msp-name-0.181.0}

В команды `yc managed-spark cluster create` и `yc managed-spark cluster update` добавлен параметр `--spark-version` для выбора конкретной версии {{ SPRK }} при создании и изменении кластера.

##### {{ mspqr-name }} {#mspqr-name-0.181.0}

В команде `yc managed-sharded-postgresql cluster update-config` исправлена ошибка при обновлении конфигурации роутера.

##### {{ mtr-name }} {#mtr-name-0.181.0}

Для управления конфигурацией ресурсных групп и параметров запросов:
* добавлены команды:
  * `yc managed-trino cluster get-resource-groups`;
  * `yc managed-trino cluster set-resource-groups`;
  * `yc managed-trino cluster remove-resource-groups`;
* в команду `yc managed-trino cluster create` добавлен параметр `--resource-groups-from-file`;
* в команды `yc managed-trino cluster create` и `yc managed-trino cluster update` добавлен параметр `--query-properties`.

##### {{ mmg-name }} {#mmg-name-0.181.0}

В команду `yc managed-mongodb cluster restore` добавлены параметры `--whitelist` и `--blacklist` для частичного восстановления кластера.

### Версия 0.180.0 (04.12.25) {#version0.180.0}

##### {{ mtr-short-name }}

* Добавлены команды для создания и обновления каталога {{ TR }} с коннектором {{ MY }} для {{ mtr-name }}:
  * `yc managed-trino catalog create mysql`;
  * `yc managed-trino catalog update mysql`.

##### {{ org-full-name }}

* Убрали часть парольных политик из команд по управлению пулами пользователей:
  * `yc organization-manager idp userpool create`;
  * `yc organization-manager idp userpool update`.

### Версия 0.179.0 (02.12.25) {#version0.179.0}

#### Изменения в CLI {#cli}

* Добавлено новое поддерево команд `yc beta` с экспериментальными командами, использующими обновленный интерфейс.

#### Изменения в сервисах {{ yandex-cloud }}

##### {{ org-full-name }}

* Добавлены команды для управления политиками авторизации на уровне организации:
  * `yc organization-manager organization list-access-policy-bindings`;
  * `yc organization-manager organization bind-access-policy`;
  * `yc organization-manager organization unbind-access-policy`.

##### {{ resmgr-name }}

* Добавлены команды для управления политиками авторизации на уровне облака:
  * `yc resource-manager cloud list-access-policy-bindings`;
  * `yc resource-manager cloud bind-access-policy`;
  * `yc resource-manager cloud unbind-access-policy`.

##### {{ resmgr-name }}

* Добавлены команды для управления политиками авторизации на уровне каталога:
  * `yc resource-manager folder list-access-policy-bindings`;
  * `yc resource-manager folder bind-access-policy`;
  * `yc resource-manager folder unbind-access-policy`.

##### {{ at-name }}

* Добавлен флаг `--destination-yds-codec` для выбора метода сжатия событий при настройке трейлов {{ yds-name }}:
  * `yc audit-trails trail create`;
  * `yc audit-trails trail update`.

### Версия 0.178.0 (01.12.25) {#version0.178.0}

#### Изменения в сервисах {{ yandex-cloud }}

##### {{ mkf-name }}

* Добавлен параметр `--disk-encryption-key-id` для указания ключа шифрования дисков кластера: `yc managed-kafka cluster create`

##### {{ ig-name }}

* Добавлены команды для управления режимом отключения зоны доступности (zonal shift) в {{ ig-name }}:
  * `yc compute instance-group disable-zones`
  * `yc compute instance-group enable-zones`

### Версия 0.177.0 (27.11.25) {#version0.177.0}

#### Изменения в сервисах {{ yandex-cloud }}

##### {{ cr-name }}

* Добавлены команды для перемещения PublicConnection, PrivateConnection, TrunkConnection и RoutingInstance:
  * `yc cic public-connection move`
  * `yc cic private-connection move`
  * `yc cic trunk-connection move`
  * `yc cloudrouter routing-instance move`

##### {{ iam-name }}

* Добавлено автоматическое сохранение SubjectID при инициализации профиля `yc init`.

##### {{ maf-name }}, {{ mch-name }}, {{ mgp-name }}, {{ mkf-name }}, {{ metastore-name }}, {{ mmy-name }}, {{ mos-name }}, {{ mpg-name }}, {{ mrd-name }}, {{ msp-name }}, {{ mtr-name }}, {{ mmg-name }}

* Добавлены команды для управления access bindings:
  * `yc managed-airflow cluster list-access-bindings`
  * `yc managed-airflow cluster set-access-bindings`
  * `yc managed-airflow cluster add-access-bindings`
  * `yc managed-airflow cluster remove-access-bindings`
  * `yc managed-clickhouse cluster list-access-bindings`
  * `yc managed-clickhouse cluster set-access-bindings`
  * `yc managed-clickhouse cluster add-access-bindings`
  * `yc managed-clickhouse cluster remove-access-bindings`
  * `yc managed-greenplum cluster list-access-bindings`
  * `yc managed-greenplum cluster set-access-bindings`
  * `yc managed-greenplum cluster add-access-bindings`
  * `yc managed-greenplum cluster remove-access-bindings`
  * `yc managed-kafka cluster list-access-bindings`
  * `yc managed-kafka cluster set-access-bindings`
  * `yc managed-kafka cluster add-access-bindings`
  * `yc managed-kafka cluster remove-access-bindings`
  * `yc managed-metastore cluster list-access-bindings`
  * `yc managed-metastore cluster set-access-bindings`
  * `yc managed-metastore cluster add-access-bindings`
  * `yc managed-metastore cluster remove-access-bindings`
  * `yc managed-mongodb cluster list-access-bindings`
  * `yc managed-mongodb cluster set-access-bindings`
  * `yc managed-mongodb cluster add-access-bindings`
  * `yc managed-mongodb cluster remove-access-bindings`
  * `yc managed-mysql cluster list-access-bindings`
  * `yc managed-mysql cluster set-access-bindings`
  * `yc managed-mysql cluster add-access-bindings`
  * `yc managed-mysql cluster remove-access-bindings`
  * `yc managed-opensearch cluster list-access-bindings`
  * `yc managed-opensearch cluster set-access-bindings`
  * `yc managed-opensearch cluster add-access-bindings`
  * `yc managed-opensearch cluster remove-access-bindings`
  * `yc managed-postgresql cluster list-access-bindings`
  * `yc managed-postgresql cluster set-access-bindings`
  * `yc managed-postgresql cluster add-access-bindings`
  * `yc managed-postgresql cluster remove-access-bindings`
  * `yc managed-redis cluster list-access-bindings`
  * `yc managed-redis cluster set-access-bindings`
  * `yc managed-redis cluster add-access-bindings`
  * `yc managed-redis cluster remove-access-bindings`
  * `yc managed-spark cluster list-access-bindings`
  * `yc managed-spark cluster set-access-bindings`
  * `yc managed-spark cluster add-access-bindings`
  * `yc managed-spark cluster remove-access-bindings`
  * `yc managed-trino cluster list-access-bindings`
  * `yc managed-trino cluster set-access-bindings`
  * `yc managed-trino cluster add-access-bindings`
  * `yc managed-trino cluster remove-access-bindings`

### Версия 0.176.0 (20.11.25) {#version0.176.0}

#### Изменения в сервисах {{ yandex-cloud }}

##### {{ sw-name }}

Добавлены команды для управления правами доступа:
* `serverless workflow list-access-bindings`;
* `serverless workflow set-access-bindings`;
* `serverless workflow add-access-binding`;
* `serverless workflow remove-access-binding`;
* `serverless workflow allow-unauthenticated-execution`;
* `serverless workflow deny-unauthenticated-execution`.

##### {{ mmy-name }}

Добавлена команда `yc managed-mysql connect`.

##### {{ ai-studio-name }}

Добавлены команды для {{ mcp-hub-name }}:
* `serverless mcp-gateway get`;
* `serverless mcp-gateway list`;
* `serverless mcp-gateway create`;
* `serverless mcp-gateway update`;
* `serverless mcp-gateway delete`;
* `serverless mcp-gateway list-operations`;
* `serverless mcp-gateway list-access-bindings`;
* `serverless mcp-gateway set-access-bindings`;
* `serverless mcp-gateway add-access-binding`;
* `serverless mcp-gateway remove-access-binding`;
* `serverless mcp-gateway allow-unauthenticated-invoke`;
* `serverless mcp-gateway deny-unauthenticated-invoke`.

### Версия 0.175.0 (10.11.25) {#version0.175.0}

#### Изменения в сервисах {{ yandex-cloud }}

##### {{ org-full-name }}

Добавлены недостающие поля в команды управления SAML-приложениями:

* `organization-manager idp application saml application create`;
* `organization-manager idp application saml application update`.

### Версия 0.174.0 (06.11.25) {#version0.174.0}

#### Изменения в CLI {#cli}

Добавлен параметр `subject-id` в команду `yc init`.

#### Изменения в сервисах {{ yandex-cloud }}

##### {{ alb-name }}

Добавлена поддержка поля `path` для ALB session affinity по cookie:
  * `yc application-load-balancer backend-group update`;
  * `yc application-load-balancer backend-group create`.

##### {{ baremetal-full-name }}

Добавлена группа команд `yc baremetal private-cloud-connection`:
  * `yc baremetal private-cloud-connection get`;
  * `yc baremetal private-cloud-connection list`;
  * `yc baremetal private-cloud-connection create`;
  * `yc baremetal private-cloud-connection delete`.

##### {{ iam-full-name }}

Добавлена команда для просмотра списка шаблонов политик доступа:
  * `yc iam access-policy-template list`.

##### {{ org-full-name }}

* Добавлена группа команд `yc organization-manager idp application saml application` для управления SAML-приложениями:
  * `yc iam organization-manager idp application saml application get`;
  * `yc iam organization-manager idp application saml application list`;
  * `yc iam organization-manager idp application saml application create`;
  * `yc iam organization-manager idp application saml application update`;
  * `yc iam organization-manager idp application saml application delete`;
  * `yc iam organization-manager idp application saml application suspend`;
  * `yc iam organization-manager idp application saml application reactivate`;
  * `yc iam organization-manager idp application saml application list-operations`;
  * `yc iam organization-manager idp application saml application list-assignments`;
  * `yc iam organization-manager idp application saml application add-assignments`;
  * `yc iam organization-manager idp application saml application remove-assignments`;
  * `yc iam organization-manager idp application saml application list-access-bindings`;
  * `yc iam organization-manager idp application saml application set-access-bindings`;
  * `yc iam organization-manager idp application saml application update-access-bindings`.

* Добавлена группа команд `yc organization-manager idp application saml signature-certificate` для управления SAML-сертификатами:
  * `yc iam organization-manager idp application saml signature-certificate get`;
  * `yc iam organization-manager idp application saml signature-certificate list`;
  * `yc iam organization-manager idp application saml signature-certificate create`;
  * `yc iam organization-manager idp application saml signature-certificate update`;
  * `yc iam organization-manager idp application saml signature-certificate delete`.

##### {{ mgp-full-name }}

В команду `yc managed-greenplum cluster update` добавлен параметр `--connection-pooling-idle-in-transaction-timeout`
  * `yc managed-greenplum cluster update`.

##### {{ mpg-name }}

Добавлены методы аутентификации для пользователя `AUTH_METHOD_PASSWORD` и `AUTH_METHOD_IAM` в команды:
  * `yc managed-postgresql user create`;
  * `yc managed-postgresql user update`.

##### {{ objstorage-full-name }}

Исправлена ошибка фильтрации загружаемых объектов в команде `yc storage s3 cp`.

### Версия 0.173.0 (30.10.25) {#version0.173.0}

#### Изменения в сервисах {{ yandex-cloud }}

##### {{ mch-name }}

В следующие команды добавлен параметр `engine` для выбора и отображения типа движка базы данных {{ CH }}:
  * `yc managed-clickhouse database create`
  * `yc managed-clickhouse database get`
  * `yc managed-clickhouse database list`

##### {{ baremetal-name }}

Добавлена команда `yc baremetal image` для работы с образами:
* `yc baremetal image get`
* `yc baremetal image list`

#### Изменения в CLI {#cli}

* Добавлена поддержка сервиса {{ mspqr-full-name }}. Используйте команды `yc managed-sharded-postgresql`.
* В `yc init` добавлен параметр `userpool-id`.

### Версия 0.172.0 (27.10.25) {#version0.172.0}

#### Изменения в сервисах {{ yandex-cloud }}

##### {{ org-full-name }}

* Добавлена группа команд `yc organization-manager mfa-enforcement`.
* Добавлены команды для управления пользователями SAML-федераций:
  * `yc organization-manager federation saml suspend-user-accounts` — для блокировки пользователей.
  * `yc organization-manager federation saml reactivate-user-accounts` — для разблокировки пользователей.

* В команде `yc organization-manager idp user create` исправлена обработка флага `--is-active` при создании пользователя, когда пользователь создавался всегда активным.

### Версия 0.171.0 (20.10.25) {#version0.171.0}

#### Изменения в сервисах {{ yandex-cloud }}

##### {{ dns-name }}

Добавлена команда `yc dns zone move` для перемещения зоны DNS в другой каталог.

##### {{ org-full-name }}

* Для команды `yc organization-manager idp user create` добавлена новая возможность: теперь можно не указывать пароль при создании пользователя. Пароль будет сгенерирован автоматически.
* Добавлена команда сброса пароля пользователя `yc organization-manager idp user reset-password`.

##### {{ iam-name }}

Добавлена команда `yc iam access-analyzer list-subject-access-bindings` для получения access-bindings по субъекту.

##### {{ mtr-name }}

* В команды `yc managed-trino cluster create` и `yc managed-trino cluster update` добавлены флаги для настройки доверенных сертификатов кластера {{ mtr-name }}:
  * `--trusted-certs-from-files` — для передачи списка файлов с доверенными сертификатами.
  * `--remove-trusted-certs` — для удаления всех доверенных сертификатов.

### Версия 0.170.0 (16.10.25) {#version0.170.0}

#### Изменения в сервисах {{ yandex-cloud }}

##### {{ mpg-name }}

Добавлена команда `yc managed-postgresql connect` для подключения пользователя с IAM-аутентификацией.

##### {{ maf-name }}

Добавлено конфигурирование dag-processor для Airflow 3.0 и выше.

##### {{ interconnect-name }}

* Добавлена команда получения информации о ресурсе по его идентификатору.
* Добавлены команды `get-by-vpc-network-id` и `get-by-cic-private-connection-id`.

##### {{ org-full-name }}

* Добавлена команда `yc organization-manager group list-effective` для вывода групп внутри организации, в которых состоит пользователь.
* Добавлена возможность управления парольными политиками при создании и обновлении пула пользователей.
* Добавлена группа команд `yc organization-manager idp application oauth application` для управления OAuth-приложениями:
  * `yc organization-manager idp application oauth application get`;
  * `yc organization-manager idp application oauth application list`;
  * `yc organization-manager idp application oauth application create`;
  * `yc organization-manager idp application oauth application update`;
  * `yc organization-manager idp application oauth application delete`;
  * `yc organization-manager idp application oauth application suspend`;
  * `yc organization-manager idp application oauth application reactivate`;
  * `yc organization-manager idp application oauth application list-operations`;
  * `yc organization-manager idp application oauth application list-assignments`;
  * `yc organization-manager idp application oauth application add-assignments`;
  * `yc organization-manager idp application oauth application remove-assignments`;
  * `yc organization-manager idp application oauth application list-access-bindings`;
  * `yc organization-manager idp application oauth application add-access-bindings`;
  * `yc organization-manager idp application oauth application set-access-bindings`;
  * `yc organization-manager idp application oauth application update-access-bindings`;
  * `yc organization-manager idp application oauth application remove-access-bindings`.

##### {{ mgp-name }}

* Для команды создания кластера `yc managed-greenplum cluster create` версия по умолчанию изменена на 6.28.
* Для команды `yc managed-greenplum connect` с использованием IAM-аутентификации удалена опция `--user`. Пользователь теперь определяется автоматически.

##### {{ objstorage-short-name }}

Добавлена проверка на максимальный размер объекта в команде `yc storage s3 cp`.

##### {{ baremetal-name }}

Добавлена команда `yc baremetal rental-period list`, возвращающая доступные периоды аренды для сервера.

##### {{ cr-name }}

Уточнено описание команд `yc cloudrouter routing-instance create`, `yc cloudrouter routing-instance upsert-prefixes` и `yc cloudrouter routing-instance remove-prefixes`, добавлены примеры.

##### {{ mtr-name }}

Добавлены команды для создания и обновления Hudi каталогов для {{ mtr-name }}:
  * `yc managed-trino catalog create hudi`;
  * `yc managed-trino catalog update hudi`.

##### {{ myt-name }}

Добавлены команды для управления кластерами {{ myt-name }}:
  * `yc managed-ytsaurus cluster get`;
  * `yc managed-ytsaurus cluster start`;
  * `yc managed-ytsaurus cluster stop`;
  * `yc managed-ytsaurus cluster delete`;
  * `yc managed-ytsaurus cluster list`;
  * `yc managed-ytsaurus cluster get-configuration`.

### Версия 0.169.0 (01.10.25) {#version0.169.0}

#### Изменения в сервисах {{ yandex-cloud }}

##### {{ container-registry-name }} {#container-registry-name-0.169.0}

В следующие команды добавлен параметр `--page-token` для постраничного вывода списка ресурсов:
* `yc container registry list`;
* `yc container registry list-access-bindings`;
* `yc container repository list`;
* `yc container repository lifecycle-policy list`;
* `yc container repository lifecycle-policy list-dry-run-results`;
* `yc container image list-scan-results`;
* `yc container image list-vulnerabilities`.

##### {{ cloud-registry-name }} {#cloud-registry-name-0.169.0}

В следующие команды добавлен параметр `--page-token` для постраничного вывода списка ресурсов:
* `yc cloud-registry registry list-access-binding`;
* `yc cloud-registry registry list`;
* `yc cloud-registry registry list-artifact`.

##### {{ org-full-name }} {#org-full-name-0.169.0}

В следующие команды добавлена возможность указывать домен не только в самой команде, например `yc organization-manager idp userpool domain get <идентификатор_пула_пользователей> <домен>`, но и с помощью параметра `--domain`:
* `yc organization-manager idp userpool domain get`;
* `yc organization-manager idp userpool domain list`;
* `yc organization-manager idp userpool domain add`;
* `yc organization-manager idp userpool domain validate`;
* `yc organization-manager idp userpool domain delete`.

##### {{ mrd-name }} {#mrd-name-0.169.0}

В команду `yc managed-redis cluster update` добавлен параметр `--valkey-modules` для управления модулями Valkey™.

##### {{ baremetal-name }} {#baremetal-name-0.169.0}

В выводе команды `yc baremetal configuration list` исправлено отображение информации о процессоре.

### Версия 0.168.0 (29.09.25) {#version0.168.0}

#### Изменения в сервисах {{ yandex-cloud }}

##### {{ container-registry-name }} {#cr-0.168.0}

В команду `yc container image list` добавлен параметр `--page-token` для постраничного вывода списка образов.

##### {{ baremetal-name }} {#baremetal-0.168.0}

В выводе команды `yc baremetal configuration list` исправлено отображение количества ядер и добавлено значение частоты процессора.

### Версия 0.167.0 (25.09.25) {#version0.167.0}

#### Изменения в сервисах {{ yandex-cloud }}

##### {{ connection-manager-name }}

* Добавлены команды connection-manager внутри группы команд `metadata-hub`:
  * `yc metadata-hub connection-manager connection create`;
  * `yc metadata-hub connection-manager connection update`;
  * `yc metadata-hub connection-manager connection delete`;
  * `yc metadata-hub connection-manager connection get`;
  * `yc metadata-hub connection-manager connection resolve-cluster`;
  * `yc metadata-hub connection-manager connection list`;
  * `yc metadata-hub connection-manager connection list-operations`.

* Добавлена поддержка {{ KF }}, групп шардов в {{ CH }} и поля `auth_source` MG (SD) в команде `yc metadata-hub connection-manager connection create kafka`.

##### {{ at-name }}

* Добавлен параметр `--destination-eventrouter-connector-id` для назначения {{ er-name }} в командах создания и изменения трейла:
  * `yc audit-trails trail create`;
  * `yc audit-trails trail update`.

##### {{ mpg-short-name }}

* Добавлена поддержка {{ PG}} 18 для команд:
  * `yc managed-postgresql cluster create`;
  * `yc managed-postgresql cluster update`;
  * `yc managed-postgresql cluster restore`.

* Исправлена ошибка `ERROR: Unsupported PostgreSQL version` при обновлении кластера 17 и 18 версий {{ PG }} в команде `yc managed-postgresql cluster update`.

##### {{ org-full-name }}

* Исправлены команды `yc organization-manager idp`.

### Версия 0.166.0 (18.09.25) {#version0.166.0}

#### Изменения в сервисах {{ yandex-cloud }}

##### {{ cr-name }} {#cloud-routing}

Добавлена команда для управления Routing Instance `yc cloudrouter routing-instance update-networks`.

##### {{ compute-name }} {#compute}

Исправлена ошибка вывода результата команды `yc compute maintenance list`.

##### {{ msp-name }} {#msp}

Добавлены команды для управления кластерами и заданиями {{ msp-name }}:
* `yc managed-spark cluster get`;
* `yc managed-spark cluster list`;
* `yc managed-spark cluster create`;
* `yc managed-spark cluster update`;
* `yc managed-spark cluster delete`;
* `yc managed-spark cluster start`;
* `yc managed-spark cluster stop`;
* `yc managed-spark cluster list-operations`;
* `yc managed-spark job create-spark`;
* `yc managed-spark job create-pyspark`;
* `yc managed-spark job create-spark-connect`;
* `yc managed-spark job get`;
* `yc managed-spark job list`;
* `yc managed-spark job cancel`.

##### {{ mmy-name }} {#mmy}

Добавлены плагины аутентификации `mysql_no_login` и `mdb_iamproxy_auth` в следующие команды:
* `yc managed-mysql user create`;
* `yc managed-mysql user update`.

##### {{ mtr-name }} {#mtr}

Добавлены команды для настройки контроля доступа к кластеру {{ mtr-name }}:
* `yc managed-trino cluster create`;
* `yc managed-trino cluster get-access-control`;
* `yc managed-trino cluster set-access-control`;
* `yc managed-trino cluster remove-access-control`.

### Версия 0.165.0 (15.09.25) {#version0.165.0}

#### Изменения в сервисах {{ yandex-cloud }}

##### {{ iam-name }} {#iam}

Добавлена группа команд `yc iam oauth-client-service` для управления секретами OAuth-клиентов:
* `yc iam oauth-client-secret get`;
* `yc iam oauth-client-secret list`;
* `yc iam oauth-client-secret create`;
* `yc iam oauth-client-secret delete`.

### Версия 0.164.0 (11.09.25) {#version0.164.0}

#### Изменения в сервисах {{ yandex-cloud }}

##### {{ managed-k8s-name }}

Добавлен параметр `--enable-workload-identity-federation`, который позволяет включать [федерацию сервисных аккаунтов](../iam/concepts/workload-identity.md) (Workload Identity Federation):

Параметр добавлен в команды:
* `yc managed-kubernetes cluster create`;
* `yc managed-kubernetes cluster update`.

##### {{ org-full-name }}

Добавлены новые группы команд:

* `yc organization-manager idp userpool` — для управления [пулами пользователей](../organization/concepts/user-pools.md); 
* `yc organization-manager idp user` — для управления [локальными пользователями](../iam/concepts/users/accounts.md#local).

##### {{ iam-short-name }}

Для управления OAuth-клиентами добавлена группа команд `yc iam oauth-client`:
* `yc iam oauth-client get`;
* `yc iam oauth-client list`;
* `yc iam oauth-client create`;
* `yc iam oauth-client update`;
* `yc iam oauth-client delete`.

##### {{ mmy-name }}

Добавлены параметры `maintenance-window` и `performance-diagnostics` в команды создания и восстановления кластера. Для параметра `disk-size-autoscaler.disk-size-limit` изменена единица измерения с байтов на гигабайты.

Обновленные команды:
* `yc managed-mysql cluster create`;
* `yc managed-mysql cluster update`;
* `yc managed-mysql cluster restore`.

### Версия 0.163.0 (08.09.25) {#version0.163.0}

#### Изменения в сервисах {{ yandex-cloud }}

##### {{ compute-name }}

* Исправлена подсказка параметра `--order` команды `yc compute maintenance list`: поле `planned_at` заменено на `start_scheduled_at`.

##### {{ mes-name }}

* Удалена поддержка `managed-elasticsearch`.

### Версия 0.162.0 (04.09.25) {#version0.162.0}

#### Изменения в сервисах {{ yandex-cloud }}

##### {{ baremetal-name }}

Добавлен параметр `--folder-id` в команды для получения конфигурации:
  * `yc baremetal configuration get`;
  * `yc baremetal configuration list`.

##### {{ mmy-name }}

Добавлена роль `MDB_ADMIN` для параметра `--global-permissions` в следующих командах:
  * `yc managed-mysql user create`;
  * `yc managed-mysql user update`.

##### {{ quota-manager-name }}

Добавлена группа команд `yc quota-manager quota-request` для управления запросами квот:
  * `yc quota-manager quota-request get`;
  * `yc quota-manager quota-request list`;
  * `yc quota-manager quota-request create`;
  * `yc quota-manager quota-request cancel`;
  * `yc quota-manager quota-request list-operations`.

##### {{ serverless-containers-name }}

В команду `yc serverless container revision deploy` добавлен параметр для указания сервисного аккаунта для асинхронных вызовов: `--async-service-account-id`.

##### {{ objstorage-name }}

Максимальное время жизни подписанной ссылки увеличено до 30 дней в команде `yc storage s3 presign`.

### Версия 0.161.0 (28.08.25) {#version0.161.0}

#### Изменения в сервисах {{ yandex-cloud }}

##### {{ connection-manager-name }}

Добавлены команды для управления {{ connection-manager-full-name }}
* `yc connection-manager connection create`
* `yc connection-manager connection update`
* `yc connection-manager connection delete`
* `yc connection-manager connection get`
* `yc connection-manager connection resolve-cluster`
* `yc connection-manager connection list`
* `yc connection-manager connection list-operations`

##### {{ sw-name }}

Добавлена поддержка cron-таймеров {{ sw-full-name }}:
* `yc serverless workflow create`
* `yc serverless workflow update`

### Версия 0.160.0 (25.08.25) {#version0.160.0}

#### Изменения в сервисах {{ yandex-cloud }}

##### {{ mtr-name }}

Добавлена опция `--version` в следующие команды:
  * `yc managed-trino cluster create`;
  * `yc managed-trino cluster update`.

##### {{ mrd-name }}

В команду `yc managed-redis cluster restore` добавлена опция `sharded`.

##### {{ objstorage-name }}

* В команду `yc storage bucket create` добавлена опция `tags`.
* Добавлена команда `yc storage s3 presign`.

### Версия 0.159.0 (18.08.25) {#version0.159.0}

#### Изменения в сервисах {{ yandex-cloud }}

##### {{ mmg-name }}
Добавлен вывод `priority` и `hidden` в `yc managed-mongodb hosts list`.

##### {{ compute-name }}
Добавлены команды для управления пулами резервов VM:
* `compute reserved-instance-pool list-instances`;
* `compute reserved-instance-pool list-operations`.

##### {{ compute-name }}
Расширены команды для управления пулами резервов VM:
* `compute reserved-instance-pool create`;
* `compute reserved-instance-pool update`.

##### {{ er-name }}

Исправлена работа флага `--deletion-protection` в команде `yc serverless eventrouter connector update`.

##### {{ org-full-name }}

Исправлено отображение timestamp в листинге доменов SAML-федераций.

### Версия 0.158.0 (11.08.25) {#version0.158.0}

#### Изменения в сервисах {{ yandex-cloud }}

##### {{ mos-name }}
В команду `yc managed-opensearch` добавлена поддержка `ExtensionService`.

##### {{ alb-name }}

* В команду `yc apploadbalancer disable-zones` добавлена возможность управлять временем отключения зоны.
* В команды управления маршрутами добавлен параметр `disable_security_profile`:
  * `yc application-load-balancer virtual-host append-http-route`;
  * `yc application-load-balancer virtual-host prepend-http-route`;
  * `yc application-load-balancer virtual-host insert-http-route`;
  * `yc application-load-balancer virtual-host update-http-route`;
  * `yc application-load-balancer virtual-host append-grpc-route`;
  * `yc application-load-balancer virtual-host prepend-grpc-route`;
  * `yc application-load-balancer virtual-host insert-grpc-route`;
  * `yc application-load-balancer virtual-host update-grpc-route`.

### Версия 0.157.0 (04.08.25) {#version0.157.0}

#### Изменения в сервисах {{ yandex-cloud }}

##### {{ cloud-desktop-name }}
В команду `desktops group update` добавлен флаг `--update-policy` (значение по умолчанию — `manual`).

##### {{ org-full-name }}
Добавлены команды для управления доменами SAML-федераций:
* `yc organization-manager federation saml get-domain`;
* `yc organization-manager federation saml list-domains`;
* `yc organization-manager federation saml add-domain`;
* `yc organization-manager federation saml validate-domain`;
* `yc organization-manager federation saml delete-domain`.

##### {{ compute-name }}
* Добавлена сортировка списка подкоманд в `yc compute`.
* Добавлены команды `yc compute maintenance`:
  * `yc compute maintenance get`;
  * `yc compute maintenance list`;
  * `yc compute maintenance reschedule`.

##### {{ objstorage-name }}
Удалены параметры `--sse-c`, `--sse-c-key`, `--sse-c-copy-source` и `--sse-c-copy-source-keys` команды `yc storage cp`.

##### {{ er-name }}
Для команды `serverless eventrouter connector create message-queue` значения по умолчанию следующих параметров приведены в соответствие с аналогичным методом API:
* `--visibility-timeout`;
* `--polling-timeout`;
* `--batch-size`.

### Версия 0.156.0 (28.07.25) {#version0.156.0}

#### Изменения в сервисах {{ yandex-cloud }}

##### {{ managed-k8s-name }}

* В команды `yc managed-kubernetes cluster create` и `yc managed-kubernetes cluster update` добавлен параметр `--master-scale-policy`, который позволяет управлять вычислительными ресурсами мастеров кластера.
* В вывод команды `yc managed-kubernetes cluster get` добавлено поле `scale_policy` для получения конфигурации вычислительных ресурсов мастеров кластера.
* Добавлены команды `yc managed-kubernetes resource-preset get` и `yc managed-kubernetes resource-preset list` для получения возможных конфигураций вычислительных ресурсов для мастеров кластера.

### Версия 0.155.0 (23.07.25) {#version0.155.0}

#### Изменения в сервисах {{ yandex-cloud }}

##### {{ compute-name }}

В командах `yc compute instance create` и `yc compute instance update` исправлено описание для параметра `--memory`.

##### {{ backup-name }}

В команду `yc backup provider activate` добавлен запрос подтверждения для активации провайдера и флаг `--force` для выполнения команды без подтверждения.

##### {{ mkf-name }}

В команды `yc managed-kafka cluster create` и `yc managed-kafka cluster update` добавлен флаг `--kafka-ui-enabled` для включения Kafka UI в кластере.

##### {{ dataproc-name }}

В команды `yc dataproc cluster create` и `yc dataproc cluster update` добавлены параметры для указания сервисного аккаунта для управления группой ВМ, на которых размещаются хосты кластера:
* `--autoscaling-service-account-id`;
* `--autoscaling-service-account-name`.

##### {{ mch-name }}

В команды `yc managed-clickhouse cluster create` и `yc managed-clickhouse cluster restore` добавлены параметры:
* `--maintenance-window` — для указания окна обслуживания кластера;
* `--disk-encryption-key-id` — для указания ключа шифрования дисков.

##### {{ mos-name }}

* В команды `yc managed-opensearch cluster create` и `yc managed-opensearch cluster update` добавлены параметры для управления созданием снапшотов кластера:
    * `--snapshot-schedule`;
    * `--snapshot-day`;
    * `--snapshot-hour`;
    * `--snapshot-minute`;
    * `--snapshot-max-age-days`.
* В команды `yc managed-opensearch cluster create` и `yc managed-opensearch cluster restore` добавлен параметр для указания ключа шифрования дисков `--disk-encryption-key-id`.

##### {{ mmy-name }}

* В команды `yc managed-mysql cluster create` и `yc managed-mysql cluster update` добавлен параметр `--yandexquery-access` для включения доступа к кластеру из {{ yq-full-name }}.
* В команды `yc managed-mysql cluster create` и `yc managed-mysql cluster restore` добавлен параметр для указания ключа шифрования дисков `--disk-encryption-key-id`.

##### {{ metastore-name }}

В команды `yc managed-metastore cluster create` и `yc managed-metastore cluster update` добавлен параметр `--version` для поддержки версионирования кластера.

##### {{ mpg-name }}

В команды `yc managed-postgresql cluster create` и `yc managed-postgresql cluster restore` добавлен параметр для указания ключа шифрования дисков `--disk-encryption-key-id`.

##### {{ mmg-name }}

В команды `yc managed-mongodb cluster create` и `yc managed-mongodb cluster restore` добавлен параметр для указания ключа шифрования дисков `--disk-encryption-key-id`.

##### {{ mrd-name }}

В команды `yc managed-redis cluster create` и `yc managed-redis cluster restore` добавлен параметр для указания ключа шифрования дисков `--disk-encryption-key-id`.

### Версия 0.154.0 (09.07.25) {#version0.154.0}

#### {{ alb-name }}

Добавлены команды для управления маршрутизацией трафика в зонах доступности балансировщиков:
* `yc alb load-balancer disable-zones`
* `yc alb load-balancer enable-zones`

#### {{ cloud-desktop-name }}

Флаг `--id` теперь не является обязательным для команды `yc desktop update-properties`.

#### {{ mch-name }}

Добавлены параметры для управления автоматическим расширением диска. Команды, в которых можно задавать новые параметры:
* `yc clickhouse cluster create`
* `yc clickhouse cluster update`
* `yc clickhouse restore`
* `yc clickhouse shards add`
* `yc clickhouse shard update`

#### {{ mgl-name }}

Добавлена команда для изменения инстанса `yc managed-gitlab instance update`.

#### {{ mgp-name }}

Добавлена команда для подключения пользователей с IAM-аутентификацией `yc managed-greenplum connect`.

#### {{ mmy-name }}

Добавлен флаг `--disk-size-autoscaling` в команду `yc managed-mysql cluster update`.

#### {{ mos-name }}

Добавлены команды для включения и выключения кластера:
* `yc managed-opensearch cluster start`
* `yc managed-opensearch cluster stop`

#### {{ network-load-balancer-name }}

Переименованы команды для начала и отмены блокировки зон балансировщика:
* `yc load-balancer network-load-balancer disable-zones`
* `yc load-balancer network-load-balancer enable-zones`

### Версия 0.153.0 (30.06.25) {#version0.153.0}

#### Изменения в сервисах {{ yandex-cloud }}

##### {{ cloud-desktop-name }}

В команде `desktops update group` изменен тип флага `--disk-size` для загрузочного (boot) и рабочего (data) дисков на `byteSize`.

### Версия 0.152.0 (25.06.25) {#version0.152.0}

#### Изменения в сервисах {{ yandex-cloud }}

##### {{ alb-name }} {#version-0.152-alb}

В командах `yc application-load-balancer load-balancer start-zonal-shift` и `yc application-load-balancer load-balancer cancel-zonal-shift` для старта и отмены Zonal Shift на балансировщике разрешено указывать список зон.

##### {{ cloud-desktop-name }} {#version-0.152-desktop}

* Добавлена команда `yc desktops group update` для обновления информации о группе рабочих столов.
* В команду `yc desktops group create` добавлены параметры `max-group-size`, `hot-standby`, `user-account-id`.

##### {{ network-load-balancer-name }} {#version-0.152-nlb}

Добавлены команды для старта и отмены блокировки зон балансировщика:
* `yc load-balancer network-load-balancer start-zonal-shift`
* `yc load-balancer network-load-balancer cancel-zonal-shift`

##### {{ metastore-full-name }} {#version-0.152-metastore}

Добавлены команды для управления кластерами {{ metastore-name }}:
* `yc managed-metastore cluster get`
* `yc managed-metastore cluster list`
* `yc managed-metastore cluster create`
* `yc managed-metastore cluster update`
* `yc managed-metastore cluster delete`
* `yc managed-metastore cluster start`
* `yc managed-metastore cluster stop`
* `yc managed-metastore cluster import-data`
* `yc managed-metastore cluster export-data`
* `yc managed-metastore cluster list-operations`

##### Сервисы управляемых баз данных {#version-0.152-managed-db}

**{{ mpg-name }}**

Устаревший аргумент `version` параметра `extension` в команде `postgresql database` больше не существует.

### Версия 0.151.0 (19.06.25) {#version0.151.0}

#### Изменения в сервисах {{ yandex-cloud }}

##### {{ alb-name }}

* Добавлено поле `regex_rewrite`, которое позволяет модифицировать параметры HTTP-запросов с помощью регулярных выражений на виртуальных хостах. Поддержка поля добавлена в следующие команды:
  * `yc application-load-balancer virtual-host append-http-route`
  * `yc application-load-balancer virtual-host prepend-http-route`
  * `yc application-load-balancer virtual-host insert-http-route`
  * `yc application-load-balancer virtual-host update-http-route`

##### {{ cloud-desktop-name }}

* Добавлена команда `yc desktops image update` для обновления информации об образе.
* Добавлена команда `yc desktops desktop update-properties` для обновления информации о рабочем столе.
* Добавлена команда `yc desktops desktop start` для запуска рабочего стола.
* Добавлена команда `yc desktops desktop stop` для остановки рабочего стола.
* Добавлена команда `yc desktops desktop update` для синхронизации рабочего стола с конфигурацией группы.
* Добавлена команда `yc desktops group update` для обновления группы рабочих столов.

##### {{ managed-k8s-name }}

* Добавлены команды для управления правами доступа к кластерам {{ managed-k8s-name }}:
  * `yc managed-kubernetes cluster list-access-bindings`
  * `yc managed-kubernetes cluster set-access-bindings`
  * `yc managed-kubernetes cluster add-access-binding`
  * `yc managed-kubernetes cluster remove-access-binding`

##### Сервисы управляемых баз данных {#managed-db}

**{{ mch-name }}**

* Добавлена команда `yc managed-clickhouse cluster update-external-dictionary`, позволяющая редактировать созданные в кластере словари.
* В команде `yc managed-clickhouse cluster list-logs` у параметра `--service-type` появилось новое возможное значение: `clickhouse-keeper`.

**{{ mkf-name }}**

* В параметре `--permission` у ключа `role` появились новые возможные значения: `topic_producer`, `topic_consumer`, `schema_reader`, `schema_writer`. Применимо к следующим командам:
  * `yc managed-kafka user create`
  * `yc managed-kafka user update`
  * `yc managed-kafka user grant-permission`
  * `yc managed-kafka user revoke-permission`

**{{ mtr-name }}**

* Добавлены команды для работы с каталогами {{ mtr-full-name }}:
  * `yc managed-trino catalog create`
  * `yc managed-trino catalog delete`
  * `yc managed-trino catalog get`  
  * `yc managed-trino catalog list`
  * `yc managed-trino catalog update`

### Версия 0.150.0 (02.06.25) {#version0.150.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### {{ baremetal-name }}
* Добавлены группы команд для работы с сервисом {{ baremetal-name }}:
  * `yc baremetal boot-image`
  * `yc baremetal configuration`
  * `yc baremetal private-subnet`
  * `yc baremetal public-subnet`
  * `yc baremetal hardware-pool`
  * `yc baremetal server`
  * `yc baremetal vrf`
  * `yc baremetal zone`

##### {{ compute-name }}
* В команду `yc compute snapshot-schedule update` добавлены параметры `--snapshot-description` и `--snapshot-labels`, с помощью которых можно задать описание и метки снимкам дисков, создаваемым по расписанию.
* Добавлены команды для редактирования меток снимков дисков, создаваемых по расписанию:
  * `yc compute snapshot-schedule add-snapshot-labels`
  * `yc compute snapshot-schedule remove-snapshot-labels`

##### {{ dataproc-name }}
* В команду `yc dataproc cluster create` добавлен параметр `--oslogin` для включения доступа по OS Login на кластере.

##### {{ mgl-name }}
* Добавлены команды для управления инстансами {{ mgl-name }}:
  * `yc managed-gitlab instance get`
  * `yc managed-gitlab instance list`
  * `yc managed-gitlab instance create`
  * `yc managed-gitlab instance stop`
  * `yc managed-gitlab instance start`
  * `yc managed-gitlab instance delete`

##### {{ objstorage-name }}
* Добавлены команды для работы с ACL бакетов и объектов:
  * `yc storage s3api get-bucket-acl`
  * `yc storage s3api put-bucket-acl`
  * `yc storage s3api get-object-acl`
  * `yc storage s3api put-object-acl`

##### Сервисы управляемых баз данных {#managed-db}

**{{ mmy-name }}**
* В командах `yc mysql users create` и `yc mysql users update` обновлено поведение параметра `--permissions`.

**{{ mtr-name }}**
* Добавлены команды для управления кластерами {{ mtr-name }}:
  * `yc managed-trino cluster get`
  * `yc managed-trino cluster list`
  * `yc managed-trino cluster create`
  * `yc managed-trino cluster update`
  * `yc managed-trino cluster delete`
  * `yc managed-trino cluster start`
  * `yc managed-trino cluster stop`
  * `yc managed-trino cluster list-operations`

### Версия 0.149.0 (20.05.25) {#version0.149.0}

#### Изменения в сервисах {{ yandex-cloud }} {#version0.149.0-services}

##### {{ mkf-name }}

* В командах `yc kafka cluster create` и `yc kafka cluster update` удален параметр `--log-preallocate` для управления соответствующей настройкой брокера Apache Kafka.
* В командах `yc kafka topic create` и `yc kafka topic update` удален параметр `--preallocate` для управления соответствующей настройкой топика Apache Kafka.

##### {{ mch-name }}

Добавлены команды для управления расширениями:
* `yc managed-clickhouse extension list`
* `yc managed-clickhouse extension get`
* `yc managed-clickhouse cluster add-extension`
* `yc managed-clickhouse cluster update-extension`
* `yc managed-clickhouse cluster get-extension`
* `yc managed-clickhouse cluster list-extensions`
* `yc managed-clickhouse cluster remove-extension`

### Версия 0.148.0 (30.04.25) {#version0.148.0}

#### Изменения в сервисах {{ yandex-cloud }} {#version0.148.0-services}

##### {{ compute-name }}

* В команде создания снапшотов по расписанию добавлена возможность задать описание и метки для снапшотов:
  
  ```bash
  yc compute snapshot-schedule create --snapshot-description --snapshot-labels
  ```

##### {{ iam-name }}
* Добавлена команда `yc iam whoami` для получения информации о своем аккаунте.

##### {{ mos-name }}

Исправлено сообщение об ошибке, которое появлялось после успешного окончания операции перезапуска кластера OpenSearch или смены мастера.

##### {{ mpg-name }}
Добавлены команды для управления пользователями в ресурсных группах {{ GP }}:
  * `yc managed-greenplum user create`;
  * `yc managed-greenplum user get`;
  * `yc managed-greenplum user list`;
  * `yc managed-greenplum user update`;
  * `yc managed-greenplum`.

##### {{ er-name }}
* Добавлена команда `yc serverless eventrouter connector create event-service` для создания коннектора типа `event_service` для отправки сообщений в шину через gRPC.
* Добавлена команда `yc serverless eventrouter send-event` для отправки сообщений в шину через gRPC для коннектора типа `event_service`.

##### {{ objstorage-name }}

* Исправлена ошибка, при которой в некоторых случаях при выполнении команды `yc storage s3 cp` бакет считался пустым, и копирование не выполнялось.

* В конфигурацию CLI добавлены параметры для настройки команды `yc storage s3 cp`:
  * `s3.max-queue-size` — максимальное количество задач в очереди. Значение по умолчанию — `1000`.
  * `s3.max-concurrent-requests` — максимальное количество одновременных запросов. Значение по умолчанию — `10`.
  * `s3.multipart-threshold` — пороговый размер объекта, при превышении которого будет использоваться составная (multipart) загрузка.  Значение по умолчанию — `8MB`.
  * `s3.multipart-chunksize` — размер частей, на которые будет делиться объект при составной (multipart) загрузке. Значение по умолчанию — `8MB`.

   Чтобы задать эти параметры, используйте команду `yc config set <параметр> <значение>`.

##### {{ mpg-name }}

В команде `yc managed-greenplum cluster update` исправлена поддержка флага `--log-enabled` для {{ cloud-logging-name }}.

### Версия 0.147.0 (21.04.25) {#version0.147.0}

#### Изменения в сервисах {{ yandex-cloud }} {#version0.147.0-services}

##### Сервисы управляемых баз данных {#managed-db}

* В команды `yc managed-kafka cluster create`, `yc managed-kafka cluster update` добавлен параметр `--rest-api-enabled` для включения REST API на кластере.

* В команде `yc managed-mysql cluster create` поддержан аргумент `--user generate-password` для автоматической генерации пароля с использованием {{ connection-manager-full-name }}.

* В команде `yc managed-postgresql cluster create` поддержан аргумент `--user generate-password` для автоматической генерации пароля с использованием {{ connection-manager-full-name }}.

* В команде `yc managed-clickhouse cluster create` поддержан аргумент `--user generate-password` для автоматической генерации пароля с использованием {{ connection-manager-full-name }}.

* В команды `yc managed-clickhouse cluster create` и `yc managed-clickhouse cluster restore` добавлен параметр `--shard`, позволяющий задать один или несколько шардов. Пример: `yc managed-clickhouse cluster create ... --shard name=shard1,weight=100 --shard name=shard2,weight=200 ...`

* В команде `yc managed-clickhouse shard add` поддержан повторяемый композитный параметр `--shard`:
  * Будет создано столько шардов, сколько раз встретился параметр `--shard`.
  * Для каждого шарда необходимо указать имя, также можно задать вес: `yc managed-clickhouse shard add --shard name=myshard,weight=200`.
  * Параметр `--shard` несовместим с параметрами `--name` и `--weight`, как и с заданием имени шарда через позиционный аргумент.

* Ускорено удаление нескольких шардов через `yc managed-clickhouse shards delete`.

* В команду `yc managed-clickhouse cluster add-external-dictionary` добавлены следующие параметры:
  * `--layout-allow-read-expired-keys `
  * `--layout-max-update-queue-size`
  * `--layout-update-queue-push-timeout-milliseconds`
  * `--layout-query-wait-timeout-milliseconds`
  * `--layout-max-threads-for-updates`
  * `--layout-initial-array-size`
  * `--layout-access-to-key-from-attributes`
  
##### {{ alb-name }} {#alb}

* Добавлены команды для работы c механизмом ручного переключения зоны доступности на балансировщике:
  * `yc application-load-balancer load-balancer start-zonal-shift`
  * `yc application-load-balancer load-balancer cancel-zonal-shift`

* Добавлен параметр `--allow-zonal-shift`, который размечает балансировщик как способный работать в режиме отказа одной зоны доступности:
  * `yc application-load-balancer load-balancer create`
  * `yc application-load-balancer load-balancer update`

##### {{ iam-name }} {#iam}

Добавлены команды для управления доступом к федерациям сервисных аккаунтов:
* `yc iam workload-identity oidc federation list-access-bindings`
* `yc iam workload-identity oidc federation set-access-bindings`
* `yc iam workload-identity oidc federation add-access-binding`
* `yc iam workload-identity oidc federation remove-access-binding`

##### {{ ydb-name }} {#ydb}

В команде `yc ydb database backup` поддержан аргумент storage-class для указания типа хранилища

##### {{ compute-name }} {#compute}

Добавлены команды для привязки инстансов к пулам резервов ВМ.

##### {{ objstorage-name }} {#storage}

* Добавлена команда `yc storage s3 cp` для копирования объектов между файловой системой и объектным хранилищем или между бакетами объектного хранилища.
* Добавлена команда `yc storage s3 mv` для перемещения объектов между файловой системой и объектным хранилищем или между бакетами объектного хранилища.
* Добавлена команда `yc storage s3 rm` для удаления объектов в бакете.


### Версия 0.146.1 (03.04.25) {#version0.146.1}

#### Изменения в сервисах {{ yandex-cloud }} {#version0.146.1-services}

##### {{ compute-name }} {#compute}

* Добавлены команды для управления пулами резервов ВМ:
  * `yc compute reserved-instance-pool get`;
  * `yc compute reserved-instance-pool list`;
  * `yc compute reserved-instance-pool create`;
  * `yc compute reserved-instance-pool update`;
  * `yc compute reserved-instance-pool delete`.

### Версия 0.146.0 (02.04.25) {#version0.146.0}

#### Изменения в сервисах {{ yandex-cloud }} {#version0.146.0-services}

##### {{ at-name }} {#audit-trails}

* В командах `yc audit-trails trail create` и `yc audit-trails trail update` больше не проверяются параметры `--filter-from-*`. В следующем релизе эти параметры будут удалены.

##### {{ interconnect-name }} {#interconnect}

* В команде `yc cic trunk-connection update` удалены параметры `--capacity` и `--pop`.
 
##### {{ iam-name }} {#iam}

* В команде `yc iam api-key create` параметр `--scope` помечен как **DEPRECATED**.

##### {{ objstorage-name }} {#storage}

* Добавлена команда `yc storage s3api list-objects` для получения списка объектов в бакете.

##### Сервисы управляемых баз данных {#managed-db}

* Добавлен флаг `--generate-password` для автоматической генерации пароля с использованием {{ connection-manager-name }} в команды:
  * `yc managed-clickhouse user create`, `yc managed-clickhouse user update`;
  * `yc managed-mysql user create`, `yc managed-mysql user update`;
  * `yc managed-postgresql user create`, `yc managed-postgresql user update`.

**{{ mkf-name }}**

* В командах `yc managed-kafka user create` и `yc managed-kafka user update` в параметре `--permission` для ключа `role` добавилось новое возможное значение `topic_admin`.

**{{ mgp-name }}**

* Для команды `yc managed-greenplum cluster create` исправлена версия по умолчанию с 6.19 на 6.25.

**{{ mos-name }}**

* Добавлена команда `yc managed-opensearch cluster restart-opensearch` для перезапуска сервиса на хосте, указанном в параметре `--host`.
* Добавлена команда `yc managed-opensearch cluster switch-master` для переключения текущего мастера.
  * В параметре `--from-hosts host,[host...]` можно указать список хостов, с которых должен быть переключен мастер. Если мастер уже не находится ни на одном из указанных хостов, никаких изменений не произойдет.
  * Если параметр `--from-hosts` отсутствует, мастер будет переключен с хоста, на котором он находится в данный момент.

**{{ ydb-name }}**

* В команды `yc ydb database create` и `yc ydb database update` добавлены параметры `--security-group-name` и `--security-group-id`.

### Версия 0.145.0 (18.03.25) {#version0.145.0}

#### Изменения в сервисах {{ yandex-cloud }} {#version0.145.0-services}

##### {{ mrd-name }} {#version0.145.0-mrd}

* В команды: `yc managed-redis cluster create`, `yc managed-redis cluster restore`,`yc managed-redis cluster update-config` добавлены параметры:
  * `activedefrag`;
  * `aof-max-size-percent`.

* Параметр `--persistence-mode` теперь может принимать значение `ON_REPLICAS` в командах:
  * `yc managed-redis cluster create`;
  * `yc managed-redis cluster restore`;
  * `yc managed-redis cluster update`.

##### {{ mos-name }} {#version0.145.0-mos}

* Добавлена поддержка типа дисков `local-ssd`.
* Добавлена возможность автоматического назначения подсетей при создании кластера или добавлении группы хостов.

##### {{ quota-manager-name }} {#version0.145.0-quota-manager}

* Добавлена группа команд `yc quota-manager quota-limit` для просмотра лимитов квот:
  * `yc quota-manager quota-limit get` — вывести значение определенной квоты;
  * `yc quota-manager quota-limit list` — вывести список квот для определенного сервиса;
  * `yc quota-manager quota-limit list-service` — вывести список сервисов, для которых есть квоты.

##### {{ interconnect-name }} {#version0.145.0-cic}

* Добавлены команды для управления TrunkConnection:
  * `yc cic trunk-connection create`;
  * `yc cic trunk-connection update`;
  * `yc cic trunk-connection delete`;
  * `yc cic trunk-connection add-labels`;
  * `yc cic trunk-connection remove-labels`;
  * `yc cic trunk-connection list-operations`.

* Добавлены команды для управления PrivateConnection:
  * `yc cic private-connection create`;
  * `yc cic private-connection update`;
  * `yc cic private-connection delete`;
  * `yc cic private-connection add-labels`;
  * `yc cic private-connection remove-labels`;
  * `yc cic private-connection upsert-static-route`;
  * `yc cic private-connection remove-static-route`;
  * `yc cic private-connection list-operations`.

##### {{ cr-name }} {#version0.145.0-cloudrouter}

* Добавлены команды для управления RoutingInstance:
  * `yc cloudrouter routing-instance create`;
  * `yc cloudrouter routing-instance update`;
  * `yc cloudrouter routing-instance delete`;
  * `yc cloudrouter routing-instance add-labels`;
  * `yc cloudrouter routing-instance remove-labels`;
  * `yc cloudrouter routing-instance upsert-prefixes`;
  * `yc cloudrouter routing-instance remove-prefixes`;
  * `yc cloudrouter routing-instance add-private-connection`;
  * `yc cloudrouter routing-instance remove-private-connection`;
  * `yc cloudrouter routing-instance list-operations`.

##### {{ network-load-balancer-name }} {#version0.145.0-nlb}

* Для команды `yc network-load-balancer update` исправлена ошибка в обработчике флага `--allow-zonal-shift`.

### Версия 0.144.0 (27.02.25) {#version0.144.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### {{ mrd-name }}

* Добавлены команды для вывода, чтения, создания, редактирования и удаления пользователей:
  * `yc managed-redis user list`;
  * `yc managed-redis user get`;
  * `yc managed-redis user create`;
  * `yc managed-redis user update`;
  * `yc managed-redis user delete`.

* Параметр `--auth-sentinel`, который позволяет авторизоваться в {{ RD }} Sentinel, добавлен в команды:

  * `yc managed-redis cluster create`;
  * `yc managed-redis cluster restore`;
  * `yc managed-redis cluster update`.

* Параметр `--user`, который позволяет добавить пользователей в {{ RD }}, добавлен в команду `yc managed-redis cluster create`.

* Параметр `--zset-max-listpack-values` добавлен в команды:
  * `yc managed-redis cluster create`;
  * `yc managed-redis cluster restore`;
  * `yc managed-redis cluster update-config`.

##### {{ resmgr-name }} {#resmgr}

* В команду `yc resource-manager cloud create` добавлен опциональный параметр `--organization-id`.

##### {{ backup-name }} {#backup}

* Добавлена команда `backup backup batch-delete` для удаления всех бэкапов в архиве и удаления самого архива. Архив можно указать параметром `--archive-id` или параметрами `--instance-id` и `--policy-id`.

##### {{ yc-mdb-gp }}

* Для команды `yc managed-greenplum cluster update-config` изменен список поддерживаемых версий Greenplum®:

  * удалена поддержка версий 6.17 и 6.19;
  * добавлена поддержка версии 6.25+.

* Для команд `yc managed-greenplum cluster create/update/restore` добавлен параметр `--service-account`. Параметр позволяет указать сервисный аккаунт для доступа к ресурсам {{ yandex-cloud }} в пользовательском облаке. Например, к {{ cloud-logging-name }}.

* Для команд `yc managed-greenplum cluster create/update` добавлены параметры:

  * `--log-enabled` — включить поставку логов в {{ cloud-logging-name }};
  * `--log-folder-id <folder_id>` и `--log-group-id <log_group_id>` — указать каталог и группу для поставки логов в {{ cloud-logging-name }};
  * `--log-command-center-enabled` — включить поставку логов из Command Center;
  * `--log-greenplum-enabled` — включить поставку логов из Greenplum®;
  * `--log-pooler-enabled` — включить поставку логов из пулера Odyssey®.

##### {{ network-load-balancer-name }}

* Для команд `yc network-load-balancer create/update` добавлен параметр `--allow-zonal-shift`, который позволяет балансировщику работать в режиме отказа одной зоны доступности (AZ).

### Версия 0.143.0 (11.02.25) {#version0.143.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### {{ objstorage-name }}

* В команду `yc storage bucket update` добавлен параметр для указания [сервисного подключения](../vpc/concepts/private-endpoint.md) {{ vpc-full-name }}, из которого будет разрешен доступ в бакет:
  * `--private-endpoint`, пример: `--enable-private-endpoints true --private-endpoints cba,abc`.

### Версия 0.142.0 (30.01.25) {#version0.142.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### {{ dataproc-name }} {#dataproc}

* В команду `yc dataproc cluster create` добавлен параметр `--environment` для указания окружения, пример: `--environment prestable`.

##### {{ iam-name }} {#iam}

* Добавлена команда `yc iam refresh-token list` для вывода refresh-токенов.
* Добавлена команда `yc iam refresh-token revoke` для отзыва refresh-токенов.

##### {{ objstorage-name }} {#storage}

* Добавлены команды для чтения, изменения и удаления меток объекта:
  * `yc storage s3api get-object-tagging`;
  * `yc storage s3api put-object-tagging`;
  * `yc storage s3api delete-object-tagging`.
 
##### Сервисы управляемых баз данных {#managed-db}

**{{ mmg-name }}**

* В команды `yc managed-mongodb cluster create`, `yc managed-mongodb cluster restore` и `yc managed-mongodb cluster update` добавлен параметр `--websql-access`, который позволяет настроить доступ в {{ MG }} через {{ websql-name }}.

* В команду `yc managed-mongodb cluster restore` добавлены опции, необходимые для восстановления шардированного кластера {{ MG }}.

**{{ mrd-name }}**

* В команды `yc managed-redis cluster create`, `yc managed-redis cluster restore`, `yc managed-redis cluster update-config` добавлен параметр `--backup-retain-period-days`.

### Версия 0.141.0 (16.12.24) {#version0.141.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### {{ sf-name }} {#serverless-functions}

В команду `yc serverless function version create` добавлен параметр `--metadata-options` для указания опций получения метаданных в функции. Пример использования: 

```bash
yc serverless function version create --metadata-options aws-v1-http-endpoint=disabled,gce-http-endpoint=enabled
```

##### {{ serverless-containers-name }} {#serverless-containers}

В команду `yc serverless container revision deploy` добавлен параметр `--metadata-options` для указания опций получения метаданных в
контейнере. Пример использования: 

```bash
yc serverless container revision deploy --metadata-options aws-v1-http-endpoint=disabled,gce-http-endpoint=enabled
```

##### {{ iam-name }}

В команду `yc iam api-key create` добавлен опциональный параметр `--scopes` для указания области действия API-ключа. Если параметр не задан, ключ создается без ограничений. 

Параметр `--scope` будет удален в следующий версии YC CLI.

* Добавлена команда `yc iam api-key update` для редактирования API-ключа. У команды есть следующие параметры:
  * `--description` для изменения описания API-ключа.
  * `--scopes` для изменения областей действия API-ключа.
  * `--expires_at` для изменения срока действия ключа. Если параметр не задан, API-ключ не имеет срока действия.

##### Сервисы управляемых баз данных {#managed-db}

**{{ mgp-name }}**

В команду `yc managed-greenplum cluster create` добавлен параметр `--cloud-storage`, который позволяет указать параметры работы с облачным хранилищем. Пример включения облачного хранилища: 

```bash 
yc managed-greenplum cluster create --cloud-storage enabled=true
```

### Версия 0.140.0 (29.11.24) {#version0.140.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### {{ alb-name }} {#alb}

* В команды `yc alb backend-group add-http-backend` и `yc alb backend-group update-http-backend` для параметра `--http-healthcheck` добавлено свойство `--expected-statuses`. Оно позволяет указать собственные коды HTTP-статусов, которые будут считаться корректными при проверках состояния бэкенда (HealthCheck).

##### {{ cloud-desktop-name }} {#cloud-desktop}

* В команду `yc desktops desktop create` добавлен параметр `subnet-id`.

##### {{ cloud-registry-name }} {#cloud-registry}

* Добавлены команды `yc cloud-registry artifact get` и `yc cloud-registry artifact delete`, позволяющие управлять артефактами.
* Добавлены команды для управления реестрами: `yc cloud-registry registry [ get | list | create | update | delete | add-labels | remove-labels | list-access-bindings | set-access-bindings | add-access-bindings | remove-access-bindings | list-ip-permissions | set-ip-permissions | add-ip-permissions | remove-ip-permissions ]`.

##### {{ data-transfer-name }} {#data-transfer}

* В команду `yc datatransfer endpoint create <endpoint_type>` для эндпоинтов `postgres-target`, `clickhouse-target`, `mysql-target` и `mongo-target` добавлен параметр `--cleanup-policy`, который позволяет задавать политики очистки приемника при активации и переактивации трансфера (`drop`, `truncate` или `disabled`).

##### {{ iot-name }} {#iot}

* В текстовый формат команд `iot registry list` и `iot device list` добавлена колонка STATUS.

##### Сервисы управляемых баз данных {#managed-db}

**{{ mrd-full-name }}**

* В команды `yc managed-redis cluster create`, `yc managed-redis cluster restore` и `yc managed-redis cluster update-config` добавлены параметры:
  * `use-luajit`;
  * `io-threads-allowed`.

### Версия 0.139.0 (18.11.24) {#version0.139.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### {{ cloud-desktop-name }} {#cloud-desktop}

* В команду `yc desktops desktop` добавлен параметр `user-account-id`. Удален параметр `subject`.
* Добавлена команда `yc desktops image` для управления образами рабочих столов.

##### {{ container-registry-name }} {#container-registry}

* Исправлена регрессия в Docker credential helper, приводившая к невозможности выбора профиля не по умолчанию.

##### {{ compute-name }} {#compute}

* В команды `yc compute disk create` и `yc compute instance create` добавлены параметры `kms-key-id` и `kms-key-name` для поддержки шифрования дисков.

##### {{ serverless-containers-name }} {#serverless-containers}

* В команду `yc serverless container revision deploy` добавлен параметр `--runtime`, позволяющий задать режим работы контейнера (`http` или `task`).

### Версия 0.138.0 (06.11.24) {#version0.138.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### {{ compute-name }} {#compute}

* Команда `yc compute connect-to-serial-port` теперь явно проверяет наличие флагов `serial-port-enable` и `enable-oslogin` в метаданных инстанса.

##### {{ interconnect-name }} {#interconnect}

* Команды `yc cic point-of-presence get` и `yc cic partner get` теперь работают только с ID без параметров.
* Для `trunk-connection`, `private-connection` и `public-connection` в {{ interconnect-name }} и для `routing-instance` в Cloud Router исправлен формат результата команды `list` — удалена часть полей и преобразованы форматы отображения.

### Версия 0.137.0 (01.11.24) {#version0.137.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### {{ interconnect-name }} {#interconnect}

* Исправлена работа команд `get` без параметров в {{ interconnect-name }} и Cloud Router.
* Исправлен формат результатов команд `list` в {{ interconnect-name }} и Cloud Router — теперь возвращается таблица.

##### {{ objstorage-name }} {#object-storage}

* Добавлены команды `yc storage s3api get-object-retention` и `yc storage s3api put-object-retention` для чтения и изменения временной блокировки объекта.
* Добавлены команды `yc storage s3api get-object-legal-hold` и `yc storage s3api put-object-legal-hold` для чтения и изменения бессрочной блокировки объекта.

##### Сервисы управляемых баз данных {#managed-db}

**{{ mpg-name }}**

* В команды `yc managed-postgresql cluster create`, `yc managed-postgresql cluster update` и `yc managed-postgresql cluster restore` добавлено значение `17` для параметра `--postgresql-version string`. Оно позволяет создать кластер {{ PG }} версии 17.

### Версия 0.136.0 (21.10.24) {#version0.136.0}

#### Изменения в CLI {#cli}

* В команде `yc init` теперь не предлагается зона `ru-central1-c`, поскольку она больше не используется.

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### {{ alb-name }} {#alb}

* В команды `yc application-load-balancer load-balancer add-stream-listener`, `yc application-load-balancer load-balancer update-stream-listener`, `yc application-load-balancer load-balancer add-stream-sni`, `yc application-load-balancer load-balancer update-stream-sni` добавлен параметр `--idle-timeout`, позволяющий указать таймаут неактивности соединения. 

##### {{ er-name }} {#eventrouter}

* Дополнена валидация параметров для команды `yc serverless eventrouter`.
* Исправлена ошибка при работе команды `yc serverless eventrouter put-event`.

##### {{ objstorage-name }} {#object-storage}

* Добавлена возможность проставить `--storage-endpoint` с помощью `yc config set`. Если пользователь не указал явно `--storage-endpoint`, то эндпоинт будет получен из `ApiEndpointService`.

##### Сервисы управляемых баз данных {#managed-db}

**{{ mrd-full-name }}**

* В команды: `yc managed-redis cluster create`, `yc managed-redis cluster restore`, `yc managed-redis cluster update-config` добавлены параметры:
  * `--lua-time-limit`,
  * `--repl-backlog-size-percent`,
  * `--cluster-require-full-coverage`,
  * `--cluster-allow-reads-when-down`,
  * `--cluster-allow-pubsubshard-when-down`,
  * `--lfu-decay-time`,
  * `--lfu-log-factor`,
  * `--turn-before-switchover`,
  * `--allow-data-loss`.

**{{ yc-mdb-mg }}, {{ yc-mdb-ch }}, {{ yc-mdb-gp }}, {{ yc-mdb-pg }}, {{ yc-mdb-rd }}, {{ yc-mdb-my }}, {{ yc-mdb-kf }}, {{ yc-mdb-es }}, {{ yc-mdb-os }}**

* Уточнено описание параметров `--disk-size`, по умолчанию размер диска передается в ГБ.

### Версия 0.135.0 (07.10.24) {#version0.135.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### {{ managed-k8s-name }} {#k8s}

* Добавлены команды для работы с продуктами {{ marketplace-name }} в кластере {{ managed-k8s-name }}: 
   * `yc managed-kubernetes marketplace helm-release install` — установка Helm-чарта продукта {{ marketplace-name }} в указанный кластер {{ managed-k8s-name }}.
   * `yc managed-kubernetes marketplace helm-release update` — обновление версии Helm-чарта продукта {{ marketplace-name }}.
   * `yc managed-kubernetes marketplace helm-release uninstall` — удаление версии Helm-чарта продукта {{ marketplace-name }}.
   * `yc managed-kubernetes marketplace helm-release get` — получение информации о Helm-чарте продукта {{ marketplace-name }}.
   * `yc managed-kubernetes marketplace helm-release list` — получение списка Helm-чартов {{ marketplace-name }}, установленных в кластере {{ managed-k8s-name }}.

##### Load Testing

* В команду `yc loadtesting agent create` добавлены параметры `log-group-id` и `log-group-name` для указания целевой лог-группы для отправки логов агента нагрузочного тестирования.

### Версия 0.134.0 (02.10.24) {#version0.134.0}

#### Изменения в CLI {#cli}

* Добавлен глобальный параметр `--jq`. Используется для фильтрации и преобразования вывода при помощи jq-шаблонов. Примеры:
  * `yc iam role list --jq '.[].id'`
  * `ID="instance_id" yc compute instance list --jq '.[] | select(.id == env.ID)'`

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### {{ objstorage-name }} {#storage}

* Добавлена базовая поддержка операций с объектами через S3 API:
  * `yc storage s3api get-object` — получение объекта из бакета.
  * `yc storage s3api put-object` — загрузка объекта в бакет.
  * `yc storage s3api delete-object` — удаление объекта.
  * `yc storage s3api copy-object` — копирование существующего в бакете объекта.
  * `yc storage s3api head-object` — получение метаданных объекта.
  * `yc storage s3api delete-objects` — удаление группы объектов.

  Чтобы работать с объектами, укажите в конфигурационном файле CLI `~/.config/yandex-cloud/config.yaml` эндпоинт {{ objstorage-name }}:

  ```yaml
  ...
  profiles:
    default:
      ...
      storage-endpoint: https://{{ s3-storage-host }}/
  ```

##### {{ interconnect-name }} {#interconnect}

* Добавлены команды `yc cic point-of-presence get` и `yc cic point-of-presence list` для чтения точек присутствия.
* Добавлены команды `yc cic partner get` и `yc cic partner list` для чтения партнеров {{ interconnect-name }}.
* Добавлены команды `yc cic trunk-connection get` и `yc cic trunk-connection list` для чтения транковых подключений.
* Добавлены команды `yc cic private-connection get` и `yc cic private-connection list` для чтения приватных соединений.
* Добавлены команды `yc cic public-connection get` и `yc cic public-connection list` для чтения публичных соединений.

##### {{ cloud-desktop-name }} {#cloud-desktop}

* В команду `yc desktops group create` добавлен параметр `--image-id`, который позволяет передать идентификатор образа для группы рабочих столов.

##### {{ backup-name }} {#backup}

* Добавлены следующие команды:
  * `yc backup agent install` — для установки [агента {{ backup-name }}](../backup/concepts/agent.md) и подключения ВМ с установленным {{ oslogin }} к {{ backup-name }}.
  * `yc backup agent reinstall` — для повторной установки агента {{ backup-name }} для ВМ с установленным {{ oslogin }}.
  * `yc backup agent debug-info` — для получения логов установки агента {{ backup-name }} для ВМ с установленным {{ oslogin }}.
  * `yc backup provider activate` — для активации сервиса и подключения к провайдеру резервного копирования.

* При выполнении команд теперь проверяется, активирован ли сервис {{ backup-name }} в каталоге.

##### {{ si-name }} {#serverless-integrations}

* Добавлена поддержка {{ er-full-name }}.

##### {{ iam-name }} {#iam}

* Изменен заголовок в табличном выводе команды `yc iam service accounts list`.

##### {{ org-full-name }} {#organization}

* В вывод команды `yc organization-manager user list --organization-id` добавлено время последней аутентификации пользователя.

##### Сервисы управляемых баз данных {#managed-db}

**{{ mgp-name }}**

* В командах `yc managed-greenplum cluster create` и `yc managed-greenplum cluster restore` добавлена поддержка опций `--master-host-group-ids` и `--segment-host-group-ids` для указания, на какие группы выделенных хостов размещать хосты мастера и сегментов {{ GP }}.

**{{ mrd-full-name }}**

* Добавлена команда `yc managed-redis backup delete` для удаления бэкапов.
* Изменена версия {{ RD }} по умолчанию на 7.2 в связи с окончанием поддержки 6.2 и 7.0.

**{{ mkf-name }}**

* В командах `yc managed-kafka cluster create`, `yc managed-kafka cluster update`, `yc managed-kafka cluster grant-permission`, `yc managed-kafka cluster revoke-permission` расширен параметр `--permission`. Его значение задается в формате `key=value,...`, в качестве `key` теперь можно использовать `allow_host` — хост, с которого действует данное правило для пользователя.

**{{ maf-name }}**

* Исправление ошибок и улучшения работы сервиса {{ maf-name }}.

### Версия 0.133.0 (09.09.24) {#version0.133.0}

#### Изменения в CLI {#cli}

* Исправлена ошибка, приводившая к подмене реальных сообщений об ошибке текстом `ERROR: Failed to retrieve data`. Затронутые проблемой версии: 0.131.0–0.132.1.

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### {{ at-name }} {#audit-trails}

* Команды для управления трейлами теперь используют поле `filtering_policy` вместо `filter`. Устаревшее поле все еще может быть доступно с помощью опции `--file` для описания запросов.

##### {{ compute-name }} {#compute}

* В командах `yc compute instance get`, `yc compute image get`, `yc compute disk get` и `yc compute snapshot get` добавлено отображение свойства `hardware_generation`.
* В командах `yc compute image create`, `yc compute disk create` и `yc compute snapshot create` добавлены параметры `--hardware-generation-id` и `--hardware-features`.

##### Сервисы управляемых баз данных {#managed-db}

* Добавлена возможность изменить сеть кластера с помощью параметров `--network-id` и `--network-name` в следующих командах:
  * `yc managed-mongodb cluster update`;
  * `yc managed-clickhouse cluster update`;
  * `yc managed-greenplum cluster update`;
  * `yc managed-postgresql cluster update`;
  * `yc managed-redis cluster update`;
  * `yc managed-mysql cluster update`;
  * `yc managed-kafka cluster update`;
  * `yc managed-elasticsearch cluster update`;
  * `yc managed-opensearch cluster update`.

**{{ mch-name }}**

* Добавлены команды `yc managed-clickhouse cluster [ clear-query-masking-rules | set-query-masking-rules ]` для работы с опцией `query_masking_rules` в {{ CH }}, позволяющей создавать правила для запросов с целью устранения утечки конфиденциальной информации.
* Для команды `yc managed-clickhouse cluster add-external-dictionary` добавлены параметры:
  * `--layout-max-array-size` — определение максимального количества ключей словаря.
  * `--http-header` — добавление HTTP-заголовков у HTTP-источников внешних словарей.
* Для команды `yc managed-clickhouse cluster add-external-dictionary --clickhouse-source` добавлен параметр `--secure` для включения SSL в соединениях.
* Для команды `yc managed-clickhouse cluster add-external-dictionary --mysql-source` добавлены параметры:
  * `--close-connection` — закрытие соединения после каждого запроса.
  * `--share-connection` — возможность использования соединения несколькими запросами.

**{{ mrd-full-name }}**

* В команды `yc managed-redis cluster [ create | update | restore ]` добавлен параметр `--websql-access`, который позволяет установить в {{ RD }} доступ через {{ websql-name }}.

**{{ mgp-name }}**

* В команды `yc managed-greenplum cluster [ create | update | restore ]` добавлен параметр `--yandexquery-access`, разрешающий доступ к кластеру из сервиса {{ yq-full-name }}.
* В команды `yc managed-greenplum cluster [ create | update ]` добавлены параметры `--analyze-and-vacuum`, `--query-killer-idle`, `--query-killer-idle-in-transaction` и `--query-killer-long-running`, позволяющие управлять фоновыми процессами {{ mgp-name }}.

**{{ maf-name }}**

* Добавлены команды для работы с сервисом {{ maf-name }}: `yc managed-airflow cluster [ get | list | delete | list-operations | start | stop | create | update ]`.

### Версия 0.132.1 (28.08.24) {#version0.132.1}

#### Изменения в CLI {#cli}

* Исправлены ошибки в документации флага `--help`.

### Версия 0.132.0 (26.08.24) {#version0.132.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### {{ iam-name }} {#iam}

* Добавлена команда `yc iam revoke-token` для отзыва скомпрометированных токенов.
* Добавлена команда `yc iam api-key list-scopes` для получения списка областей действия, доступных при создании API-ключей.

##### {{ sf-name }} {#cloud-functions}

* В команду `yc serverless function version create` добавлен параметр `--mount` для указания монтируемых ресурсов, таких как бакеты {{ objstorage-name }} и эфемерные диски.
* В команде `yc serverless function version create` параметр `--storage-mounts` помечен как `deprecated`.

##### {{ serverless-containers-name }} {#serverless-containers}

* В команду `yc serverless container revision deploy` добавлен параметр `--mount` для указания монтируемых ресурсов, таких как бакеты {{ objstorage-name }} и эфемерные диски.
* В команде `yc serverless container revision deploy` параметр `--storage-mounts` помечен как `deprecated`.

##### {{ backup-name }} {#backup}

* Добавлен параметр `--type` в команду `backup vm list` для указания типа ресурсов, которые должны возвращаться в списке.

##### {{ vpc-name }} {#vpc}

* Добавлена группа команд `yc vpc private-endpoint` для управления ресурсами VPC Private Endpoint.

##### Сервисы управляемых баз данных {#managed-db}

**{{ mmg-name }}**

* В команды `yc managed-mongodb cluster create` и `yc managed-mongodb cluster update` добавлен параметр `--disk-size-autoscaling` для включения автоматического масштабирования диска.

**{{ mrd-full-name }}**

* В командах `yc managed-redis cluster create` и `yc managed-redis cluster update` для `--disk-size-autoscaling` изменены единицы измерения `disk-size-limit` с байт на гигабайты.

### Версия 0.131.1 (15.08.24) {#version0.131.1}

#### Изменения в CLI {#cli}

* Исправлена проблема в обработке некоторых ошибок, из-за которой в тексте ошибки символ `_` заменялся на `-`.

### Версия 0.131.0 (14.08.24) {#version0.131.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### {{ backup-name }} {#backup}

* Добавлена команда `backup policy execute` для создания резервной копии виртуальной машины согласно указанной политике резервного копирования.

##### {{ iam-name }} {#iam}

* В команды `add-access-binding` и `remove-access-binding` добавлена поддержка опции `--agent`.
* Добавлено дерево команд `yc iam workload-identity` для управления федерацией удостоверений рабочей нагрузки.
* Команды `yc iam service-account list` и `yc iam service-account get` теперь показывают время последней аутентификации сервисного аккаунта.

##### {{ container-registry-name }} {#container-registry}

* В команду `yc container registry create` добавлена опция `--secure` для создания реестра с настройками безопасности.

##### Сервисы управляемых баз данных {#managed-db}

**{{ mgp-name }}**

* Добавлена команда `yc managed-greenplum cluster move` для перемещения кластера в другой каталог.

### Версия 0.130.0 (01.08.24) {#version0.130.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### {{ data-transfer-name }}

* В команду `yc datatransfer endpoint create clickhouse-source` добавлен параметр `--cluster-name`, позволяющий указать имя ClickHouse-кластера для переноса данных.

##### {{ marketplace-name }}

* Добавлена команда `yc marketplace reset-password`, ошибочно не попавшая в прошлый релиз.

##### {{ iam-name }} {#iam}

* Из дерева команд `yc iam service-control` удалены команды `pause` и `resume`.

##### {{ compute-name }}

* В команду `yc compute host-group list-instances` добавлен параметр `--host-id`, позволяющий указать ID хоста в группе хостов для листинга виртуальных машин.

##### Load Testing

* В команду `yc loadtesting agent create` добавлена возможность ожидания подключения созданного агента к сервису Load Testing:
  * флаг `--wait-ready` — не завершать команду, пока агент не перейдет в статус `READY FOR TEST`;
  * параметр `--wait-ready-timeout` — максимальное время ожидания для `--wait-ready` (default: 5m).

#### Изменения в CLI {#cli}

* Протокол авторизации федеративных аккаунтов изменен на Authorization Code Flow с Proof Key for Code Exchange (PKCE).

### Версия 0.129.0 (16.07.24) {#version0.129.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### Load Testing

* В команде `yc loadtesting test get-report-table` исправлена ошибка для тестов без табличного отчета.

##### {{ captcha-name }}

Добавлена поддержка сервиса {{ captcha-name }}:

* Команды группы `yc smartcaptcha captcha` позволяют управлять капчами.

##### {{ sws-name }}

Добавлена поддержка сервиса {{ sws-name }}:

* Команды группы `yc smartwebsecurity security-profile` позволяют управлять профилями безопасности.

##### Сервисы управляемых баз данных {#managed-db}

**{{ mrd-full-name }}**

* В команды `yc managed-redis cluster create` и `yc managed-redis cluster update` добавлен параметр `--disk-size-autoscaling` для включения автоматического масштабирования диска.

**{{ mch-name }}**

* Добавлены команды для управления правами `yc managed-kafka user grant-permission` и `yc managed-kafka user revoke-permission`.
* Добавлены команды `{{ yc-mdb-ch }} hosts add` и `{{ yc-mdb-ch }} shards add`. Параметр `copy-schema` включен по умолчанию.
* Добавлена команда для удаления бэкапа `yc managed-clickhouse backup delete`.
* В команду `yc managed-kafka cluster update` добавлен параметр `--disk-type`.
* Добавлен параметр `--backup-retain-period-days` для настройки периода хранения автоматических бэкапов.

##### {{ marketplace-name }} {#marketplace}

* Добавлена команда `yc marketplace reset-password` для сброса пароля на виртуальных машинах с установленным агентом для сброса паролей.


### Версия 0.128.0 (02.07.24) {#version0.128.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### {{ api-gw-name }} {#api-gw}

В команды `yc serverless api-gateway create` и `yc serverless api-gateway update` добавлен параметр `--execution-timeout` для указания тайм-аута на максимальное время обработки запроса к API-шлюзу.

#### Сервисы управляемых баз данных {#managed-db}

**{{ mch-name }}**

* Добавлен параметр `--convert-tables-to-replicated` для конвертации таблиц в реплицируемые при добавлении в кластер {{ ZK }}.

**{{ mgp-name }}**

* В команду `yc managed-greenplum cluster expand` добавлены опции `delay-redistribution`, `parallel`, `close-cluster`.

### Версия 0.127.0 (17.06.24) {#version0.127.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### {{ iam-name }} {#iam}

* Добавлены команды для управления метками `yc iam service-account add-labels` и `yc iam service-account remove-labels`.
* В команды `yc iam service-account create` и `yc iam service-account update` добавлен параметр `--labels` — он задает набор меток для БД.

##### {{ org-full-name }} {#organization}

* Добавлены команды для управления метками:
  * `yc organization-manager organization add-labels`,
  * `yc organization-manager organization remove-labels`,
  * `yc organization-manager federation saml add-labels`,
  * `yc organization-manager federation saml remove-labels`.
* В следующие команды добавлен параметр `--labels`, чтобы задавать набор меток для БД:
  * `yc organization-manager organization update`,
  * `yc organization-manager federation saml create`,
  * `yc organization-manager federation saml update`.

#### Сервисы управляемых баз данных {#managed-db}

* В команду `yc managed-kafka cluster create` и `yc managed-kafka cluster update` добавлена возможность задать параметры для конфигурации `disk-size-autoscaling`.

##### {{ resmgr-name }} {#resmgr}

* Добавлены команды для управления метками `yc resource-manager cloud add-labels` и `yc resource-manager cloud remove-labels`.
* В команду `yc resource-manager cloud update` добавлен параметр `--labels` — он задает набор меток для БД.

##### {{ iot-name }} {#iot}

* Добавлены команды для включения и выключения реестров `yc iot registry enable` и `yc iot registry disable`.

##### {{ sf-name }} {#cloud-functions}

* Для команды `yc serverless function version create` добавлен новый параметр `concurrency`.

### Версия 0.126.0 (04.06.24) {#version0.126.0}

#### Изменения в CLI {#cli}

* В профиль добавлено поле `region`, предназначенное для работы с различными регионами.
* В команду `init` добавлен параметр `--region`, предназначенный для инициализации CLI с определенным регионом.

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### {{ resmgr-name }} {#resmgr}

* Добавлена команда `yc resource-manager cloud create` для создания облака.
   * Параметр `--billing-account-id` позволяет автоматически привязать созданное облако к платежному аккаунту.
* Добавлена команда `yc resource-manager cloud delete` для удаления облака.
   * Параметр `--delete-after` позволяет удалить облако через указанное время.
* В команду `yc resource-manager folder delete` добавлен параметр `--delete-after` для отложенного удаления через указанное время.

##### Load Testing {#load-testing}

* В команду `yc loadtesting agent create` добавлен параметр `--platform-id` для создания виртуальной машины на указанной платформе.
* В команду `yc loadtesting test create` добавлены параметры для управления выгрузкой артефактов агента в {{ objstorage-name }}:
  * `--artifacts-output-bucket` для указания имени бакета, в который будут выгружаться артефакты.
  * `--artifacts-make-archive` для определения того, будут ли артефакты выгружаться одним архивом или по отдельности.
  * `--artifacts` для указания конкретных файлов, которые будут выгружены.

##### {{ mos-name }} {#mos}

* В команды `yc managed-opensearch cluster create` и `yc managed-opensearch cluster restore` добавлен опциональный параметр `--keystore-settings`, который позволяет задать содержимое {{ OS }} keystore.
* В команду `yc managed-opensearch cluster update` добавлены опциональные параметры `--set-keystore-settings` и `--remove-keystore-settings`:
   * `--set-keystore-settings` для указания списка записей, которые будут добавлены или заменены. Записи в keystore, которые не указаны в этом параметре, останутся без изменений.
   * `--remove-keystore-settings` для указания списка записей, которые должны быть удалены из keystore.

##### {{ sf-name }} {#cloud-functions}

* В команде `yc serverless function allow-unauthenticated-invoke` устаревшая роль `serverless.functions.invoker` заменена на новую `functions.functionInvoker`.
* Команда `yc serverless function deny-unauthenticated-invoke` теперь удаляет устаревшую роль `serverless.functions.invoker` и новую роль `functions.functionInvoker`.

##### {{ serverless-containers-name }} {#serverless-containers}

* В команде `yc serverless container allow-unauthenticated-invoke` устаревшая роль `serverless.containers.invoker` заменена на новую `serverless-containers.containerInvoker`.
* Команда `yc serverless container deny-unauthenticated-invoke` теперь удаляет устаревшую роль `serverless.containers.invoker` и новую роль `serverless-containers.containerInvoker`.

### Версия 0.125.0 (20.05.24) {#version0.125.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### {{ compute-name }}
* В команду `yc compute ssh` добавлен флаг `--public-address` для подключения к ВМ по SSH, с использованием только публичного адреса.
* По умолчанию команда `yc compute ssh` будет устанавливать соединение с ВМ через публичный адрес. Если у ВМ нет публичного адреса, то соединение будет устанавливаться через внутренний адрес.

##### {{ iam-name }}

* В команду `yc iam api-key create` добавлены опциональные параметры `--scope` и `--expires_at`:
  * `--scope` — для указания области действия API-ключа — сервисов, в которых его можно использовать. Если параметр не задан, то область действия ключа не ограничена.
  * `--expires_at` — для указания срока действия API-ключа. Если параметр не задан, то ключ не имеет срока действия.

##### {{ sf-name }} {#serverless-functions}

* Команда `yc serverless trigger create`.

  Параметры `--gateway-name`, `--gateway-id` и `--gateway-websocket-broadcast-path` позволяют указать для триггера параметры рассылки сообщений в веб-сокетные соединения {{ api-gw-name }}.

##### {{ org-full-name }} {#organization}

* Добавлена группа команд `yc organization-manager oslogin profile` для управления пользовательскими профилями {{ oslogin }}.
* В командах `yc organization-manager oslogin user-ssh-key create` и `yc organization-manager oslogin user-ssh-key update` исправлен параметр `--expires-at` при указании значения в виде интервала. Например, значение `5h` теперь отсылает к значению в будущем.

### Версия 0.124.0 (22.04.24) {#version0.124.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### Сервисы управляемых баз данных {#managed-db}

**{{ mgp-name }}**

* Добавлено дерево команд `yc managed-greenplum hba-rules` с командами `get`, `list`, `delete`, `create` и `update`.

**{{ mch-name }}**

* Параметр `--shard-name` команды `yc managed-clickhouse cluster create` помечен как устаревший (deprecated). Рекомендуется использовать аргумент `shard-name` параметра `--host`.

### Версия 0.123.0 (08.04.24) {#version0.123.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### Сервисы управляемых баз данных {#managed-db}

**{{ mch-name }}**

* Для параметра `--host` команды `yc managed-clickhouse cluster restore` добавлен опциональный аргумент `shard-name`.

**{{ mmg-name }}**

* В команду `yc managed-mongodb hosts add --host` добавлены параметры `hidden`, `priority` и `secondary-delay-secs`.
* Добавлена новая команда `yc managed-mongodb hosts update` для модификации параметров `hidden`, `priority` и `secondary-delay-secs`.

##### {{ sf-name }} {#serverless-functions}

* Изменены лимиты батчинга для команды `yc serverless trigger create`.

##### {{ backup-name }} {#backup}

* В вывод результата команды `backup resource list-tasks` добавлено поле `RESULT CODE`, отображающее код завершения операции с ВМ.

#### Изменения в CLI {#cli}

* В документацию и установочный скрипт внесены исправления, помогающие настроить автодополнение для `yc` в дистрибутивах Linux, основанных на CentOS.

### Версия 0.122.0 (27.03.24) {#version0.122.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### {{ sf-name }} {#serverless-functions}

* В команду `yc serverless function version create` добавлен параметр `--tmpfs-size` для монтирования директории `/tmp` из памяти при выделении функции 1 ГБ памяти или больше.
* Удалена команда `yc serverless trigger create cloud-logs`.

##### {{ data-transfer-name }}

Добавлены следующие команды для создания и изменения эндпоинтов {{ yds-full-name }}:
* `yc datatransfer endpoint create yds-source`;
* `yc datatransfer endpoint create yds-target`;
* `yc datatransfer endpoint update yds-source`;
* `yc datatransfer endpoint update yds-target`.

##### {{ dns-name }} {#dns}

В следующие команды добавлен параметр `--deletion-protection` для защиты зоны DNS от случайного удаления:
* `yc dns zone create`;
* `yc dns zone update`.

##### {{ compute-name }}

* Добавлена команда `yc compute instance attach-network-interface` для добавления сетевого интерфейса в уже существующую ВМ.
* Добавлена команда `yc compute instance detach-network-interface` для удаления сетевого интерфейса из уже существующей ВМ.

### Версия 0.121.0 (12.03.24) {#version0.121.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### {{ mgp-name }} {#mgp}

* Добавлено дерево команд `yc managed-greenplum pxf-datasource` с командами `get`, `list`, `delete`.
* Добавлены деревья команд `yc managed-greenplum pxf-datasource s3` и `yc managed-greenplum pxf-datasource jdbc` с командами `create` и `update`.
* Добавлены параметры `--pxf-connection-timeout`, `--pxf-upload-timeout`, `--pxf-max-threads`, `--pxf-pool-allow-core-thread-timeout`, `--pxf-poll-core-size`, `--pxf-pool-queue-capacity`, `--pxf-pool-max-size`, `--pxf-xmx`, `--pxf-xms` для команды `yc managed-greenplum cluster update`.

##### {{ org-full-name }} {#organization}

* Добавлена группа команд `yc organization-manager oslogin` для управления настройками {{ oslogin }} и пользовательскими SSH-ключами.

##### {{ container-registry-name }} {#container-registry}

* Добавлены поля `origin` и `type` в результат `yc container image list-vulnerabilities`.

##### Load Testing {#load-testing}

* Добавлена команда `yc loadtesting test wait` для ожидания окончания нагрузочного теста.
* В команде `yc loadtesting test create` добавлены флаги `--wait` и `--wait-idle-timeout` для ожидания окончания созданного нагрузочного теста.
* В команду `yc loadtesting test create` добавлены параметры `--configuration agent-by-filter=""` и `--configuration anonymous-agent=true` для выбора агента нагрузочного тестирования по фильтру и выбора анонимного агента соответственно.
* В команду `yc loadtesting agent list` добавлен параметр `--filter` для фильтрации списка агентов.

##### {{ vpc-name }} {#vpc}

* В команду `yc vpc address create` добавлен параметр `--dns-record` для указания DNS-спецификаций адреса.
* В команду `yc vpc address update` добавлены параметры:

  * `--dns-record` для указания DNS-спецификаций адреса;
  * `--clear-dns-records` для удаления всех DNS-спецификаций адреса.

### Версия 0.120.0 (01.03.24) {#version0.120.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### {{ compute-name }}

* В команде `yc compute connect-to-serial-port` поддержана авторизация через {{ oslogin }}.

##### {{ at-name }}

* Добавлено дерево команд `yc audit-trails trail` с командами `get`, `list`, `create`, `update`, `delete`, `list-operations`, `list-access-bindings`, `set-access-bindigns`, `add-access-binding`, `remove-access-binding` для управления трейлами.

### Версия 0.119.0 (27.02.24) {#version0.119.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### {{ iam-name }} {#iam}

* Добавлено дерево команд `yc iam service-control`с командами `get`, `list`, `enable`, `pause`, `resume`, `disable` для управления доступом сервисов к ресурсам в облаке.

##### {{ compute-name }}

* В командах `yc compute instance create` и `yc compute instance update` добавлена поддержка настроек серийного порта.

### Версия 0.118.0 (14.02.24) {#version0.118.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### {{ mgp-name }}

* Добавлено дерево команд `yc managed-greenplum backups` с командами `get`, `list`, `delete` для управления резервными копиями.
* Добавлена команда `yc managed-greenplum cluster backup` для создания резервной копии.

##### {{ compute-name }}

* В команду `yc compute ssh` добавлен параметр `--identity-file` для подключения к ВМ по SSH с указанием пользовательского ключа.

##### {{ data-transfer-name }}

- Для следующих команд добавлен параметр `--file` для указания YAML-файла для конфигурации запроса:
  * `yc datatransfer transfer create`
  * `yc datatransfer transfer update`
  * `yc datatransfer endpoint create`
  * `yc datatransfer endpoint update`

##### {{ org-full-name }} {#organization}

* Добавлена команда `yc organization-manager federation saml delete-user-accounts` для удаления федеративных пользователей.

##### Load Testing

Добавлена команда `yc loadtesting test get-report-table` для получения табличного отчета по прошедшему нагрузочному тесту.

##### {{ dns-name }} {#dns}

* В команду `yc dns zone list-records` добавлен параметр `--page-token` для включения разбиения на страницы по page-токену.

### Версия 0.117.0 (30.01.24) {#version0.117.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### Сервисы управляемых баз данных {#managed-db}

**{{ mgp-name }}**

Для команды `yc managed-greenplum cluster restore` добавлен параметр `restore-only`, который позволяет восстановить только указанные объекты.

##### {{ iot-name }} {#iot}

В команды `yc iot registry create`, `yc iot registry update`, `yc iot broker create` и `yc iot broker update` добавлены параметры:

* `--no-logging` — выключает логирование из реестра или брокера.
* `--log-group-id`, `--log-group-name` — идентификатор или имя лог-группы, в которую будут передаваться логи.
* `--log-folder-id`, `--log-folder-name` — идентификатор или имя каталога, в стандартную лог-группу которого будут передаваться логи.
* `--min-log-level` — минимальный уровень логирования записей.

##### {{ managed-k8s-name }} {#k8s}

В команде `k8s cluster update` исправлена ошибка, возникающая, когда в качестве позиционного аргумента передается `cluster-id`.

### Версия 0.116.0 (15.01.24) {#version0.116.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### Сети в сервисах бессерверных вычислений {#serverless}

Добавлена группа команд `yc serverless network` для управления сетями, которые используются в сервисах бессерверных вычислений ({{ sf-name }}, {{ serverless-containers-name }} и {{ api-gw-name }}):

  * `yc serverless network get-used` — получение информации о сети, которая подключена к ресурсам сервисов бессерверных вычислений;
  * `yc serverless network list-used` — получение списка сетей, которые подключены к ресурсам сервисов бессерверных вычислений;
  * `yc serverless network list-connections` — получение списка ресурсов сервисов бессерверных вычислений, которые подключены к какой-либо сети из заданной области (сеть, каталог, облако);
  * `yc serverless network trigger-used-cleanup` — инициировать скорейшую очистку сети от системных подсетей, если она больше не используется в сервисах бессерверных вычислений.

##### {{ iam-name }} {#iam}

* В дерево команд `iam`, `resource-manager` и `organization-manager` добавлена поддержка листинга более 1000 ресурсов через параметр `limit`.

##### {{ objstorage-name }}

* В команду `yc storage bucket update` для параметров `--lifecycle-rules/` и `--lifecycle-rules-from-file` добавлена поддержка логического оператора `И` (`andOperation`) для объединения условий в фильтре объектов.
* В команду `yc storage bucket update` добавлен параметр `--encryption key-id=<идентификатор_ключа>` для изменения используемого ключа шифрования, а также параметр `--remove-encryption` для отключения шифрования в бакете.

##### Сервисы управляемых баз данных {#managed-db}

**{{ mch-name }}**

* В команде `{{ yc-mdb-ch }} cluster update` добавлена возможность указать параметр `cloud-storage-data-cache-max-size` в удобном для чтения формате.

##### {{ cdn-name }} {#cdn}

В команды `yc cdn resource update` и `yc cdn resource create` добавлены параметры для определения опции *ip address acl*:

* `--policy-type` — политика доступа клиентов по IP-адресам. Одно из значений *allow* или *deny*;
* `--acl-excepted-values` — список IP-адресов, доступ по которым будет разрешен или запрещен в зависимости от указанного policy-type.

##### Load Testing

Добавлено дерево команд `yc loadtesting` для управления сервисом нагрузочного тестирования:

* `yc loadtesting agent` — управление агентами нагрузочного тестирования;
* `yc loadtesting test-config` — управление шаблонами конфигураций нагрузочных тестов;
* `yc loadtesting test` — запуск нагрузочных тестов и управление проведенными нагрузочными тестами.

### Версия 0.115.0 (18.12.23) {#version0.115.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### Сервисы управляемых баз данных {#managed-db}

**{{ mgp-name }}**

* В команды `yc managed-greenplum cluster create` и `yc managed-greenplum cluster update` добавлен параметр `--backup-retain-period-days`.

**{{ mch-name }}**

* Параметр `network-id` для `yc managed-clickhouse cluster restore` теперь опциональный.

##### {{ alb-name }} {#alb}

* В команды `yc alb virtual-host create` и `yc alb virtual-host update` добавлен параметр `--security-profile-id` для указания профиля безопасности из {{ sws-name }}.

##### {{ compute-name }} {#compute}

* Команды `yc compute instance`, `yc compute disk`, `yc compute image`, `yc compute snapshot`, `yc compute snapshot-schedule`, `yc compute placement-group`, `yc compute host-group`, `yc compute disk-placement-group`, `yc compute filesystem`, `yc compute gpu-cluster`: добавлена возможность отображать и управлять правами доступа с помощью `list-access-bindings`, `set-access-bindings`, `add-access-binding` и `remove-access-binding`.
* Добавлена команда `yc compute instance simulate-maintenance-event`.

### Версия 0.114.0 (05.12.23) {#version0.114.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

#### {{ objstorage-name }}

* Исправлена передача имени бакета в команды `yc storage bucket create`, `yc storage bucket update`, `yc storage bucket set-https`.

#### {{ sf-name }} {#serverless-functions}

В команду `yc serverless function version create` добавлен параметр для указания монтирования бакетов в функцию:

* `--storage-mounts`, пример: `--storage-mounts mount-point=dir,bucket=user-bucket,read-only=false`.

#### {{ serverless-containers-name }} {#serverless-containers}

В команду `yc serverless container revision deploy` добавлен параметр для указания монтирования бакетов в контейнер:

* `--storage-mounts`, пример: `--storage-mounts mount-point-path=/data,bucket=user-bucket,read-only=false`.

##### {{ compute-name }} {#compute}

* В команде `yc compute ssh` все временные сертификаты сохраняются в домашней директории пользователя.
* В команде `yc compute ssh` пользовательские параметры теперь ставятся в конец запускаемой команды `ssh`.
* В команды `yc compute disk relocate` и `yc compute instance relocate` добавлена возможность релокации нереплицируемых дисков с заданными группами размещения и ВМ с такими дисками.
* В команды `yc compute instance create` и `yc compute instance update` добавлены параметры `--maintenance-policy` и `--maintenance-grace-period`.
* Добавлена проверка на одновременное указание параметров `--spread-strategy` и `--partitions` при создании группы размещения.
* Исправлена работа PAGER для справки `help`. Теперь при запуске команды с флагом `--help` открывается окно `less`.

##### {{ cloud-logging-name }} {#cloud-logging}

* Исправлена ошибка, когда при лимите свыше 1000 строк ответ содержал не более 1000 строк.

#### {{ cdn-name }} {#cdn}

В команды `yc cdn resource update` и `yc cdn resource create` добавлены параметры для настройки доступа к ресурсу по защищенному токену (_secure token_):

* `--secure-key` — секретный ключ, который будет применяться для генерации пользовательских ссылок.
* `--enable-ip-url-signing` — опциональный параметр для ограничения доступа к ресурсам по IP-адресу.
* `--clear-secure-key` — параметр для отключения доступа к ресурсу по защищенному токену.

#### Сервисы управляемых баз данных {#managed-db}

**{{ mch-name }}**

* Расширен список выводимых полей в отображении по умолчанию списка шардов и кластеров.
* Добавлены тип и размер резервной копии при выводе списка резервных копий.
* Исправлен баг при попытке восстановить кластер с включенным гибридным хранилищем или SQL Management командой `yc managed-clickhouse cluster restore`.

### Версия 0.113.0 (31.10.23) {#version0.113.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### {{ managed-k8s-name }} {#k8s}

* В команду `yc k8s node-group update` добавлен параметр `--location`. Это параметр позволяет изменить [зону доступности](../overview/concepts/geo-scope.md), в которой развернута группа узлов.

##### Сервисы управляемых баз данных {#managed-db}

**{{ mkf-name }}**

* Команды `yc managed-kafka cluster create` и `yc managed-kafka cluster update`: флаг `--unmanaged-topics` помечен как `deprecated`. Соответствующее поле больше не отправляется в запросах API, но флаг останется для сохранения обратной совместимости.

**{{ mos-name }}**

* Добавлена группа команд `yc managed-opensearch` для управления базами данных {{ mos-name }}.

**{{ mch-name }}**

* Для команды `yc managed-clickhouse cluster --mongodb-source` добавлена настройка `options`.
* Для команды `yc managed-clickhouse cluster set-compression` добавлена настройка `level`.

##### {{ compute-name }} {#compute}

* Добавлена возможность замены переменных окружения в шаблонах, загружаемых с помощью команды `--metadata-from-file`.

##### {{ vpc-name }} {#vpc}

* Добавлена команда `yc vpc subnet relocate`.

### Версия 0.112.0 (12.10.23) {#version0.112.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

###### {{ compute-name }} {#compute}

* Поддержано подключение к CentOS 7 с помощью команды `yc compute ssh`.
* Добавлены команды `yc compute instance relocate` и `yc compute disk relocate` для перемещения ВМ и дисков между зонами доступности.

### Версия 0.111.0 (21.09.23) {#version0.111.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### {{ compute-name }} {#compute}

* Поддержан параметр `--network-interface` в команде `yc compute instance relocate`.
* Добавлена группа команд `yc compute ssh` для подключения к ВМ по сертификату, выписанному с помощью {{ oslogin }}, и экспорта этого сертификата. {{ oslogin }} используется для предоставления пользователям доступа к ВМ по SSH через {{ iam-short-name }}.

##### {{ mpg-name }}

* В команды `yc managed-postgresql cluster create`, `yc managed-postgresql cluster update` и `yc managed-postgresql cluster restore` добавлено значение `16` для параметра `--postgresql-version string`. Оно позволяет создать кластер {{ PG }} версии 16.


##### {{ iot-name }} {#iot}

* Добавлена группа команд `yc iot registry yds-export` для управления экспортом сообщений из IoT в Data Streams.



##### {{ cloud-logging-name }} {#cloud-logging}

* Исправлена ошибка вывода `yc logging read` для форматов json и json-rest



##### {{ sf-name }} {#serverless-functions}

В команду `yc serverless function version create` добавлены параметры асинхронного вызова:
* `--async-max-retries` - для указания максимального количества попыток вызова функции
* `--async-service-account-id` - для указания сервисного аккаунта для вызова функции
* `--async-success-ymq-arn` - для указания очереди для успешного результата
* `--async-success-sa-id` - для указания сервисного аккаунта для записи в очередь успешного результата
* `--async-failure-ymq-arn` - для указания очереди для неуспешного результата
* `--async-failure-sa-id` - для указания сервисного аккаунта для записи в очередь неуспешного результата


### Версия 0.110.0 (14.09.23) {#version0.110.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### {{ api-gw-name }} {#api-gw}

* В команды `yc serverless api-gateway create` и `yc serverless api-gateway update` добавлены параметры:
  * `--variables` — для указания значений параметров спецификации.
  * `--canary-weight` — для указания доли входящих запросов, обрабатываемых канареечным релизом шлюза.
  * `--canary-variables` — для указания значений параметров спецификации канареечного релиза.

* Добавлена команда `yc serverless api-gateway release-canary` для замены параметров спецификации параметрами канареечного релиза и удаления последнего.

* Добавлена команда `yc serverless api-gateway rollback-canary` для отключения канареечного релиза за счет установки параметру `weight` значения, равного `0`.


##### {{ iam-name }} {#iam}

* Удалены группы команд `yc iam federation` и `yc iam certificate` для управления SAML-совместимыми федерациями на уровне каталога. Для работы с SAML-совместимыми федерациями теперь используйте группу команд `yc organization-manager federation`.


##### {{ ig-name }} {#instance-groups}

Исправлена проблема команды `yc compute instance-group update`, когда не обрабатывалось имя группы ВМ, если для конфигурации использовался файл в формате YAML.

##### {{ compute-name }} {#compute}

* В командах `yc compute instance create` и `yc compute instance update` добавлен параметр `--placement-group-partition` для указания номера раздела в группе размещения (partition).


##### {{ cloud-logging-name }} {#cloud-logging}

* В команде `yc logging read` убрали ограничение для параметра `--limit`. Теперь можно выводить более 1000 записей.


##### Сервисы управляемых баз данных {#managed-db}

**{{ mmg-name }}**

* Добавлена возможность создавать шардированный кластер. Если в конфигурации присутствуют соответствующие типы хостов, то кластер будет создан автоматически.
* В команды `yc mongodb cluster create`, `yc mongodb cluster update` и `yc mongodb cluster restore` добавлен параметр `--performance-diagnostics`.

**{{ mpg-name }}**

* Добавлена команда `yc managed-postgresql backup delete` для удаления ручных бэкапов.
* В команду `yc managed-postgresql cluster update` добавлены флаги:
  * `--disk-size-autoscaling` — для управления настройками сервиса автоматического увеличения диска.
  * `--yandexquery-access` — для разрешения доступа к кластеру из сервиса {{ yq-full-name }}.

**{{ mch-name }}**

* В команды `yc managed-clickhouse cluster create` и `yc managed-clickhouse cluster update` добавлен флаг `--cloud-storage-prefer-not-to-merge`, позволяющий отключать слияние частей данных в {{ objstorage-name }}.

### Версия 0.109.0 (10.08.23) {#version0.109.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### {{ sf-name }} {#cloud-functions}

* В команду `yc serverless trigger create mail` добавлена возможность настройки бакета для сохранения вложений письма.
* В команды `yc serverless trigger create iot-devices`, `yc serverless trigger create iot-broker`, `yc serverless trigger create object-storage`, `yc serverless trigger create container-registry` и `yc serverless trigger create mail`:
  * Добавлен параметр `--batch-size` для указания размера группы сообщений.
  * Добавлен параметр `--batch-cutoff` для указазания максимального времени формирования группы.
* В команду `yc serverless trigger create logging` добавлен параметр `--stream-names` для фильтрации по имени потока логов.
* Добавлена команда `yc serverless function version delete` для удаления версий функций.

##### {{ kms-name }} {#kms}

* В команды ассиметричного шифрования и подписи `yc kms asymmetric-encryption-crypto decrypt`, `yc kms asymmetric-signature-crypto sign` и `yc kms asymmetric-signature-crypto sign-hash` добавлены параметры `--inform` и `--outform` для указания формата входных и выходных данных.
* В командах подписи `yc kms asymmetric-signature-crypto sign` и `yc kms asymmetric-signature-crypto sign-hash` параметр `--signature-file`, указывающий на файл, в который надо сохранить полученное значение подписи, переименован в `--signature-output-file`.

##### {{ managed-k8s-name }} {#k8s}

* В команду `yc k8s node-group create` добавлен параметр `--gpu-cluster-id` для добавления узла из группы узлов в кластер с GPU.
* В команду `yc k8s node-group create` добавлен параметр `--gpu-environment` для настройки предустановленного окружения для узлов с GPU.

##### {{ compute-name }} {#compute}

* В команду создания группы размещения дисков `yc compute disk-placement-group create` добавлен параметр `--strategy` для указания стратегии размещения. Может принимать значения `SPREAD` или `PARTITION`.
* В команду создания группы размещения дисков `yc compute disk-placement-group create` добавлен параметр `--partition-count`. Задает количество разделов для группы со стратегией `PARTITION`.
* В команду создания диска `yc compute disk create` добавлен параметр `--disk-placement-group-partition` для указания номера раздела в группе размещения.
* Добавлена колонка `PLACEMENT GROUP` в таблице со списком дисков, получаемых командой `yc compute disk list`.
* Добавлена колонка `STRATEGY` в таблице со списком групп размещения дисков, получаемых командой `yc compute disk-placement-group list`.

##### {{ cloud-logging-name }} {#cloud-logging}

* Добавлена группа `yc logging sink`.

##### {{ ig-name }} {#instance-groups}

* Добавлены команды `yc compute instance-group rolling-restart` и `yc compute instance-group rolling-recreate` для перезапуска и пересоздания ВМ в группе с учетом ограничений группы.

##### {{ dns-name }} {#dns}

* Добавлена команда `yc dns zone update-private-networks` для атомарного изменения списка сетей для приватных зон.

##### Сервисы управляемых баз данных {#managed-db}

**{{ mmg-name }}**

* Добавлена команда `yc managed-mongodb backup delete` для удаления резервных копий.

### Версия 0.108.1 (06.07.23) {#version0.108.1}

#### Изменения в CLI {#cli}

* Команда `oslogin` временно удалена.

### Версия 0.108.0 (04.07.23) {#version0.108.0}

#### Изменения в CLI {#cli}

* Добавлена команда `oslogin`, предназначенная для получения логина текущего пользователя ОС.
* Отключено отображение глобальных параметров по умолчанию для всех команд при вызове `yc [command] -h`. Для просмотра глобальных параметров используйте команду `yc help [command]`.

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### {{ kms-name }} {#kms}

* В {{ kms-full-name }} поддержана работа с асимметричными криптографическими ключами. Функционал находится на стадии [Preview](../overview/concepts/launch-stages.md). Подробнее про сервис читайте в [документации](../kms/).

### Версия 0.107.0 (15.06.23) {#version0.107.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### {{ compute-name }} {#compute}

* В команду `yc compute placement-group create` добавлен параметр `--partitions`, позволяющий указать количество партиций в `partitionPlacementStrategy`.

##### Сервисы управляемых баз данных {#managed-db}

**{{ mrd-full-name }}**

* Унифицировали конфигурационные параметры кластеров {{ mrd-full-name }} для разных версий {{ RD }}.

**{{ mgp-name }}**

* В команду `yc managed-greenplum cluster restore` добавлен параметр:
  * `--segment-host-count`, позволяющий указать количество хостов с сегментами в восстановленном кластере.
  * `--segment-in-host`, позволяющий указать количество сегментов на хосте в восстановленном кластере.

**{{ mmy-name }}**

* В команду `yc managed-mysql user update` добавлен параметр `--global-permissions`, позволяющий выдать привилегии `FLUSH_OPTIMIZER_COSTS` и `SHOW_ROUTINE`.

### Версия 0.106.0 (19.05.23) {#version0.106.00}

#### Изменения в CLI {#cli}

* В команду `yc organization-manager federation saml` добавлен флаг `--force-authn`.
* Добавлена опция конфигурации `fed-auth-browser-skip` для пропуска подтверждения открытия браузера (нажатия **Enter**) при аутентификации от имени федеративного пользователя. Опция принимает значения `true` и `false`.

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### {{ managed-k8s-name }} {#k8s}

* В параметр `--master-logging` добавлен флаг `audit-enabled`, позволяющий включать и выключать загрузку логов аудита кластера {{ k8s }} в {{ cloud-logging-full-name }}.

##### {{ backup-name }} {#backup}

* Добавлены команды группы `yc backup` для управления подключением виртуальных машин к {{ backup-full-name }}, их резервными копиями и политиками резервного копирования.

### Версия 0.105.0 (15.05.23) {#version0.105.00}

#### Изменения в CLI {#cli}

* Добавлен параметр `--impersonate-service-account-id` для выполнения действий от имени сервисного аккаунта. В параметре передается идентификатор сервисного аккаунта, тип данных значения — string.

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### {{ cloud-logging-name }} {#cloud-logging}

* Исправлена работа команды `yc logging read` при указании флага `--follow`.

##### {{ managed-k8s-name }} {#k8s}

В команду `yc k8s node-group create` добавлен параметр `--container-network-settings` для конфигурации контейнерной сети узлов кластера. В этом параметре в свойстве `pod-mtu` можно передать значение MTU для подов.

##### Сервисы управляемых баз данных {#managed-db}

**{{ mkf-name }}**

* Добавлена поддержка {{ KF }} версий 3.x, начиная с 3.3.

### Версия 0.104.0 (19.04.23) {#version0.104.00}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### {{ sf-name }} {#serverless-functions}

* В команду `yc serverless trigger timer create` добавлен параметр `--payload` для привязки пользовательских данных к событию от таймера.

##### {{ cloud-desktop-name }} {#cloud-desktop}

* Группа команд `yc cloud-desktop` переименована в `yc desktops`.
* Добавлена пометка `[PREVIEW]` к группе команд `yc desktops`.
* Добавлена команда `yc desktops desktop restart`, которая позволяет перезагружать рабочий стол.

##### {{ compute-name }} {#compute}

* Исправлен листинг большого количества объектов в каталоге для всех сущностей {{ compute-short-name }}.

##### Сервисы управляемых баз данных {#managed-db}

**{{ mch-name }}**

Добавлена команда `yc managed-clickhouse cluster list-external-dictionaries` для листинга списка добавленных внешних словарей.

##### {{ cloud-logging-name }} {#cloud-logging}

* В команду `yc logging read` добавлены позиционные параметры `SINCE` и `FILTER`, пример: `yc logging read default 1d "level = INFO"`
* В команду `yc logging write` добавлены позиционные параметры `MESSAGE` и `JSON-PAYLOAD`, пример: `yc logging write default test "{\"key\":\"value\"}"`

##### {{ sf-name }} {#functions}

* В команды `yc serverless function logs` и `yc serverless function version logs` добавлены позиционные параметры `SINCE` и `FILTER`, пример: `yc serverless function logs default 1d "level = INFO"`

##### {{ iot-name }} {#iot}

В команду `yc iot broker logs` добавлены позиционные параметры `SINCE` и `FILTER`, пример: `yc iot broker logs default 1d "level = INFO"`

### Версия 0.103.0 (15.03.23) {#version0.103.00}



#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### {{ api-gw-name }} {#api-gw}

В команды `yc serverless api-gateway create` и `yc serverless api-gateway update` добавлены параметры:

* `--no-logging` — для выключения логинга из API-шлюза.
* `--log-group-id`, `--log-group-name` — для указания лог-группы, в которую следует отправлять логи.
* `--log-folder-id`, `--log-folder-name` — для отправки логов в стандартную лог-группу заданного каталога.
* `--min-log-level` — для указания минимального уровня логирования записей.



##### {{ compute-name }} {#compute}

* Добавлена группа команд `yc compute gpu-cluster` для управления GPU-кластерами.
* Добавлены параметры `--gpu-cluster-id` и `--gpu-cluster-name` в команду `yc compute instance create` для создания виртуальной машины в GPU-кластере.


### Версия 0.102.0 (09.02.23) {#version0.102.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}


##### {{ ig-name }} {#instance-groups}

Исправлена проблема `update` `instance-group` при указании через `name`.

##### {{ alb-name }} {#alb}

Добавлена поддержка аргументов командной строки для поиска соответствий по регулярному выражению`--regex-path-match` и `--regex-fqmn-match`. Используются аналогично `exact` и `prefix`:
* `yc alb virtual-host insert-http-route --regex-path-match my_cool_regex`
* `yc alb virtual-host insert-grpc-route --regex-fqmn-match my_cool_regex`

Флаг `--rewrite-request-id`, отвечающий за перезапись заголовка `x-request-id` новым значением, добавлен в следующие команды:
* `yc application-load-balancer load-balancer add-listener`
* `yc application-load-balancer load-balancer update-listener`
* `yc application-load-balancer load-balancer add-sni`
* `yc application-load-balancer load-balancer update-sni`


#### Сервисы управляемых баз данных {#managed-db}

**{{ mpg-name }}**

Добавлены новые параметры для команд `yc managed-postgresql user create` и `yc managed-postgresql user update` :
* `--statement-timeout` — позволяет задавать `statement_timeout` в миллисекундах для указанного пользователя.
* `--idle-in-transaction-session-timeout` — позволяет задавать `idle_in_transaction_session_timeout` в миллисекундах для указанного пользователя.
* `--wal-sender-timeout` — позволяет задавать `wal_sender_timeout` в миллисекундах для указанного пользователя.

### Версия 0.101.0 (16.01.23) {#version0.101.0}



#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### {{ managed-k8s-name }} {#managed-kubernetes}

В команды `yc managed-kubernetes cluster create` и `yc managed-kubernetes cluster update` добавлен параметр `--master-logging` для настройки логирования со следующими свойствами:

* `enabled` — флаг для отправки логов в {{ cloud-logging-name }}.
* `log-group-id` — ID [лог-группы](../logging/migration-to-monium.md), в которую нужно отправлять логи.
* `folder-id` — ID каталога, в который нужно отправлять логи. Логи будут отправляться в лог-группу каталога по умолчанию.
* `kube-apiserver-enabled` — флаг для отправки логов `kube-apiserver` в {{ cloud-logging-name }}.
* `cluster-autoscaler-enabled` — флаг для отправки логов `cluster-autoscaler` в {{ cloud-logging-name }}.
* `events-enabled` — флаг для отправки событий {{ k8s }} в {{ cloud-logging-name }}.

Если отправка логов включена, но не указаны ни `log-group-id`, ни `folder-id`, логи будут отправляться в каталог, где находится кластер, в лог-группу по умолчанию. Указывать одновременно `log-group-id` и `folder-id` нельзя.

##### {{ network-load-balancer-name }} {#network-load-balancer}

В команды `yc load-balancer network-load-balancer create` и `yc load-balancer network-load-balancer update` добавлен флаг `--deletion-protection` для защиты балансировщика от случайного удаления.



##### {{ serverless-containers-name }} {#serverless-containers}

В команду `yc serverless container revision deploy` добавлены параметры:

* `--no-logging` — флаг для выключения логирования из контейнера.
* `--log-group-id`, `--log-group-name` — ID или имя [лог-группы](../logging/migration-to-monium.md), в которую нужно отправлять логи.
* `--log-folder-id`, `--log-folder-name` — ID или имя каталога, в который нужно отправлять логи. Логи будут отправляться в лог-группу каталога по умолчанию.
* `--min-log-level` — минимальный уровень логирования.



##### {{ vpc-name }} {#vpc}

В команды `yc vpc address create` и `yc vpc address update` добавлен флаг `--deletion-protection` для защиты статического публичного IP-адреса от случайного удаления.


### Версия 0.100.0 (27.12.22) {#version0.100.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}


##### {{ compute-name }} {#compute}

* В команде `yc compute instance update` добавлена возможность редактирования правил размещения на хостах.



##### {{ serverless-containers-name }} {#serverless-containers}

В команду `yc serverless container revision deploy` добавлены параметры:
* `--zone-instances-limit` — максимальное количество экземпляров контейнера в зоне доступности;
* `--zone-requests-limit` — максимальное количество одновременно выполняемых вызовов контейнера в зоне доступности.



##### Сервисы управляемых баз данных {#managed-db}

**{{ mgp-name }}**

* Добавлена команда `yc managed-greenplum cluster restore` для восстановления кластера из бэкапа.
* Добавлена команда `yc managed-greenplum cluster list-backups` для просмотра бэкапов кластера.
* В команде `yc managed-greenplum update` появился флаг `--assign-public-ip`, чтобы назначить или отозвать публичный IP-адрес кластера.


### Версия 0.99.0 (01.12.22) {#version0.99.0}

#### Изменения в CLI {#cli}

**{{ objstorage-name }}**

* Добавлена поддержка {{ objstorage-name }} (control plane). Список возможностей:
  * Создание бакетов с возможностью указания класса хранения, максимального размера бакета и ACL.
  * Обновление параметров бакета: `ACL`, `политики`, `настройки вебсайтов`, `CORS`, `флаги анонимного доступа`, `настройки Lifecycle`, `максимальный размер бакета` и `класс хранения`.
  * Удаление бакета.
  * Привязка/отвязка HTTPS-сертификата к бакету.

#### Изменения в сервисах {{ yandex-cloud }} {#services}


##### {{ alb-name }} {#alb}

* Добавлена команда `yc application-load-balancer load-balancer logging` для настройки логов балансировщика. Параметры команды:
  * `--log-group-id`, `--log-group-name` — для задания лог-группы из {{ cloud-logging-name }}.
  * `--enable` и `--disable` — для включения и выключения записи логов балансировщика в лог-группу из {{ cloud-logging-name }}.
  * `--discard` — для задания правил отбрасывания части логов на основе HTTP- или gRPC-кодов.


##### Сервисы управляемых баз данных {#managed-db}

**{{ mes-name }}**

* В команде `{{ yc-mdb-es }} cluster restore` с параметром `--folder-id` можно передать каталог для восстановления кластера.

**{{ mmg-name }}**

* В команде `{{ yc-mdb-mg }} cluster restore` с параметром `--folder-id` можно передать каталог для восстановления кластера.

**{{ mmy-name }}**

* В команде `{{ yc-mdb-my }} cluster restore` с параметром `--folder-id` можно передать каталог для восстановления кластера.

**{{ mrd-full-name }}**

* В команде `{{ yc-mdb-rd }} cluster restore` с параметром `--folder-id` можно передать каталог для восстановления кластера.


**{{ mms-name }}**

* В команде `{{ yc-mdb-ms }} cluster restore` с параметром `--folder-id` можно передать каталог для восстановления кластера.



##### {{ sf-name }} {#serverless-functions}

В команду `yc serverless function version create` добавлены параметры: 
* `--no-logging` — отключает логирование в функции.
* `--log-group-id`, `--log-group-name` — отправляет логи в заданную лог-группу.
* `--log-folder-id`, `--log-folder-name` — отправляет логи в стандартную лог-группу заданного каталога.
* `--min-log-level` — задает минимальный уровень логирования записей.


### Версия 0.98.0 (09.11.22) {#version0.98.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### Сервисы управляемых баз данных {#managed-db}

**{{ mkf-name }}**

* Добавлены команды группы `yc managed-kafka connector-s3-sink`, которые позволяют управлять коннекторами типа S3-Sink, а именно создавать (create) и модифицировать (update) их.

* В команды `yc managed-kafka cluster create` и `yc managed-kafka cluster update` добавлен параметр для задания и изменения конфигурации Kafka-брокеров — `sasl-enabled-mechanisms`.

* Исправлен баг с изменением поля `properties` у коннекторов.

**{{ mpg-name }}**

* В команды `yc managed-postgresql cluster create`, `yc managed-postgresql cluster update` и `yc managed-postgresql cluster restore` добавлено значение `15` для параметра `--postgresql-version string`. Оно позволяет создать кластер {{ PG }} версии 15.

* Для команды `yc managed-postgresql cluster create` изменено значение по умолчанию для версии создаваемого кластера {{ PG }}. Новое значение по умолчанию — `15`.

* В команду `yc managed-postgresql cluster restore` добавлена возможность восстановления кластера {{ PG }} в заданный каталог.

### Версия 0.97.0 (10.10.22) {#version0.97.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}


##### {{ api-gw-name }} {#api-gw}

* Параметр `domainId` команды `add-domain` больше не поддерживается.


#### Сервисы управляемых баз данных {#managed-db}

**{{ mgp-name }}**

* Добавлена команда `yc managed-greenplum cluster expand`, которая позволяет расширить существующий кластер {{ mgp-name }}. Параметры команды:

  * `--segment-host-count` — количество добавляемых в кластер хостов;
  * `--add-segments-per-host-count` — количество сегментов, добавляемых на каждый хост кластера;
  * `--duration-seconds` — максимальная длительность сеанса распределения данных в секундах.

**{{ mkf-name }}**

* Прекращена поддержка {{ KF }} версий 2.1 и 2.6.

### Версия 0.96.0 (19.09.22) {#version0.96.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}


##### {{ alb-name }} {#alb}

* Добавлена команда `yc application-load-balancer load-balancer autoscale` для управления количеством ресурсных единиц балансировщика.
  В команду есть параметры:
  * `--min-zone-size` — минимальное число ресурсных единиц в одной зоне;
  * `--max-size` — максимальное числа ресурсных единиц во всех зонах суммарно.

* В команду `yc alb load-balancer create` добавлены параметры:
  * `--log-group-id`, `--log-group-name` — для задания лог-группы из {{ cloud-logging-name }};
  * `--disable-logging` — для создания балансировщика без записи логов в лог-группу из {{ cloud-logging-name }}.

* В команду `yc alb load-balancer update` добавлены параметры:
  * `--log-group-id`, `--log-group-name` — для задания лог-группы из {{ cloud-logging-name }};
  * `--enable-logging` и `--disable-logging` — для включения и выключения записи логов балансировщика в лог-группу из {{ cloud-logging-name }}.

##### {{ compute-name }} {#compute}

* Добавлена группа команд `yc compute snapshot-schedule` для управления снимками диска по расписанию.
* В команду `yc compute instance create` добавлен параметр `--metadata-options` для управления доступом к метаданным ВМ.

###### {{ dns-name }} {#dns}

* Команда `yc dns zone list-records` теперь имеет фильтрацию по имени и типу записи с помощью параметров `--record-name` и `--record-type`.


##### Изменения в сервисах управляемых баз данных {#managed-db}

**{{ mpg-name }}**

* Команды `yc managed-postgresql cluster create`, `yc managed-postgresql cluster update` и `yc managed-postgresql cluster restore`: для параметра `--postgresql-version string` добавлены значения `11-1c`, `12-1c`, `13-1c`, `14-1c` для создания кластера {{ PG }} версий 11-1c, 12-1c, 13-1c, 14-1c.


##### {{ iot-name }} {#iot}

* Добавлена группа команд `yc iot broker` для управления MQTT-брокером.

##### {{ sf-name }} {#serverless-functions}

Добавлены команды:

* `yc serverless trigger create iot-broker` — для создания триггеров для MQTT-брокеров.
* `yc serverless trigger create mail` — для создания триггеров для почты.

В команду `yc serverless function version create` добавлен параметр `--secret` для добавления [секретов](../lockbox/) к версии.

##### {{ serverless-containers-name }} {#serverless-containers}

В команду `yc serverless container revision deploy` добавлены параметры:
* `--secret` — для добавления секретов к ревизии;
* `--min-instances` — чтобы указать минимальное количество подготовленных экземпляров контейнера.


### Версия 0.95.0 (02.09.22) {#version0.95.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}


##### {{ api-gw-name }} {#api-gw}

* В команду `yc serverless api-gateway add-domain` добавлены параметры:

  * `--domain` — для указания FQDN подключаемого домена из {{ certificate-manager-name }};
  * `--certificate-id` — для указания идентификатора сертификата из {{ certificate-manager-name }}.

  Параметр `--domain-id` считается устаревшим, вместо него рекомендуется использовать параметру `--domain` и `--certificate-id`.

* Добавлена группа команд `yc serverless api-gateway websocket` для работы с соединениями по протоколу WebSocket:

  * `yc serverless api-gateway websocket get` — получение информации о соединении;
  * `yc serverless api-gateway websocket send` — отправка данных в соединении;
  * `yc serverless api-gateway websocket disconnect` — разрыв соединения.



##### {{ certificate-manager-name }} {#certificate-manager}

* В команду `yc certificate-manager certificate content` добавлен параметр `--key-format` для выбора формата приватного ключа: `PKCS1` или `PKCS8`.

##### {{ compute-name }} {#compute}

* В команду `yc compute image create` добавлен параметр `--os-type` для указания типа операционной системы создаваемого образа: `linux` или `windows`.

##### {{ dns-name }} {#dns}

* Команды `yc dns zone add-records`, `yc dns zone update-records`, `yc dns zone delete-records` и `yc dns zone replace-records` теперь возвращают список выполненных изменений.

##### {{ iam-name }} {#iam}

* В группе команд `yc iam federation` исправлена ошибка, возникавшая при указании имени SAML-совместимой федерации как позиционного аргумента.



##### {{ iot-name }} {#iot}

* Команды `yc iot registry logs` и `yc iot device logs` теперь возвращают логи из {{ cloud-logging-name }}. В команды добавлены параметры:

  * `--levels` — для поиска записей с указанными уровнями логирования;
  * `--filter` — для фильтрации записей.

  Подробнее о возможных значениях новых параметров смотрите в разделе [{#T}](../logging/migration-to-monium.md).


##### Сервисы управляемых баз данных {#managed-db}

**{{ mkf-name }}**

* Добавлена поддержка {{ KF }} версий 3.0, 3.1 и 3.2.

**{{ mrd-full-name }}**

* Прекращена поддержка {{ RD }} версий 5.0 и 6.0.


##### {{ org-full-name }} {#organization}

* В команды из группы `yc organization-manager federation saml` добавлен параметр `--organization-id` для указания идентификатора организации. Исправлена ошибка, возникавшая в этих командах при указании имени SAML-совместимой федерации как позиционного аргумента.
* Добавлена группа команд `yc organization-manager group` для управления [группами пользователей](../organization/operations/manage-groups.md).


### Версия 0.94.0 (16.08.22) {#version0.94.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}


##### {{ cloud-logging-name }} {#cloud-logging}

* В команды `yc logging read` и `yc logging write` добавлен параметр `--stream-name`.


##### Сервисы управляемых баз данных {#managed-db}

**{{ mgp-name }}**

* Добавлена поддержка команд:

  * `yc managed-greenplum cluster update` — позволяет изменять настройки уже созданных кластеров.
  * `yc managed-greenplum cluster update-config` — позволяет изменять параметры конфигурации уже созданных кластеров.


**{{ mrd-full-name }}**

* В команды `yc managed-redis cluster create`, `yc managed-redis cluster restore`,
  `yc managed-redis hosts add`, `yc managed-redis hosts update`, `yc managed-redis shards add` добавлены параметры:

  * `--assign-public-ip=true|false` — привязывает или удаляет публичный IP-адрес хоста.
  * `--replica-priority=50` — выставляет приоритет реплики (только для нешардированного кластера).

**{{ mch-name }}**

* В команды `yc managed-clickhouse cluster create` и `yc managed-clickhouse cluster update` добавлены параметры:

  * `--cloud-storage-move-factor` — для указания доли свободного места на локальном диске, при котором начнется перенос данных на {{ objstorage-name }}.
  * `--cloud-storage-data-cache` — для разрешения использования локального кеша для {{ objstorage-name }}.
  * `--cloud-storage-data-cache-max-size` — для указания максимального объема локального кеша для {{ objstorage-name }}.

**{{ mkf-name }}**

* Добавлена группа команд `yc managed-kafka connector`, которая позволяет управлять коннекторами с помощью команд `get`, `list`, `delete`, `pause`, `resume`.
* Добавлена группа команд `yc managed-kafka connector-mirrormaker`, которая позволяет управлять коннекторами типа MirrorMaker с помощью команд `create` и `update`.
* В команды `yc managed-kafka cluster create` и `yc managed-kafka cluster update` добавлены параметры для задания и изменения конфигурационных настроек хостов-брокеров:
  - `message-max-bytes`
  - `replica-fetch-max-bytes`
  - `offsets-retention-minutes`
  - `ssl-cipher-suites`


##### {{ vpc-name }} {#vpc}

* Добавлена группа команд `yc vpc gateway` для управления шлюзами маршрутизации.
* В команды группы `yc vpc route-table` добавлена возможность указать шлюз в качестве назначения маршрута.


### Версия 0.93.0 (19.07.22) {#version0.93.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### Сервисы управляемых баз данных {#managed-db}

**{{ mch-name }}**

* В команде `yc managed-clickhouse cluster restore` следующие аргументы сделаны опциональными:

  * `--name`
  * `--description`
  * `--host`
  * `--user`

  Если эти параметры не были указаны, они будут взяты из исходного кластера.
  Хосты **{{ CH }}** и **{{ ZK }}** будут восстановлены с той же конфигурацией, что и в исходном кластере.
  Хосты **{{ CH }}** будут восстановлены только для тех шардов, чьи бэкапы указаны для восстановления.

**{{ mpg-name }}**

* Команды `yc managed-postgresql database create`, `yc managed-postgresql database list` и `yc managed-postgresql database get`.

  Добавлена поддержка шаблонов при создании базы с помощью `--template-db string`.

**{{ mmg-name }}**

* При создании нового кластера по умолчанию выбирается версия MongoDB 5.0.


##### {{ managed-k8s-name }} {#k8s}

* Команды `yc managed-kubernetes node-group create` и `yc managed-kubernetes node-group update`:

  * Добавлен параметр `--node-name`, позволяющий указать шаблон именования узлов в группе.

  * Добавлены параметры `--template-labels` и `--template-labels-from-files`, позволяющие указать [ресурсные метки {{ yandex-cloud }}](../resource-manager/concepts/labels.md) для ВМ — узлов группы (не путать с [метками узлов {{ k8s }}](../managed-kubernetes/concepts/labels.md#k8s-labels)).



##### {{ serverless-containers-name }} {#serverless-containers}

* В команду `yc serverless container revision deploy` добавлены параметры `--network-id` и `--network-name`, чтобы указывать сеть, которую будет использовать ревизия контейнера. Также в команду добавлен флаг `--subnets`, позволяющий получить детальный список подсетей.


### Версия 0.92.0 (05.07.22) {#version0.92.0}

#### Изменения в CLI {#cli}

* Исправлена ошибка запуска `yc` при передаче большого количества аргументов.

#### Изменения в сервисах {{ yandex-cloud }} {#services}


##### {{ certificate-manager-name }} {#certificate-manager}

* В команду `yc certificate-manager certificate create` добавлен флаг `--deletion-protection`, который включает защиту сертификата от удаления.

* В команду `yc certificate-manager certificate request` добавлен флаг `--deletion-protection`, который включает защиту сертификата от удаления.

* В команду `yc certificate-manager certificate update` добавлены флаги, которые включают и отключают защиту сертификата от удаления: `--deletion-protection` и `--no-deletion-protection`.


##### Сервисы управляемых баз данных {#managed-db}

**{{ mrd-full-name }}**

* В группу команд `yc managed-redis cluster` для `create`, `restore`, `update` добавлены флаги `--client-output-buffer-limit-normal` и `--client-output-buffer-limit-pubsub` (смотрите описание в redis.conf). 

**{{ mgp-name }}**

Добавлены команды первичной поддержки сервиса {{ mgp-name }}:
* Группа команд `yc managed-greenplum cluster` позволяет управлять кластерами.
* Группа команд `yc managed-greenplum hosts` позволяет управлять хостами.


**{{ mms-name }}**

* Добавлена команда `yc managed-sqlserver hosts update <HOST> --assign-public-ip=true|false`, которая привязывает или удаляет публичный IP-адрес хоста.


### Версия 0.91.0 (12.05.22){#version0.91.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}


##### {{ alb-name }} {#alb}

* В командах `yc alb lb add-location` и `yc alb lb target-states` исправлена ошибка при обработке параметра `--name`. Теперь параметр позволяет корректно искать балансировщик по имени.

##### {{ cloud-desktop-name }} {#cloud-desktop}

* Добавлена группа команд `yc cloud-desktop group`, которые позволяют управлять группами рабочих столов.
* Добавлена группа команд `yc cloud-desktop desktop`, которые позволяют управлять рабочими столами.

##### {{ sf-name }} {#functions}

* В команды `yc serverless function logs` и `yc serverless function version logs` добавлен параметр `--max-response-size`, который ограничивает размер получаемых логов.

##### {{ cloud-logging-name }} {#cloud-logging}

* В команду `yc logging read` добавлен параметр `--max-response-size`, который ограничивает размер получаемых логов.

##### {{ dns-name }} {#dns}

* Добавлена команда `yc dns bind-file migrate-to-terraform`, которая формирует из файла BIND спецификацию для {{ TF }} и печатает ее в стандартный вывод.

##### {{ serverless-containers-name }} {#serverless-containers}

* Добавлена команда `yc serverless containers rollback`, которая откатывает контейнер к указанной ревизии.

##### {{ ydb-name }} {#ydb}

* В группу команд `yc ydb database` добавлены команды `list-access-bindings`, `set-access-bindings`, `add-access-binding` и `remove-access-binding`, позволяющие устанавливать и просматривать список ролей для баз данных.
* В группу команд `yc ydb backup` добавлены команды `list-access-bindings`, `set-access-bindings`, `add-access-binding` и `remove-access-binding`, позволяющие устанавливать и просматривать список ролей для бэкапов баз данных.


##### Сервисы управляемых баз данных {#managed-db}

**{{ mes-name }}**

* Добавлены группа команд `yc managed-elasticsearch extension`, которые позволяют управлять пользовательскими расширениями для кластеров.

**{{ mmy-name }}**

* В команду `yc managed-mysql cluster create` добавлен параметр `--host-group-ids`, который задает список хостов для размещения кластера на выделенных серверах.
* В команду `yc managed-mysql cluster restore` добавлены:

  * Параметр `--host-group-ids`, который задает список хостов для размещения кластера на выделенных серверах.
  * Флаг `--deletion-protection`, позволяющий восстанавливать кластер сразу с включенной защитой от удаления.

**{{ mpg-name }}**

* В команду `yc managed-postgresql cluster create` добавлен параметр `--host-group-ids`, который задает список хостов для размещения кластера на выделенных серверах.
* В команду `yc managed-postgresql cluster restore` добавлены:

  * Параметр `--host-group-ids`, который задает список хостов для размещения кластера на выделенных серверах.
  * Флаг `--deletion-protection`, позволяющий восстанавливать кластер сразу с включенной защитой от удаления.


**{{ mms-name }}**

* В команды `yc managed-sqlserver create` и `yc managed-sqlserver update` добавлен параметр `--service-account-id` для назначения сервисного аккаунта хостам кластера {{ MS }}.
* Добавлены команды `yc managed-sqlserver database backup-export` и `yc managed-sqlserver database backup-import` для экспорта и импорта бэкапов баз данных в пользовательское хранилище.
* Добавлена команда `yc managed-sqlserver cluster start-failover` для ручного запуска смены мастера в кластере.


**{{ mkf-name }}**

* В команду `yc managed-kafka cluster update` добавлен флаг `--assign-public-ip` для управления публичным доступом к брокерам.

### Версия 0.90.0 (13.04.22) {#version0.90.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}


##### {{ dataproc-name }} {#dataproc}

* В команду `yc dataproc cluster create` добавлен параметр `--initialization-action` для указания скрипта инициализации кластера.

##### {{ compute-name }} {#compute}

* В команду `yc compute instance create` добавлен флаг `--attach-local-disk` для создания инстанса с подключенным к нему локальным диском.

##### {{ alb-name }} {#alb}

* В команды `yc alb backend-group add-stream-backend` и `yc alb backend-group update-stream-backend` добавлен флаг `--enable-proxy-protocol` для включения proxy-протокол для бэкенда.

##### {{ dns-name }} {#dns}

* В команду `yc dns zone update` добавлен флаг `--clear-network-ids` для удаления списка виртуальных сетей, из которых видны записи внутренней DNS-зоны.


##### Сервисы управляемых баз данных {#managed-db}

**{{ mch-name }}**

* В команду `yc managed-clickhouse cluster restore` добавлен параметр `--folder-id` для указания каталога, в котором будет создан восстановленный кластер.

* В команду `yc managed-clickhouse cluster update` добавлен флаг:


  * `--yandexquery-access` — для разрешения доступа к кластеру из сервиса {{ yq-full-name }}.


**{{ mmy-name }}**


* В команду `yc managed-mysql cluster update` добавлен параметр `--performance-diagnostics`, позволяющий управлять настройками сервиса диагностики производительности.


### Версия 0.89.0 (23.03.22) {#version0.89.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}


##### {{ compute-name }} {#compute}

* Добавлена команда `yc compute filesystem resize` для изменения размера файлового хранилища.
* В команду `yc compute instance update` добавлен флаг `--preemptible`, позволяющий сделать обычную ВМ прерываемой и наоборот.

##### {{ sf-name }} {#functions}

* Команды `yc serverless function logs` и `yc serverless function version logs` теперь возвращают логи из {{ cloud-logging-name }}. В команды добавлены параметры:

  * `--levels` для поиска записей с указанными уровнями логирования;
  * `--filter` для фильтрации записей.

  Подробнее о возможных значениях новых параметров смотрите в разделе [{#T}](../logging/migration-to-monium.md).


##### Сервисы управляемых баз данных {#managed-db}

**{{ mrd-full-name }}**

* Параметр `--persistence-mode`, который позволяет выбрать режим персистентности кластера {{ RD }}, добавлен в команды:

  * `yc managed-redis cluster create`;
  * `yc managed-redis cluster restore`;
  * `yc managed-redis cluster update`.
  
  В последнюю команду также добавлен флаг `--force`, обязательный при отключении персистентности кластера.

**{{ mch-name }}**

* Добавлена команда `yc managed-clickhouse hosts update` для редактирования хостов кластера {{ CH }}. У команды есть параметр `--assign-public-ip` для управления публичным доступом к хосту: `true` — хост доступен по публичному IP-адресу, `false` — публичный доступ отключен.
* В команду `yc managed-clickhouse cluster create` добавлены флаги `--datatransfer-access` и `--yandexquery-access` для управления доступом к хостам кластера из сервисов {{ data-transfer-name }} и {{ yq-full-name }}, соответственно.
* В команде `yc managed-clickhouse cluster restore` параметр `--backup-id` теперь принимает список значений для восстановления шардированного кластера.

**{{ mmy-name }}**

* В вывод команды `yc managed-mysql hosts list` добавлена колонка `PRIORITY`.
* В команду `yc managed-mysql hosts update` добавлен параметр `--priority` для изменения приоритета хоста при переключении мастера.

### Версия 0.88.0 (16.02.22) {#version0.88.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### {{ data-transfer-name }}

* Добавлена команда `list` для `endpoint` и `transfer`:

  * `yc datatransfer endpoint list`;
  * `yc datatransfer transfer list`;

* Добавлены команды для обновления `endpoint` и `transfer`:

  * `yc datatransfer endpoint update postgres-source`;
  * `yc datatransfer endpoint update postgres-target`;
  * `yc datatransfer endpoint update mysql-source`;
  * `yc datatransfer endpoint update mysql-target`;
  * `yc datatransfer transfer update`;


##### {{ cdn-name }} {#cdn}

* Добавлена возможность делать полную очистку кеша ресурса: `yc cdn cache purge --all`.
* Исправлено создание ресурса, когда источник — бакет или балансер.

##### {{ api-gw-name }} {#api-gw}

* В команды `yc serverless api-gateway create` и `yc serverless api-gateway update` добавлены параметры `--network-id` и `--network-name` для указания сети API-шлюза, а также параметры `--subnet-id` и `--subnet-name` для детального списка подсетей.

##### {{ compute-name }} {#compute}

* Добавлены команды `yc compute disk move` и `yc compute instance move` для перемещения дисков и инстансов между каталогами.

##### Сервисы управляемых баз данных {#managed-db}

**{{ mms-name }}**

* В команды `yc managed-sqlserver update`, `yc managed-sqlserver start` добавлен флаг `confirm-payment` для подтверждения согласия с лицензионными платежами.


### Версия 0.87.0 (18.01.22) {#version0.87.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}


##### {{ dataproc-name }} {#dataproc}

* Добавлена команда `yc dataproc job cancel <JOB-ID>|<JOB-NAME>`.

  Теперь можно отменить выполнение незавершенного задания.


##### Сервисы управляемых баз данных {#managed-db}

**{{ mes-name }}**

* В информацию о кластере добавлена информация о текущем окне обслуживания и запланированной операции обслуживания.
* В команду `yc managed-elasticsearch cluster update` добавлены параметры `--maintenance-window-anytime` и `--maintenance-window-weekly` для указания параметров окна обслуживания.
* Добавлена команда `yc managed-elasticsearch cluster reschedule-maintenance` для управления запланированной задачей по обслуживанию кластера.
* Добавлена команда `yc managed-elasticsearch cluster backup` для снятия снапшота с кластера.
* Добавлена команда `yc managed-elasticsearch cluster restore` для восстановления кластера из бэкапа.
* Добавлена команда `yc managed-elasticsearch cluster list-backups` для просмотра бэкапов данного кластера.
* Добавлена команда `yc managed-elasticsearch backup list` для просмотра бэкапов всех кластеров в каталоге.
* Добавлена команда `yc managed-elasticsearch backup get` для просмотра информации о конкретном бэкапе.
* В команды `yc managed-sqlserver cluster create` и `yc managed-sqlserver cluster restore` добавлен параметр `--host-group-ids`, который задает список хостов для размещения кластера на выделенных серверах.
* В команду `yc managed-sqlserver cluster restore` добавлен флаг `--deletion-protection`, который позволяет установить защиту от случайного удаления кластера.

### Версия 0.86.0 (15.12.21) {#version0.86.0}


#### Изменения в CLI {#cli}

* Добавлена возможность передачи [IAM-токена](../iam/concepts/authorization/iam-token.md) через переменную окружения `YC_IAM_TOKEN`.


#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### Сервисы управляемых баз данных {#managed-db}

**{{ mkf-name }}**

* В команду `yc managed-kafka cluster update` добавлен параметр `--maintenance-window`, позволяющий задать параметры окна обслуживания.
* Добавлена команда `yc managed-kafka cluster reschedule-maintenance`, позволяющая изменить время запуска запланированной задачи по обслуживанию кластера.


##### {{ alb-name }} {#alb}

* В команды `yc application-load-balancer target-group {add,update,remove}-targets` для параметра `--target` добавлен ключ `private-ip-address`, который позволяет не указывать идентификаторы подсетей для адресов из приватных диапазонов.
* Добавлены команды для управления TCP-обработчиками L7-балансировщиков:
  * `yc alb load-balancer add-stream-listener`
  * `yc alb load-balancer update-stream-listener`
  * `yc alb load-balancer add-stream-sni`
  * `yc alb load-balancer update-stream-sni`
* Добавлены синонимы (алиасы) команд для управления обработчиками L7-балансировщиков:
  * `yc alb load-balancer add-listener` — `add-http-listener`
  * `yc alb load-balancer update-listener` — `update-http-listener`
  * `yc alb load-balancer add-sni` — `add-http-sni`
  * `yc alb load-balancer update-sni` — `update-http-sni`
  * `yc alb load-balancer remove-listener` — `remove-http-listener`, `remove-stream-listener`
  * `yc alb load-balancer remove-sni` — `remove-http-sni`, `remove-stream-sni`

##### {{ cdn-name }} {#cdn}

* Добавлены команды для управления ресурсами {{ cdn-name }}:
  * `yc cdn resource create`
  * `yc cdn resource update`

##### {{ cloud-logging-name }} {#cloud-logging}

* В команды `yc logging group {create,update}` добавлен параметр `--data-stream` для поддержки {{ yds-full-name }}.

##### {{ vpc-name }} {#vpc}

* Добавлены команды `yc vpc subnet add-range` и `remove-range` для добавления или удаления диапазонов адресов в подсетях.

##### {{ ydb-name }} {#ydb}

* В команду `yc ydb database create` добавлен параметр `--labels` — он задает набор меток для БД.
* В команду `yc ydb database update` добавлен параметр `--labels` — он меняет весь набор меток для БД.
* Добавлены команды для управления метками `yc ydb database add-labels` и `yc ydb database remove-labels`.


### Версия 0.85.0 (29.11.21) {#version0.85.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### Сервисы управляемых баз данных {#managed-db}

**{{ mkf-name }}**

* Команда `yc managed-kafka cluster update`.

  Добавлен флаг `--version`, позволяющий обновить версию кластера {{ KF }}.


##### {{ managed-k8s-name }} {#k8s}

* Команда `yc k8s cluster update`.

  Добавлен параметр `--node-ipv4-mask-size` — он измеряет размер `CIDR`, выделяемый на каждый узел кластера.

##### {{ alb-name }} {#alb}

* Добавлены команды для работы с Stream бэкендами:
  * Добавление Stream бэкенда: `yc application-load-balancer backend-group add-stream-backend`.
  * Изменение Stream бэкенда: `yc application-load-balancer backend-group update-stream-backend`.
  * Удаление Stream бэкенда: `yc application-load-balancer backend-group delete-stream-backend`.

##### {{ resmgr-name }} {#resmgr}

* Добавлена команда `yc resource-manager folder delete`, которая позволяет удалить каталог.


#### Изменения в CLI {#cli}

Исправлена ошибка в команде `yc init`. Теперь при проверке доступности endpoints не игнорируются настройки proxy.

### Версия 0.84.0 (16.11.21) {#version0.84.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}


##### {{ cdn-name }} {#cdn}

* Добавлена команда `yc cdn resource` для управления ресурсами {{ cdn-name }} (get, list, delete, get-provider-cname).


##### Сервисы управляемых баз данных {#managed-db}

**{{ mkf-name }}**

* Добавлена команда `yc managed-kafka cluster move`.

**{{ mmg-name }}**

* Добавлена поддержка создания кластера с версией {{ MG }} 5.0.
* Добавлена команда `{{ yc-mdb-mg }} hosts restart` для перезагрузки указанных хостов.

**{{ mmy-name }}**

* В вывод команды `yc managed-mysql hosts list` добавлена колонка `BACKUP PRIORITY`.

**{{ mch-name }}**

В команды `yc managed-clickhouse cluster create` и `yc managed-clickhouse cluster restore` добавлены новые флаги:
* `--embedded-keeper` — позволяет создать кластер, используя {{ CH }} вместо {{ ZK }}.


##### {{ dataproc-name }} {#dataproc}

* Команда `yc dataproc cluster create`, флаг `--subcluster`.

  Добавлен параметр `assign-public-ip`, позволяющий выделить публичные IP-адреса для всех хостов подкластера.


### Версия 0.83.0 (26.10.21) {#version0.83.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}


##### {{ cdn-name }} {#cdn}

* Добавлены группы команд для поддержки сервиса {{ cdn-full-name }}, который позволяет организовать доставку контента до конечных потребителей с помощью сети распространения контента (Content Delivery Network, CDN):
  * `yc cdn origin` — для управления источниками.
  * `yc cdn origin-group` — для управления группами источников.
  * `yc cdn provider` — для подключения к провайдеру CDN.
  * `yc cdn cache` — для управления кешированием контента CDN-ресурсов.

##### {{ alb-name }} {#alb}

* Добавлены команды `yc application-load-balancer load-balancer start` и `yc application-load-balancer load-balancer stop` для запуска и остановки L7-балансировщика.

##### {{ ydb-name }} {#ydb}

* Добавлены команды `yc ydb database start` и `yc ydb database stop` для запуска и остановки БД.


##### Сервисы управляемых баз данных {#managed-db}

**{{ mrd-full-name }}**

* В команду `yc managed-redis cluster start-failover` добавлен параметр `--hostnames` для указания хостов кластера (в том числе шардированного), с которых нужно переключить мастер.

**{{ mkf-name }}**

* Добавлена команда `yc managed-kafka cluster list-logs` для получения лога кластера.

**{{ mmy-name }}**

* В команду `yc managed-mysql hosts update` добавлены параметры:
  * `--assign-public-ip` для управления публичным доступом к хосту: `true` — хост доступен по публичному IP-адресу, `false` — публичный доступ отключен.
  * `--backup-priority` для изменения приоритета хоста при создании резервных копий кластера.

**{{ mpg-name }}**

* В команду `yc managed-postgresql hosts update` добавлен параметр `--assign-public-ip` для управления публичным доступом к хосту: `true` — хост доступен по публичному IP-адресу, `false` — публичный доступ отключен.

### Версия 0.82.0 (23.09.21) {#version0.82.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}


##### {{ compute-name }} {#compute}

* Добавлен флаг `--pooled` в команду `yc compute image create` для создания образа, оптимизированного для развертывания.
* Добавлена группа команд `yc compute filesystem` для управления файловыми хранилищами.
* Добавлены новые команды для подключения и отключения файловых хранилищ от ВМ: `yc compute instance attach-filesystem` и `yc compute instance detach-filesystem`.
* Добавлен параметр `--attach-filesystem` в команду `yc compute instance create` для создания ВМ с подключенным файловым хранилищем.

##### {{ managed-k8s-name }} {#k8s}

* Добавлен параметр `--node-labels` в команду `yc k8s node-group update` — он меняет весь набор меток для узлов группы.
* Добавлена команда `yc k8s node-group add-node-labels` для добавления меток к узлам группы.
* Добавлена команда `yc k8s node-group remove-node-labels` для удаления меток для узлов группы.

##### {{ sf-name }} {#serverless-functions}

* Добавлена команда `yc serverless trigger create yds` для создания триггеров для {{ yds-name }}.

##### {{ serverless-containers-name }} {#serverless-containers}

* Добавлена группа команд `yc serverless containers` для поддержки сервиса {{ serverless-containers-full-name }} — он позволяет запускать контейнеры без необходимости работы с {{ k8s }} или разворачивания ВМ.

##### {{ vpc-name }} {#vpc}

* Добавлена команда `yc vpc network list-route-tables` для списка таблиц роутинга в сети.
* Добавлена команда `yc vpc network list-security-groups` для списка групп безопасности в сети.

#### {{ dataproc-name }} {#dataproc}

* Добавлен параметр `--log-group-id` в команды `yc dataproc cluster create` и `yc dataproc cluster update` для привязки лог-группы {{ cloud-logging-name }} к кластеру. Чтобы остановить отправку логов кластера в {{ cloud-logging-name }}, укажите пустое значение в качестве идентификатора лог-группы: `--log-group-id=""`.

##### {{ ydb-name }} {#ydb}

* Добавлены параметры для управления лимитами БД в режиме Serverless в команды `yc ydb database create` и `yc ydb database update`:
  * `--sls-storage-size`
  * `--sls-throttling-rcu`
  * `--sls-enable-throttling-rcu`
  * `--sls-provisioned-rcu`


##### {{ mrd-full-name }}

* Значение параметра `--redis-version` по умолчанию в команде `yc managed-redis cluster create` изменено на 6.2.

##### {{ mmy-name }}

* Добавлено отображение настройки `replication source` в команду `yc managed-mysql hosts list`.

##### {{ mpg-name }}

* Добавлено отображение настройки `replication source` в команду `yc managed-postgresql hosts list`.

##### {{ data-transfer-name }}

* Добавлены группы команд `yc datatransfer endpoint` и `yc datatransfer transfer` для управления эндпоинтами и трансферами сервиса {{ data-transfer-full-name }}.

### Версия 0.81.0 (06.09.21) {#version0.81.0}

#### Изменения в CLI {#cli}

* Добавлено описание параметров и команд в автодополнении по умолчанию.
* Команда `yc completion <SHELL>`.

  Добавлен флаг `--without-desc` для отключения описания в автодополнении.
* Поддержано автодополнение параметров: `folder-id`, `folder-name`, `cloud-id`, `format`, `profile`.

#### Изменения в сервисах {{ yandex-cloud }} {#services}


##### {{ sf-name }} {#serverless-functions}

* Добавлена команда `yc serverless trigger create billing-budget` для создания триггеров на события от сервиса {{ billing-name }}.
* Добавлены команды для управления подключениями к управляемым БД:
  * `yc serverless mdbproxy update clickhouse`
  * `yc serverless mdbproxy create clickhouse`

##### {{ cloud-logging-name }} {#logging}

* Исключена суб-команда `get-default` из `logging group`.


### Версия 0.80.0 (19.08.21) {#version0.80.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}


##### {{ ig-name }} {#instance-groups}

* Добавлены новые параметры для команды обновления группы ВМ (`yc compute instance-group update`):
  * `--new-name`
  * `--description`
  * `--labels`
  * `--variables`
  * `--service-account-name`
  * `--service-account-id`
  * `--scale-policy-fixed-scale-size`
  * `--scale-policy-auto-scale-min-zone-size`
  * `--scale-policy-auto-scale-max-size`
  * `--template-name`
  * `--template-description`
  * `--template-labels`
  * `--template-metadata`
  * `--template-metadata-files`
  * `--template-memory`
  * `--template-cores`
  * `--template-core-fraction`
  * `--template-gpus`
  * `--template-platform`
  * `--template-placement-group`
  * `--template-service-account`

##### {{ sf-name }} {#serverless-functions}

* Добавлена команда `yc serverless trigger create logging` для создания триггеров на {{ cloud-logging-name }}.

##### {{ alb-name }} {#alb}

* Добавлены команды для работы с gRPC-маршрутами:
  * `yc application-load-balancer virtual-host append-grpc-route`
  * `yc application-load-balancer virtual-host prepend-grpc-route`
  * `yc application-load-balancer virtual-host insert-grpc-route`
  * `yc application-load-balancer virtual-host remove-grpc-route`
  * `yc application-load-balancer virtual-host update-grpc-route`
* Добавлена команда `yc application-load-balancer virtual-host update-http-route` для обновления HTTP-маршрутов.


##### Сервисы управляемых баз данных {#managed-db}

**{{ mch-name }}, {{ mes-name }}, {{ mkf-name }}, {{ mmg-name }}, {{ mmy-name }}, {{ mpg-name }}, {{ mrd-full-name }}, {{ mms-name }}**

* Команды `yc <имя сервиса управляемой БД> cluster create`, `yc <имя сервиса управляемой БД> cluster update`.

  Флаг `--deletion-protection` позволяет установить защиту от случайного удаления кластера. Для снятия защиты от удаления укажите `--deletion-protection=false`.

**{{ mmg-name }}**

* Добавлена команда `{{ yc-mdb-mg }} hosts stepdown`.

  Команда переключает выбранный мастер в режим реплики, мастером в этом случае станет доступная реплика.
* Команды `{{ yc-mdb-mg }} cluster get` и `{{ yc-mdb-mg }} cluster update`.

  Добавлено поле `backup-retain-period-days`, показывающее сколько дней хранятся автоматические резервные копии.

**{{ mrd-full-name }}**

* Добавлена поддержка {{ RD }} версии 6.2.

**{{ mmy-name }}**

* Команда `yc managed-mysql hosts update`.

  Добавлена команда`yc managed-mysql hosts update HOST --replication-source HOST` для указания источника репликации каскадной реплики.


**{{ mms-name }}**

* Добавлена команда `yc managed-sqlserver database restore`.

  Команда позволяет восстановить заданную БД на существующем кластере из резервной копии. Возможно восстановление под другим именем.


**{{ mkf-name }}**

* Добавлена поддержка {{ KF }} 2.8.


##### {{ dataproc-name }} {#dataproc}

* Команды `yc dataproc cluster create`, `yc dataproc cluster update`.

  Флаг `--deletion-protection` позволяет установить/убирать для кластера защиту от случайного удаления.

  Для снятия защиты от удаления укажите `--deletion-protection=false`.

##### {{ resmgr-name }} {#resmgr}

* Команда `yc resource-manager cloud list`.

  Добавлено отображение организации облака.

##### {{ org-full-name }} {#organization}

Появилась поддержка сервиса {{ org-full-name }}.

{{ org-full-name }} — это решение для корпоративных клиентов, с помощью которого можно подключить к вашей организации сервисы {{ yandex-cloud }} и управлять доступом сотрудников к этим сервисам.

Сервис {{ org-full-name }} находится на стадии [Preview](../overview/concepts/launch-stages.md). Подробнее про сервис читайте в [документации](../organization/).

##### {{ sf-name }} {#serverless-functions}

* Команда `yc serverless trigger create`.

  Параметры `--invoke-container-name`, `--invoke-container-id` и `--invoke-container-path` позволяют указать для триггера контейнер {{ serverless-containers-name }}.


### Версия 0.79.0 (13.07.21) {#version0.79.0}

#### Изменения в сервисах {{ yandex-cloud }}


#### {{ cloud-logging-name }} {#logging}

Добавлена поддержка сервиса {{ cloud-logging-full-name }}.

{{ cloud-logging-name }} — сервис для чтения и записи логов сервисов и пользовательских приложений.

Сервис {{ cloud-logging-name }} находится на стадии [Preview](../overview/concepts/launch-stages.md). Подробнее о сервисе читайте в [документации](../logging/migration-to-monium.md).

#### {{ sf-name }} {#serverless-functions}

* Добавлена команда `yc serverless function set-scaling-policy` для задания настроек масштабирования функции.
* Добавлена команда `yc serverless function list-scaling-policies` для просмотра настроек масштабирования функции.
* Добавлена команда `yc serverless function remove-scaling-policy` для удаления настроек масштабирования функции.
* Команда `yc serverless function version create`.

  Исправлена обработка директорий для параметра `--source-path` на Windows.


#### Сервисы управляемых баз данных {#managed-db}

**{{ mch-name }}**

* Команда `yc managed-clickhouse cluster update`.

  Добавлен параметр `--cloud-storage` для включения хранения данных в {{ objstorage-name }}.

### Версия 0.78.0 (29.06.21) {#version0.78.0}



#### {{ managed-k8s-name }} {#k8s}

* Команды `yc managed-kubernetes node-group create` и `yc managed-kubernetes node-group update`.

  Добавлен параметр `--network-acceleration-type`, который позволяет указать для группы узлов тип сети: стандартная или программно ускоренная.

* Команда `yc managed-kubernetes cluster create`.

  Добавлен флаг `--cilium` для создания кластера, который поддерживает туннельный режим и использует Cilium CNI.

#### {{ dataproc-name }} {#dataproc}

* Команда `yc dataproc job create-<JOB-TYPE>`.

  Теперь после запуска задания в терминале отображается лог его выполнения.


### Версия 0.77.0 (07.06.21) {#version0.77.0}


**{{ compute-name }}**

* Команда `yc compute instance`.

  В `network_interface` добавлены ключи `dns-record-spec` и `ipv6-dns-record-spec`.

**{{ api-gw-name }}**

* Добавлена команда `yc serverless api-gateway add-domain` для привязывания домена к API-шлюзу.
* Добавлена команда `yc serverless api-gateway remove-domain` для отсоединения домена от API-шлюза.


#### Сервисы управляемых баз данных {#managed-db}

**{{ mes-name }}**

* Команда `yc managed-elasticsearch cluster list-logs`.

  Добавлен параметр `--service-type` для получения логов Kibana.

* Команды `yc managed-elasticsearch cluster create` и `yc managed-elasticsearch cluster update`.

  Добавлен параметр `--service-account`.

**{{ mkf-name }}**

* Команды `yc managed-kafka cluster create` и `yc managed-kafka cluster update`.

  Добавлены параметры `--num-partitions` и `--default-replication-factor` для задания и изменения конфигурационных настроек брокеров {{ KF }}.

**{{ mrd-full-name }}**

* Команды `yc managed-redis cluster create\update`.

  Добавлены параметры `--slowlog-log-slower-than`, `--slowlog-max-len`, `--databases` и `--notify-keyspace-events` (смотрите описание в redis.conf).

### Версия 0.76.0 (19.05.21) {#version0.76.0}

**{{ mpg-name }}**

* Команда `yc managed-postgresql cluster update`.

  Добавлен флаг `--serverless-access` для доступа к хостам кластера {{ mpg-full-name }} из функции {{ sf-full-name }}.


**{{ vpc-name }}**

* Добавлена команда `yc vpc address move` для перемещения адреса между каталогами облака.

**{{ compute-name }}**

* Команда `yc compute instance-group`.

  В вывод групп добавлено отображение статуса группы.


### Версия 0.75.0 (13.04.21) {#version0.75.0}

#### Изменения в сервисах {{ yandex-cloud }}


#### {{ compute-name }} {#compute}

* Команда `yc compute create-with-container`.

  Добавлен параметр `--gpus`, который позволяет создать {{ coi }} с [GPU](../glossary/gpu.md).


#### Сервисы управляемых баз данных {#managed-db}

**{{ mrd-full-name }}**

* Команда `yc managed-redis cluster create`.

  Добавлен параметр `--disk-type-id [local-ssd|network-ssd]`, который позволяет выбрать тип диска.

**{{ mmy-name }}**

* Команда `yc managed-mysql cluster list-logs`.

  Теперь логи по умолчанию выводятся в необработанном формате (as is). Чтобы включить старый формат логов, используйте параметр `--format=yaml`.

**{{ mes-name }}**

* Команды `yc managed-elasticsearch cluster create` и `yc managed-elasticsearch cluster update`.

  Добавлены флаги управления паролем администратора кластера (пользователь `admin`):
  * `--admin-password`, который позволяет вручную задать пароль;
  * `--generate-admin-password`, который позволяет автоматически сгенерировать пароль;
  * `--read-admin-password`, который позволяет задать пароль из файла.
* Удалены команды `yc managed-elasticsearch user`. Управление пользователями теперь доступно нативными средствами {{ ES }} через пользователя `admin`.
* Команда `yc managed-elasticsearch create`.

  Добавлен параметр `--edition [basic|gold|platinum]`, который позволяет указать редакцию {{ ES }} при создании кластера.

**{{ mkf-name }}**

* Команда `yc managed-kafka cluster create`.

  Добавлен параметр `--host-group-ids`, контролирующий размещение кластера на выделенных серверах.


#### {{ dataproc-name }} {#dataproc}

* Команда `yc dataproc cluster create`.

  Добавлен параметр `--host-group-ids`, контролирующий размещение кластера на выделенных серверах.


### Версия 0.74.0 (29.03.21) {#version0.74.0}

* Добавлена поддержка платформ macOS/arm64 (Apple Silicon M1) и linux/arm64.


#### Изменения в сервисах {{ yandex-cloud }}

#### {{ dataproc-name }} {#dataproc}

* Команды `yc dataproc cluster create` и `yc dataproc cluster update`.

  Добавлен параметр `--security-group-ids`, который позволяет установить набор групп безопасности для кластера.


### Версия 0.73.0 (17.03.21) {#version0.73.0}

#### Изменения в сервисах {{ yandex-cloud }}


#### {{ container-registry-name }} {#container-registry}

Добавлены команды управления разрешенными IP-адресами для загрузки и скачивания Docker-образов:
* `yc container registry add-ip-permissions` добавляет IP-адреса.
* `yc container registry list-ip-permissions` позволяет посмотреть IP-адреса.
* `yc container registry set-ip-permissions` устанавливает IP-адреса.
* `yc container registry remove-ip-permissions` удаляет IP-адреса.

#### {{ sf-name }} {#cloud-functions}

* Команда `yc serverless function version create`.

  Добавлены значения по умолчанию для параметров:
  * `--execution-timeout` – три секунды;
  * `--memory` – 128 МБ.
* Команда `yc serverless function version create`.

  Добавлен параметр `--add-service-account` для указания дополнительных сервисных аккаунтов для версии.

#### {{ cloud-logs-name }} {#logs}

* Добавлена команда `yc logs`.


#### Сервисы управляемых баз данных {#managed-db}

**{{ mkf-name }}**

* Команда `yc managed-kafka cluster create`.

  Для параметров `--disk-size`, `--disk-type`, `--resource-preset`, `--zookeeper-disk-size`, `--zookeeper-disk-type` и `--zookeeper-resource-preset` теперь не указываются значения по умолчанию. Если значения не указаны, будут применяться значения по умолчанию, заданные на сервере.
* Команда `yc managed-kafka cluster create`.

  Добавлен флаг `--unmanaged-topics`, позволяющий включить управление топиками {{ KF }} через AdminAPI.

  Добавлен флаг `--auto-create-topics-enable`, позволяющий включить автоматическое создание топиков {{ KF }}.

* Команда `yc managed-kafka user create`.

  Добавлена роль `admin`, позволяющая включить управление топиками кластера {{ KF }} через AdminAPI.

**{{ mrd-full-name }}**

* Команда `yc managed-redis cluster create`.

  Добавлен флаг `--enable-tls`, который позволяет включить TLS при создании кластера {{ RD }}.

* Команда `yc managed-redis cluster restore`.

  Добавлен флаг `--enable-tls`, который позволяет включить TLS при создании кластера {{ RD }} из резервной копии.

### Версия 0.72.0 (11.02.21)



#### Изменения в сервисах {{ yandex-cloud }}

#### {{ alb-name }} {#alb}

Добавлена первичная поддержка сервиса {{ alb-full-name }}:
* Команды группы `yc alb backend-group` позволяют управлять группой бэкендов.
* Команды группы `yc alb http-router` позволяют управлять HTTP-роутерами.
* Команды группы `yc alb load-balancer` позволяют управлять L7-балансировщик.
* Команды группы `yc alb target-group` позволяют управлять целевыми группами.
* Команды группы `yc alb virtual-host` позволяют управлять виртуальными хостами.

#### {{ compute-name }} {#compute}

* Команды `yc compute instance|disk|image list` теперь возвращают более 1000 элементов.


### Версия 0.71.0 (03.02.21) {#version0.71.0}

#### Изменения в сервисах {{ yandex-cloud }}


#### {{ managed-k8s-name }} {#k8s}

* Команда `yc managed-kubernetes node-group create`.

  Добавлен параметр `--placement-group`, позволяющий указать `placement policy group` для группы узлов при создании.


#### Сервисы управляемых баз данных {#managed-db}

**{{ mpg-name }}**

* Команды `yc managed-postgresql cluster create`, `yc managed-postgresql cluster update` и `yc managed-postgresql cluster restore`.

  Для параметра `--postgresql-version string` добавлено значение `13` для создания кластера {{ PG }} версии 13.

**{{ mmy-name }}**

* Команда `yc managed-mysql cluster update`.

  Добавлен флаг `--mysql-version`, позволяющий обновить версию {{ MY }}-сервера.

**{{ mes-name }}**

* Добавлены команды `yc managed-elasticsearch hosts create` и `yc managed-elasticsearch hosts delete` для добавления и удаления хостов.


**{{ mms-name }}**

Добавлена первичная поддержка сервиса {{ mms-full-name }}:
* Команды группы `yc managed-sqlserver cluster` позволяют управлять кластерами.
* Команды группы `yc managed-sqlserver database` позволяют управлять БД.
* Команды группы `yc managed-sqlserver user` позволяют управлять пользователями.


**{{ mch-name }}**

* Команды `yc managed-clickhouse host add` и `yc managed-clickhouse shards add`.

  Добавлен флаг `--copy-schema`, который позволяет скопировать схему с других хостов {{ CH }}.

### Версия 0.70.0 (22.12.20) {#version0.70.0}


#### Изменения в CLI {#cli}

**Улучшено**

* Команда `yc container registry configure-docker`.

  Добавлен флаг `--disable`, позволяющий отключить интеграцию с Docker credential helper.


#### Изменения в сервисах {{ yandex-cloud }}


#### {{ iam-name }} {#iam}

Добавлена команда `yc iam federation list-user-accounts` для листинга пользователей федерации.


#### Сервисы управляемых баз данных {#managed-db}

**{{ mmy-name }}, {{ mpg-name }}, {{ mch-name }}, {{ mrd-full-name }}, {{ mmg-name }}, {{ mkf-name }}**

* Команды `yc <имя сервиса управляемой БД> cluster create`, `yc <имя сервиса управляемой БД> cluster update` и `yc <имя сервиса управляемой БД> cluster restore`.

  Параметр `--security-group-ids` позволяет установить для кластера набор групп безопасности.

**{{ mkf-name }}**

* Команды `yc managed-kafka cluster create` и `yc managed-kafka cluster update`.

  Добавлены параметры для задания и изменения конфигурационных настроек {{ KF }} брокеров: `--compression-type`, `--log-flush-interval-messages`, `--log-flush-interval-ms`, `--log-flush-scheduler-interval-ms`, `--log-retention-bytes`, `--log-retention-hours`, `--log-retention-minutes`, `--log-retention-ms`, `--log-segment-bytes`, `--log-preallocate`.
* Команды `yc managed-kafka topic create` и `yc managed-kafka topic update`.

  Добавлены параметры для задания и изменения настроек топика: `--cleanup-policy`, `--compression-type`, `--delete-retention-ms`, `--file-delete-delay-ms`, `--flush-messages`, `--flush-ms`, `--min-compaction-lag-ms`, `--retention-bytes`, `--retention-ms`, `--max-message-bytes`, `--min-insync-replicas`, `--segment-bytes`, `--preallocate`.

**{{ mes-name }}**

Добавлена первичная поддержка сервиса {{ mes-name }}:
* Команды группы `yc managed-elasticsearch cluster` позволяют управлять кластерами.
* Команды группы `yc managed-elasticsearch user` позволяют управлять пользователями.

### Версия 0.69.0 (02.12.20) {#version0.69.0}

#### Изменения в сервисах {{ yandex-cloud }}


#### {{ managed-k8s-name }} {#k8s}

* Исправлен парсинг флага `ipv6-address` для сетевой спецификации групп узлов.


#### Сервисы управляемых баз данных {#managed-db}

**{{ mkf-name }}**

Добавлена первичная поддержка сервиса {{ mkf-name }}:
* Команды группы `yc managed-kafka cluster` позволяют управлять кластерами.
* Команды группы `yc managed-kafka topic` позволяют управлять топиками.
* Команды группы `yc managed-kafka user` позволяют управлять пользователями.

**{{ mmy-name }}**

* Команда `yc managed-mysql user grant-permission`.

  Параметр `--permissions` поддерживает привилегию `REFERENCES`.

**{{ mmy-name }}, {{ mpg-name }}**

* Команда `yc <имя сервиса управляемой БД> cluster update`.

  Добавлен флаг `--websql-access` для управления доступом из [консоли управления]({{ link-console-main }}).

### Версия 0.68.0 (03.11.20) {#version0.68.0}

#### Изменения в сервисах {{ yandex-cloud }}


#### {{ compute-name }} {#compute}

* Добавлена возможность указать размер блока для дисков при создании ВМ.

#### {{ kms-name }} {#kms}

* Команда `yc kms symmetric-key create`.

  Добавлен флаг `--deletion-protection` для включения защиты ключа от удаления.
* Команда `yc kms symmetric-key update`.

  Добавлены флаги для включения и выключения защиты ключа от удаления: `--deletion-protection` и `--no-deletion-protection`.


#### Сервисы управляемых баз данных {#managed-db}

**{{ mch-name }}**

* Команды `yc managed-clickhouse cluster create`, `yc managed-clickhouse cluster restore` и `yc managed-clickhouse cluster update`.

  Добавлены флаги:
  * `--admin-password`, `--generate-admin-password` и `--read-admin-password` — устанавливает пароль пользователя `admin`, который используется при включенном управлении пользователями через SQL.
  * `--enable-sql-database-management` — включает управление БД через SQL.
  * `--enable-sql-user-management` — включает управление пользователями и правами доступа через SQL.

**{{ mmy-name }}**

* Команда `yc managed-mysql user grant-permission`.

  Добавлен параметр `--permissions`, который поддерживает привилегии `ALL_PRIVILEGES` (синоним для `ALL`).


#### {{ managed-k8s-name }} {#k8s}

* Команда `yc managed-kubernetes cluster create`.

  Добавлены флаги `--cluster-ipv6-range`, `--dual-stack` и `--service-ipv6-range`, которые позволяют создавать кластеры {{ k8s }} с параллельным использованием IPv4 и IPv6.
* Команды `yc managed-kubernetes cluster create` и `yc managed-kubernetes cluster update`.

  Добавлен параметр `--security-group-ids`, который устанавливает для кластера группу безопасности.
* Команды `yc managed-kubernetes node-group create` и `yc managed-kubernetes node-group update`.

  Добавлен параметр `--network-interface`, который позволяет более детально задавать сетевые спецификации для узлов. Например, управлять настройкой групп безопасности для сетевых интерфейсов и настраивать интерфейсы узлов для параллельного использования IPv4 и IPv6 в кластерах {{ k8s }}.


### Версия 0.67.0 (05.10.20) {#version0.67.0}



#### Изменения в сервисах {{ yandex-cloud }}

#### {{ compute-name }} {#compute}

**Исправлено**

* Исправлена ошибка, при которой не получалось добавить ВМ в существующую группу размещения.

#### {{ container-registry-name }} {#container-registry}

* Добавлены команды `yc container image list-vulnerabilities` и `yc container image scan` для сканирования Docker-образов.


### Версия 0.66.0 (28.09.20) {#version0.66.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}


#### {{ compute-name }} {#compute}

* Добавлена команда `yc compute host-group`, позволяющая управлять выделенными хостами.
* Добавлена команда `yc compute host-type`, позволяющая управлять типами выделенных хостов.
* Добавлена команда `yc compute disk-placement-group`, позволяющая управлять группами нереплицированных дисков.


#### Сервисы управляемых баз данных {#managed-db}

**{{ mmg-name }}**

* Команда `yc managed-mongodb cluster restore --help`.

  Добавлен пример использования параметра `--recovery-target-timestamp`.

### Версия 0.65.0 (22.09.20) {#version0.65.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}


#### {{ dataproc-name }} {#dataproc}

Добавлена поддержка функциональности UI Proxy:
* Добавлена команда `yc dataproc cluster list-ui-links`, позволяющая получить список ссылок для доступа к интерфейсам кластера {{ dataproc-name }}.
* Команды `yc dataproc cluster create` и `yc dataproc cluster update`.
  Добавлен параметр `--ui-proxy`, позволяющий включить функциональность UI Proxy для кластера {{ dataproc-full-name }}.
* Команды `yc dataproc cluster create`, `yc dataproc subcluster create`, `yc dataproc subcluster update`.
  Добавлены параметры для автомасштабируемых подкластеров: `--autoscaling-decommission-timeout`, `--cpu-utilization-target`, `--max-hosts-count`, `--measurement-duration`, `--preemptible`, `--stabilization-duration` и `--warmup-duration`.
* Команда `yc dataproc subcluster list`.
  В ответ добавлено поле `instance group id` с идентификаторами групп ВМ автомасштабируемых подкластеров.

#### {{ certificate-manager-name }} {#certificate-manager}

* Добавлена команда `yc certificate-manager certificate content` для получения содержимого сертификата.

  С ее помощью можно загрузить цепочку сертификатов и закрытый ключ для самостоятельного использования в конфигурации веб-сервера на ВМ.


#### Сервисы управляемых баз данных {#managed-db}

**{{ mmg-name }}**

* Команды `{{ yc-mdb-mg }} cluster get` и `{{ yc-mdb-mg }} cluster update`.

  Добавлено поле `backup-retain-period-days`, показывающее сколько дней хранятся автоматические резервные копии.
* Команды `{{ yc-mdb-mg }} cluster list-backups` и `{{ yc-mdb-mg }} backup list`.

  Добавлены поля `SIZE` и `TYPE`, содержащие размер и тип резервной копии.
* Команда `{{ yc-mdb-mg }} cluster list-logs`.

  Добавлен параметр `filter` позволяющий фильтровать запрашиваемые записи.

  Если задан параметр `follow`, то значение по умолчанию для параметра `limit` игнорируется. При этом явное указание параметра `limit` ограничивает количество выводимых записей.

### Версия 0.64.0 (08.09.20) {#version0.64.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}


#### {{ compute-name }} {#compute}

* Команда `yc compute instance-group`.

  * Добавлена возможность устанавливать и просматривать список ролей для группы ВМ: `list-access-bindings`, `set-access-bindings`, `add-access-binding` и `remove-access-binding`.
  * Добавлены команды для удаления и остановки ВМ в группе ВМ: `stop-instances`, `delete-instances`.


#### Сервисы управляемых баз данных {#managed-db}

* Команда `yc <имя сервиса управляемой БД> cluster list-logs` для всех управляемых БД использует новые методы [API](../glossary/rest-api.md) `StreamLogs` для стриминга логов.

  Всем командам добавлен флаг `--follow`, позволяющий получать новые записи логов по мере их появления.

**{{ mch-name }}**

* Добавлена команда `yc managed-clickhouse versions list` для получения списка версий, доступных для установки.
* Команды `yc managed-clickhouse cluster create`, `yc managed-clickhouse cluster restore`.

  Добавлен параметр `--cloud-storage` для включения хранения данных в {{ objstorage-name }}.

**{{ mmg-name }}**

* Добавлена поддержка создания кластера с версией {{ MG }} 4.4.
* Команды `{{ yc-mdb-mg }} cluster update` и `{{ yc-mdb-mg }} cluster enable-sharding`.

  Для [шардированных](../storedoc/concepts/sharding.md) кластеров появилась возможность задавать тип хоста: `mongoinfra`.


#### {{ certificate-manager-name }} {#certificate-manager}

Появилась поддержка сервиса для управления TLS-сертификатами: {{ certificate-manager-full-name }}.

С помощью {{ certificate-manager-name }} вы можете получать и обновлять TLS-сертификаты от Let's Encrypt®, а также импортировать собственные сертификаты.

Сертификаты можно использовать в сервисах {{ yandex-cloud }} для обеспечения безопасности соединений.

Сервис {{ certificate-manager-name }} находится на стадии [Preview](../overview/concepts/launch-stages.md). Подробнее про сервис читайте в [документации](../certificate-manager/).


### Версия 0.63.0 (28.08.20) {#version0.63.0}

#### Изменения в CLI {#cli}

**Исправлено**

* Исправлена проблема с авторизацией для федеративных пользователей при инициализации нового профиля CLI.


#### Изменения в сервисах {{ yandex-cloud }} {#services}

#### {{ vpc-name }} {#vpc}

* Добавлена группа команд `yc vpc address` для управления [IP-адресами](../vpc/concepts/address.md#public-addresses).


### Версия 0.62.0 (20.08.20) {#version0.62.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}


#### {{ sf-name }} {#serverless-functions}

* Команда `yc serverless function version create`.
  * Добавлен параметр `--source-version-id` для указания базовой версии функции.
  * Добавлены параметры `--network-id` и `--network-name` для указания сети для версии функции. Детальный список подсетей можно указать с помощью параметров `--subnet-id` и `--subnet-name`.


#### Сервисы управляемых баз данных {#managed-db}

**{{ mmy-name }}**

* Команда `yc managed-mysql user update`.

  Флаг `--global-permissions` позволяет выдать привилегию `PROCESS`.

**{{ mch-name }}, {{ mmy-name }}, {{ mpg-name }}, {{ mrd-full-name }}, {{ mmg-name }}**

* Команда `yc <имя сервиса управляемой БД> cluster update`.

  Добавлены параметры `--maintenance-window-anytime` и `--maintenance-window-weekly` для указания параметров окон обслуживания. Они будут использованы для планирования времени работ с кластером.
* Добавлена команда `yc <имя сервиса управляемой БД> cluster reschedule-maintenance` для управления запланированной задачей по обслуживанию кластера.

**{{ mmg-name }}**

* Команда `yc managed-mongodb cluster restore`.

  Добавлен параметр `--recovery-target-timestamp` для указания точки восстановления резервной копии.

### Версия 0.61.0 (03.08.20) {#version0.61.0}



#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### {{ managed-k8s-name }} {#k8s}

* Команда `yc managed-kubernetes cluster create`.

  Теперь значение параметра `--version` корректно учитывается при создании регионального кластера.

##### {{ compute-name }} {#compute}

* Команда `yc compute instance update-network-interface`.

  Параметр `--security-group-id` теперь принимает список значений, разделенных запятыми.

* Команды `yc compute instance create-with-container` и `yc compute instance update-container`.

  Добавлен параметр `--coi-spec-file` для передачи [спецификации образа](../cos/concepts/coi-specifications.md#coi-spec-example).

  Добавлен параметр `--coi-spec-file` для передачи спецификации образа.

##### {{ vpc-name }} {#vpc}

* Команды `yc vpc subnet create` и `yc vpc subnet update`.

  Параметры `--domain-name-server` и `--ntp-server` теперь принимают список значений, разделенных запятыми.
* Добавлена команда `yc vpc subnet list-used-addresses`.

  Команда выводит список используемых в подсети адресов.


### Версия 0.60.0 (20.07.20) {#version0.60.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}


##### {{ compute-name }} {#compute}

* Добавлена команда `yc compute instance update-network-interface`.

  Команда позволяет изменять параметры сетевого интерфейса на уже созданных ВМ.

##### {{ sf-name }} {#serverless-functions}

* Команда `yc serverless function logs`.

  Использование флага `--follow` теперь гарантирует получение журналов выполнения самой свежей версии функции с переданным тегом.


##### Сервисы управляемых баз данных {#managed-db}

**{{ mch-name }}**

* Команды `yc managed-clickhouse cluster create`, `yc managed-clickhouse cluster update` и `yc managed-clickhouse cluster restore`.

  Добавлен параметр `--service-account` для выбора сервисного аккаунта, привязанного к хостам.
* Добавлены команды для управления группами шардов `yc managed-clickhouse shard-groups`.

### Версия 0.59.0 (02.07.20) {#version0.59.0}



#### Изменения в сервисах {{ yandex-cloud }} {#services}

#### {{ api-gw-name }} {#api-gw}

Появилась поддержка сервиса {{ api-gw-full-name }}.

{{ api-gw-name }} — сервис для управления API-шлюзами, поддерживающий спецификацию [OpenAPI 3.0](https://github.com/OAI/OpenAPI-Specification) и набор расширений для взаимодействия с другими облачными сервисами.

Сервис {{ api-gw-name }} находится на стадии [Preview](../overview/concepts/launch-stages.md). Подробнее о сервисе читайте в [документации](../api-gateway/).

#### {{ iam-name }} {#iam}

* Командам `yc iam federation create` и `yc iam federation update` добавлены флаги:
  * `--encrypted-assertions` для включения шифрования утверждений SAML;
  * `--case-insensitive-name-ids` для включения нечувствительных к регистру Name IDs пользователей.


### Версия 0.58.0 (16.06.20) {#version0.58.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}


##### {{ sf-name }} {#serverless-functions}

* Добавлены команды для остановки и возобновления работы триггеров `yc serverless trigger pause` и `yc serverless trigger resume`.
* Команда `yc serverless function invoke`.

  Увеличено время ожидания результата вызова функции с 30 секунд до 25 минут.

##### {{ vpc-name }} {#vpc}

* Команды `yc vpc subnet create` и `yc vpc subnet update`.

  Добавлены параметры для настройки опций DHCP: `--domain-name`, `--domain-name-server` и `--ntp-server`.

##### {{ managed-k8s-name }} {#k8s}

* Команды `yc managed-kubernetes node-group create` и `yc managed-kubernetes node-group update`.

  Добавлен параметр `--gpus=GPUS` для указания количества GPU, которые будут на узлах.

##### {{ container-registry-name }} {#container-registry}

* Добавлены команды для управления политиками автоматического удаления Docker-образов `yc container repository lifecycle-policy`.


##### Сервисы управляемых баз данных {#managed-db}

**{{ mch-name }}**

* Добавлены команды для управления метками `yc managed-mysql cluster add-labels` и `yc managed-mysql cluster remove-labels`.

**{{ mrd-full-name }}**

* Добавлена поддержка {{ RD }} версии 6.

### Версия 0.57.0 (26.05.20) {#version0.57.0}


#### Изменения в CLI {#cli}

**Исправлено**

* Исправлена работа Docker credential helper с HTTPS-адресами. Теперь возможно получить аутентификационные данные для адреса вида `https://{{ registry }}`.


#### Изменения в сервисах {{ yandex-cloud }} {#services}


#### {{ sf-name }} {#serverless-functions}

* Добавлена команда `yc serverless trigger create container-registry` создания триггеров для {{ container-registry-full-name }}.

#### {{ managed-k8s-name }} {#k8s}

* Команда `yc managed-kubernetes node-group create`.

  Изменена платформа и количество ядер, используемые по умолчанию при создании группы узлов. Теперь используется платформа Intel Cascade Lake (`standard-v2`) в двухъядерной конфигурации `cores: 2`.


#### Сервисы управляемых баз данных {#managed-db}

**{{ mch-name }}**

* Добавлена команда `{{ yc-mdb-ch }} format-schema`.

  Команда дает возможность управления Cap'n Proto и Protobuf схемами в кластере {{ CH }}.

**{{ mmg-name }}**

* Добавлена команда `{{ yc-mdb-mg }} hosts resetup`.

  Команда перезагружает данные на выбранном хосте: сначала удаляет все данные, а затем восстанавливает их из реплики.

### Версия 0.56.0 (23.04.20) {#version0.56.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### Все сервисы {#all}

* В командах `get` и `delete` теперь можно передавать несколько идентификаторов или имен ресурсов.

##### Сервисы управляемых баз данных {#managed-db}

**{{ mch-name }}**

* Команды `yc managed-clickhouse user create` и `yc managed-clickhouse user update`.

  В помощи появилась информация про параметры флага `settings`.

**{{ mch-name }}, {{ mpg-name }}, {{ mmy-name }}**

* Команда `yc <имя сервиса управляемой БД> host list`.

  В выводе появился столбец со значениями `assign_public_ip`.

**{{ mrd-full-name }}**

* Команда `yc managed-redis host list`.

  В выводе появились столбцы со значениями `type` и `shard_name`.


##### {{ coi }} {#coi}

* Команды `yc compute instance create-with-container` и `yc compute instance update-container`.

  При передаче файла с переменными окружения через параметр `--container-env-file` корректно обрабатываются символы `=` в значениях переменных.


### Версия 0.55.0 (13.04.20) {#version0.55.0}

#### Изменения в CLI {#cli}

**Улучшено**

* Поддержана аутентификация при использовании `http_proxy`.
* Добавлено автодополнение для командной оболочки `zsh`.
* При завершении выполнения операции сочетанием клавиш **Ctrl** + **C** `yc` выводит информацию о запущенной операции.

**Исправлено**

* Исправлено ожидание в 30 секунд, если в используемом профиле не задано свойство `folder-id` или `folder-name`.

#### Изменения в сервисах {{ yandex-cloud }} {#services}


#### {{ managed-k8s-name }} {#k8s}

* Команда `yc managed-kubernetes cluster create`.

  Добавлен параметр `--node-ipv4-mask-size` для настройки размера `CIDR`, выделяемого на каждый узел кластера.
* Команды `yc managed-kubernetes node-group create` и `yc managed-kubernetes node-group update`.

  Добавлены параметры `--max-unavailable` и `--max-expansion` для контроля количества удаляемых и создаваемых узлов в процессе обновления группы.


#### Сервисы управляемых баз данных {#managed-db}

**{{ mch-name }}, {{ mpg-name }}, {{ mmy-name }}**

* Команды `yc <имя сервиса управляемой БД> cluster create`, `yc <имя сервиса управляемой БД> cluster restore`, `yc <имя сервиса управляемой БД> host add`.

  Добавлено свойство `subnet-name` к параметру `--host` для указания подсети по имени.

**{{ mmg-name }}, {{ mch-name }}, {{ mrd-full-name }}**

* Команда `yc <имя сервиса управляемой БД> cluster list-logs`.

  Добавлено форматирование строчек лога.


#### {{ coi }} {#coi}

* Команда `yc compute instance create-with-container`.

  Добавлена возможность монтирования `docker volumes` в Docker-контейнер, созданный в {{ coi }} с помощью параметров `container-volume-tmpfs` и `container-volume-host-path`.
* Команда `yc compute instance update-container`.

  Добавлена возможность обновления `docker volumes` в Docker-контейнере, созданном в {{ coi }}.


### Версия 0.54.0 (24.03.20) {#version0.54.0}

#### Изменения в CLI {#cli}

**Улучшено**

* Стали более понятными сообщения при ошибках ввода команд и параметров.


#### Изменения в сервисах {{ yandex-cloud }} {#services}

##### {{ managed-k8s-name }} {#k8s}

* Команда `yc managed-kubernetes cluster create`.

  Добавлены параметры `--kms-key-id` и `--kms-key-name` для создания кластера {{ k8s }} с шифрованием секретов в KMS.


### Версия 0.53.0 (04.03.20) {#version0.53.0}

#### Изменения в CLI {#cli}

**Улучшено**

* При запуске `yc` на ВМ внутри {{ yandex-cloud }}, если в конфиге `yc` не указан `folder-id`, то будет использоваться каталог, в котором создана ВМ.
* Добавлен флаг `--version`, в дополнение к команде `yc version`.

**Исправлено**

* Исправлено обновление через `yc components update` на WSL 1.
* Исправлено аварийное завершение при вызове команды `yc help`.

#### Изменения в сервисах {{ yandex-cloud }} {#services}


##### {{ managed-k8s-name }} {#k8s}

* Команда `yc managed-kubernetes cluster get-credentials`.

  Добавлена проверка и выдача предупреждения, если у пользователя установлена утилита `kubectl` версии ниже 1.11, такие версии не поддерживают способ аутентификации, который задается данной командой.


##### Сервисы управляемых баз данных {#managed-db}

**{{ mch-name }}**

* Команда `{{ yc-mdb-ch }} user`.

  Добавлена возможность управлять квотами пользователей.
* Команда `{{ yc-mdb-ch }} cluster`.

  Добавлены флаги `metrica-access`, `datalens-access` и `websql-access` в команды создания, восстановления и редактирования кластеров.
* Добавлены команды `{{ yc-mdb-ch }} ml-model`.

  Позволяет управлять ML моделями в кластере {{ CH }}.

**{{ mmg-name }}, {{ mpg-name }}, {{ mmy-name }}, {{ mrd-full-name }}**

* Команды `yc <имя сервиса управляемой БД> cluster create`, `yc <имя сервиса управляемой БД> cluster update`, `yc <имя сервиса управляемой БД> cluster restore`.

  Добавлен флаг `datalens-access`, регулирующий доступ {{ datalens-full-name }} к кластеру.

### Версия 0.52.1 (21.02.20) {#version0.52.1}

#### Изменения в CLI {#cli}

**Исправлено**

* При установке не пишется WARN о, на самом деле, несуществующей проблеме.

### Версия 0.52.0 (21.02.20) {#version0.52.0}

#### Изменения в CLI {#cli}

**Улучшено**

* При запуске `yc` с флагом `--help` или `-h`, помощь открывается в интерактивном режиме в `less` (`$PAGER`) на linux и macOS, в `more` на windows. Это убирает необходимость отматывать вывод помощи наверх.
* Debug логи выполнения и взаимодействия с API теперь сохраняются не в директорию установки, а в директорию конфигурации `$HOME/.config/yandex-cloud/logs`. Это устраняет проблему, когда `yc`, установленный как отдельный бинарный файл, неожиданно сохранял лог рядом и мог не иметь на это прав.
* Debug логи сохраняются и в случае успешных запросов. В случае обращения в поддержку по поводу проблемы возникшей в процессе выполнения команды `yc`, вероятно, мы сможем помочь быстрее, если вы приложите сохраненный лог.

**Исправлено**
* Во время выполнения команд `yc components ...` не выводится предложение обновиться.


#### Изменения в сервисах {{ yandex-cloud }} {#services}

#### {{ compute-name }} {#compute}

* Команда `yc compute instance create`.

  В параметр `--network-interface` добавлено свойство `nat-address`, позволяющее указать создаваемому инстансу конкретный NAT-адрес.
* Добавлены команды `yc compute instance add-one-to-one-nat` и `yc compute instance remove-one-to-one-nat`.

  Команды позволяют управлять NAT на уже созданных инстансах.
* Команды `yc compute instance create` и `yc compute instance update`.

  Добавлен параметр `--network-settings`, с помощью которого можно изменить тип сети на `Software accelerated` и обратно в `Standard`.

#### {{ kms-name }} {#kms}

* Команда `yc kms symmetric-key`.

  Добавлены команды, позволяющие управлять ролями на отдельные ключи: `list-access-bindings`, `set-access-bindings`, `add-access-binding`, `remove-access-binding`.

#### {{ managed-k8s-name }} {#k8s}

* Команда `yc managed-kubernetes cluster create`.

  Добавлен флаг `--enable-network-policy` для создания кластера {{ k8s }} с поддержкой [Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/).
* Команда `yc k8s cluster get-credentials`.

  Добавлен параметр `--context-name`, позволяющий пользователю указать имя создаваемого `context` в `kubeconfig`.

  Имя создаваемого контекста по умолчанию стало более понятным: `yc-<cluster-name>`.

  Выводится пояснение результата выполнения.


### Версия 0.51.0 (12.02.20) {#version0.51.0}

#### Изменения в CLI {#cli}

**Улучшено**

* Команды `yc <сервис> <ресурс> create`.

  Добавлена возможность передавать имя ресурса как аргумент команды. Теперь команды вида `yc <сервис> <ресурс> create --name <имя ресурса>` и `yc <сервис> <ресурс> create <имя ресурса>` равнозначны.

  Например, вместо команды `yc managed-kubernetes cluster create --name my-cluster ...` теперь можно использовать команду `yc managed-kubernetes cluster create my-cluster ...`.
* Команды `yc <сервис> <ресурс> set-access-binding`.

  Добавлено предупреждение, что команда удаляет назначенные роли. Если команда вызвана пользователем напрямую (а не с помощью другой команды или скрипта), будет запрошено подтверждение.

**Исправлено**

* Команда `yc init`.

  Теперь значения параметров `--cloud-id`, `--folder-id` и `--folder-name` учитываются корректно.
* Отключены сообщения о наличии новой версии `yc` при неинтерактивном вызове команды.


#### Изменения в сервисах {{ yandex-cloud }} {#services}

#### {{ iam-name }} {#iam}

* Добавлены команды для создания и управления SAML-совместимыми федерациями удостоверений и сертификатами к ним: `yc iam federation` и `yc iam certificate`. Подробнее про SAML-совместимые федерации удостоверений можно узнать в [документации](../organization/concepts/add-federation.md).


### Версия 0.50.0 (27.01.20) {#version0.50.0}



#### Изменения в сервисах {{ yandex-cloud }} {#services}

* Для [ресурсов, на которые можно назначать роли](../iam/concepts/access-control/resources-with-access-control.md).

  Добавлены альтернативы параметру `--subject` для команд управления ролями: `--service-account-id`, `--service-account-name`, `--user-account-id`, `--user-yandex-login` и `--all-authenticated-users`.

#### {{ managed-k8s-name }} {#k8s}

* Команда `yc managed-kubernetes node-group create`.

  Добавлен флаг `--auto-scale`, позволяющий создать группу узлов динамического размера под управлением [Cluster Autoscaler](https://github.com/kubernetes/autoscaler/tree/master/cluster-autoscaler#cluster-autoscaler).

#### {{ compute-name }} {#compute}

* Команда `yc compute instance create`.

  При указании флага `--gpus` автоматически выбирается платформа `gpu-standard-v1`.


### Версия 0.49.0 (21.01.20) {#version0.49.0}

#### Изменения в CLI {#cli}

**Улучшено**

* При запуске CLI с флагом `--debug`, строка лога ответа API-вызова теперь выводит не только gRPC-код статуса, но и его описание.


#### Изменения в сервисах {{ yandex-cloud }} {#services}

#### {{ kms-name }} {#kms}

Появилась поддержка сервиса для управления криптографическими ключами: {{ kms-full-name }}.

{{ kms-name }} позволяет создавать ключи шифрования и организовывать схемы защиты данных в ваших приложениях и сервисах.

Используйте ключи, чтобы защитить секреты, личные данные и другую конфиденциальную информацию, которую вы храните в облаке.

Сервис {{ kms-name }} находится на стадии [Preview](../overview/concepts/launch-stages.md). Подробнее про сервис читайте в [документации](../kms/).


### Версия 0.48.0 (27.12.19) {#version0.48.0}

#### Изменения в CLI {#cli}

**Улучшено**

* При обновлении CLI теперь выводится текущая устанавливаемая версия.

#### Изменения в сервисах {{ yandex-cloud }} {#services}


#### {{ compute-name }} {#compute}

* Добавлена возможность работы с группой размещения `yc compute placement-group --help`.
* Команды `yc compute instance create` и `yc compute instance update`.

  Параметр для указания платформы переименован с `--platform-id` на `--platform`. Старое именование продолжает поддерживаться.
* Команда `yc compute instance create`.

  SSH-ключ, добавленный с помощью параметра `--ssh-key`, записывается в метаданные с ключом `ssh-keys` вместо `ec2-user-data`.


#### Сервисы управляемых баз данных {#managed-db}

**{{ mmy-name }}**

* Добавлена поддержка создания кластера с версией {{ MY }} 8.0.
* Добавлена команда для ручного переключения мастера для указанного кластера {{ MY }} `{{ yc-mdb-my }} cluster start-failover`.
* Команда `{{ yc-mdb-my }} cluster update`.

  Добавлена возможность переименовать кластер с помощью параметра `--new-name`.

**{{ mpg-name }}**

* Добавлена команда для ручного переключение мастера для указанного кластера {{ PG }} `{{ yc-mdb-pg }} cluster start-failover`.
* Команда `{{ yc-mdb-pg }} cluster update`.

  Добавлена возможность переименовать кластер с помощью параметра `--new-name`.

**{{ mch-name }}**

* Команда `{{ yc-mdb-ch }} cluster update`.

  Добавлена возможность переименовать кластер с помощью параметра `--new-name`.

**{{ mrd-full-name }}**

* Команда `{{ yc-mdb-rd }} cluster update`.

  Добавлена возможность переименовать кластер с помощью параметра `--new-name`.

### Версия 0.47.0 (17.12.19) {#version0.47.0}



#### Изменения в CLI {#cli}

**Улучшено**

* Добавлена возможность [аутентификации с помощью федерации](operations/authentication/federated-user.md) при вызове `yc` в неинтерактивном режиме. Этот режим используется, когда CLI запускается пользователем не напрямую, например в скрипте или в `kubectl`.


### Версия 0.46.0 (13.12.19) {#version0.46.0}



#### Изменения в CLI {#cli}

**Улучшено**

* Для ускорения диагностики проблем авторизации, в журнал отладки запроса пишется CRC32 отправляемого [IAM-токена](../iam/concepts/authorization/iam-token.md).

#### Изменения в сервисах {{ yandex-cloud }} {#services}

#### {{ sf-name }} {#serverless-functions}

* Добавлена команда `yc serverless trigger create object-storage` для подписки на изменения бакета в {{ objstorage-full-name }}.


### Версия 0.45.0 (03.12.19) {#version0.45.0}

#### Изменения в CLI {#cli}

**Улучшено**

* Увеличено время между повторными попытками подключения в случае недоступности любого ресурса, задействованного в выполнении команды.


#### Изменения в сервисах {{ yandex-cloud }} {#services}

#### {{ iot-name }} {#iot}

* Добавлены команды для управления паролями: `yc iot registry password` и `yc iot device password`.
* Команды `yc iot registry create` и `yc iot device create`.

  Добавлены флаги для поддержки авторизации по логину и паролю: `--password`, `--read-password` и `--generate-password`.
* Команды `yc iot mqtt publish` и `yc iot mqtt subscribe`.

  Добавлены флаги для поддержки авторизации по логину и паролю: `--username` и `--password`.


### Версия 0.44.0 (19.11.19) {#version0.44.0}


#### Изменения в сервисах {{ yandex-cloud }} {#services}

#### {{ sf-name }} {#serverless-functions}

* Добавлена команда `yc serverless trigger create timer` для вызова функций по таймеру.


#### Изменения в CLI {#cli}

**Исправлено**

* Исправлена ошибка, которая в редких случаях приводила к попаданию в `stdout` нескольких строк `debug`-лога.

**Улучшено**

* Отключен показ поля `Status.details` для gRPC-ошибок — информация из него дублируется в поле `Status.message`, которое показывается как основное сообщение об ошибке.

### Версия 0.43.1 (14.11.19)



#### Изменения в CLI {#cli}

**Исправлено**

* Для Windows Subsystem for Linux (WSL) при авторизации в CLI с помощью [SAML-совместимых федераций удостоверений](../organization/concepts/add-federation.md) теперь корректно происходит переход в браузер.


### Версия 0.43.0 (11.11.19) {#version0.43.0}


#### Изменения в CLI {#cli}

* Добавлена возможность авторизации в CLI с помощью [SAML-совместимых федераций удостоверений](../organization/concepts/add-federation.md).

  Для этого выполните команду `yc init --federation-id=<FEDERATION_ID>`, после чего можно использовать CLI для работы от имени пользователя этой федерации.


#### Изменения в сервисах {{ yandex-cloud }} {#services}


#### {{ compute-name }} {#compute}

* Добавлены подробности в лог и в текст об ошибке при [авторизации изнутри ВМ](../compute/operations/vm-connect/auth-inside-vm.md#auth-inside-vm) (с помощью IAM-токена из метаданных).

* Добавлены подробности в лог и в текст об ошибке при авторизации изнутри ВМ (с помощью IAM-токена из метаданных).


#### Изменения в сервисах управляемых баз данных {#managed-db}

**{{ mpg-name }}**

* Добавлена поддержка создания баз {{ PG }} версии 12.

**{{ mmg-name }}**

* Добавлена поддержка создания кластера с версией {{ MG }} 4.2.

### Версия 0.42.0 (21.10.19) {#version0.42.0}


#### Изменения в сервисах {{ yandex-cloud }} {#services}

#### {{ compute-name }} {#compute}

* Добавлены команды `yc compute instance-group start`, `yc compute instance-group stop` для запуска и остановки группы ВМ.

#### {{ container-registry-name }} {#container-registry}

* Команды `yc compute instance create-with-container` и `yc compute instance update-container`.

  Для значений "always", "never", "on-failure" параметра `--container-restart-policy` добавлено альтернативное написание: "Always", "Never", "OnFailure".

#### {{ managed-k8s-name }} {#k8s}

* Команда `yc managed-kubernetes cluster create`.

  Удален флаг `--default-gateway-v4-address`.


#### Изменения в сервисах управляемых баз данных {#managed-db}

**{{ mpg-name }}**

* Команды `yc managed-postgresql cluster create`, `yc managed-postgresql cluster update` и `yc managed-postgresql cluster restore`.

  Для параметра `--postgresql-version string` добавлено значение `10_1c` для создания кластера {{ PG }} версии 10-1c.

### Версия 0.41.1 (26.09.19) {#version0.41.1}

* Небольшие исправления и обновления.

### Версия 0.41.0 (25.09.19) {#version0.41.0}



#### Изменения в сервисах {{ yandex-cloud }} {#services}

#### {{ container-registry-name }} {#container-registry}

* Команда `yc compute instance create-with-container`.

  Из параметра `--create-boot-disk` удалена поддержка свойств `snapshot-*`.

#### {{ managed-k8s-name }} {#k8s}

* Команда `yc managed-kubernetes cluster create`.

  Добавлены параметры для управления типом мастера: `--regional`, `--region` и `--master-location`.
* Команды `yc managed-kubernetes cluster create` и `yc managed-kubernetes cluster update`.

  Добавлены параметры для управления политикой обслуживания: `--auto-upgrade`, `--anytime-maintenance-window`, `--daily-maintenance-window` и `--weekly-maintenance-window`.
* Команда `yc managed-kubernetes node-groups update`.

  Добавлены параметры для управления политикой обслуживания: `--auto-upgrade`, `--auto-repair`, `--anytime-maintenance-window`, `--daily-maintenance-window` и `--weekly-maintenance-window`.


### Версия 0.40.0 (20.09.19) {#version0.40.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}


#### {{ container-registry-name }} {#container-registry}

* Добавлена команда для получения подробной информации о реестре: `yc container registry repository get`.
* Команда `yc container registry repository list`.

  Добавлен вывод уникального идентификатора реестра.


#### Сервисы управляемых баз данных {#managed-db}

**Все сервисы управляемых БД**

* Команда `yc <имя сервиса управляемой БД> create clusters`.

  Для параметра `--*resource-preset` добавлено значение по умолчанию: s2.micro.

**{{ mmg-name }}**

* Команда `{{ yc-mdb-mg }} create clusters`.

  Для параметра `--mongodb-version` изменено значение по умолчанию: с 3.6 на 4.0.

### Версия 0.39.0 (16.09.19) {#version0.39.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}


#### {{ container-registry-name }} {#container-registry}

* Команда `yc container registry`.

  Добавлена возможность устанавливать и просматривать список ролей для реестра Docker-образов: `list-access-bindings`, `set-access-bindings`, `add-access-binding` и `remove-access-binding`.


#### Сервисы управляемых баз данных {#managed-db}

**Все сервисы управляемых БД**

* Команда `yc <имя сервиса управляемой БД> users list`.

  При просмотре списка пользователей больше не отображается уникальный идентификатор кластера.

### Версия 0.38.0 (09.09.19) {#version0.38.0}

#### Изменения в CLI {#cli}

**Улучшено**

* Улучшен вывод полей при просмотре списка API-ключей.

### Версия 0.37.0 (06.09.19) {#version0.37.0}

#### Изменения в CLI {#cli}

**Улучшено**

* Добавлена проверка доступности эндпоинтов API {{ iam-full-name }}, {{ resmgr-full-name }}, {{ compute-full-name }}. Если эндпоинт недоступен, выдается ошибка.
* Добавлено отображение деталей ошибок.

#### Изменения в сервисах {{ yandex-cloud }} {#services}


#### {{ container-registry-name }} {#container-registry}

**Улучшено**

* Добавлена поддержка ОС Windows для работы с Docker credential helper.
* Добавлена подробная ошибка при использовании `docker login` одновременно с Docker credential helper.

#### {{ ig-name }} {#instance-groups}

* Добавлены команды для управления метаданными группы ВМ: `yc compute instance-group add-metadata` и `yc compute instance-group remove-metadata`.

#### {{ managed-k8s-name }} {#k8s}

* Команда `yc managed-kubernetes cluster update`.

  Добавлены параметры `--node-service-account-id` и `--node-service-account-name`, позволяющие добавить или изменить сервисный аккаунт для узлов у существующего кластера {{ k8s }}.
* Команда `yc managed-kubernetes node-group update`.

  Добавлены параметры для изменения параметров существующей группы узлов: `--metadata`, `--metadata-from-file`, `--platform-id`, `--memory`, `--cores`, `--core-fraction`, `--disk-type`, `--disk-size`, `--preemptible`.
* Добавлены команды для управления метками: `yc managed-kubernetes node-group add-labels` и `yc managed-kubernetes node-group remove-labels`.
* Добавлены команды для управления метаданными группы узлов: `yc managed-kubernetes node-group add-metadata` и `yc managed-kubernetes node-group remove-metadata`.


#### Сервисы управляемых баз данных {#managed-db}

**{{ mpg-name }}**

* Команда `{{ yc-mdb-pg }} cluster update`.

  Добавлен флаг `--connection-pool-discard` для отключения менеджера подключений.
* Команды `{{ yc-mdb-pg }} user create` и `yc managed-postgresql user update`.

  Добавлена возможность указать логин и задать права доступа для пользователя с помощью параметров `--login` и `--grants`.

### Версия 0.36.0 (27.08.19) {#version0.36.0}



#### Изменения в сервисах {{ yandex-cloud }} {#services}

#### {{ resmgr-name }} {#resmgr}

* Команда `yc resource-manager cloud update`.

  Добавлена возможность переименовать облако.


### Версия 0.35.1 (16.08.19) {#version0.35.1}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

#### Сервисы управляемых баз данных {#managed-db}

**Все сервисы управляемых БД**

* Команда `yc <имя сервиса управляемой БД> cluster create`.

  Переименованы типы дисков по умолчанию: `network-nvme` на `network-ssd`, `local-nvme` на `local-ssd`.

### Версия 0.35.0 (09.08.19) {#version0.35.0}

#### Изменения в CLI {#cli}

**Улучшено**

* В сообщение о новой версии CLI добавлена ссылка на документацию с описанием релизов.

#### Изменения в сервисах {{ yandex-cloud }} {#services}

#### Сервисы управляемых баз данных {#managed-db}

**{{ mpg-name }}**

* Команда `{{ yc-mdb-pg }} cluster create`.

  Для параметра `--user` добавлены свойства: `permission`, `conn-limit`, `default-transaction-isolation`, `lock-timeout`, `log-min-duration-statement`, `synchronous-commit`, `temp-file-limit`, `log-statement`.

### Версия 0.34.0 (26.07.19) {#version0.34.0}

#### Изменения в сервисах {{ yandex-cloud }} {#services}

#### Сервисы управляемых баз данных {#managed-db}

**{{ mrd-full-name }}**

* Команда `{{ yc-mdb-rd }} shards`.

  Добавлена поддержка шардов для кластеров {{ RD }}.

**{{ mch-name }}**

* Команда `{{ yc-mdb-ch }} cluster add-external-dictionary`.

  Добавлена поддержка словарей {{ PG }}. Флаги для работы со словарями: `--postgresql-source`, `--postgresql-source-hosts` и `--postgresql-invalidate-query`.

**{{ mmy-name }}**

* Команда `{{ mmy-name }} cluster update-config --set`.

  Добавлена возможность глобально задать режим SQL с помощью параметра `sql_mode`.

### Версия 0.33.0 (19.07.19) {#version0.33.0}

#### Изменения в CLI {#cli}

**Улучшено**

* Индикатор прогресса выполнения команды изменен с точек на [троббер](https://ru.wikipedia.org/wiki/Троббер).

#### Изменения в сервисах {{ yandex-cloud }} {#services}

#### Сервисы управляемых баз данных {#managed-db}

**{{ mpg-name }}**

* Команды `{{ yc-mdb-pg }} user create` и `{{ yc-mdb-pg }} user update`.

  Добавлена настройка параметров пользователя с помощью параметров `--lock_timeout`, `--log_min_duration_statement` и т. д.

### Версия 0.32.0 (05.07.19) {#version0.32.0}

#### Изменения в CLI {#cli}

**Улучшено**

* Команды для отображения списка элементов `yc <сервис> <ресурс> list`.

  Увеличено максимальное число элементов в выводе со 100 до 1000.

#### Изменения в сервисах {{ yandex-cloud }} {#services}

#### Сервисы управляемых баз данных {#managed-db}

**{{ mmg-name }}**

* Команды `{{ yc-mdb-mg }} cluster update` и `{{ yc-mdb-mg }} cluster update-config`.

  Для [шардированных](../storedoc/concepts/sharding.md) кластеров появилась возможность изменять параметры компонентов `mongos` и `mongocfg`.

### Версия 0.31.0 (01.07.19) {#version0.31.0}

#### Изменения в CLI {#cli}

**Улучшено**

* При использовании CLI на ВМ, запущенной от имени сервисного аккаунта, по умолчанию CLI будет авторизовываться от имени этого сервисного аккаунта.

**Исправлено**

* Попытка получить ресурс, указав его уникальный идентификатор, завершалась с ошибкой, если в конфигурации CLI не был задан параметр `folder-id`.
* Попытка получить каталог, указав его уникальный идентификатор, завершалась с ошибкой, если у пользователя не было роли `viewer` на каталог в {{ yandex-cloud }}.
* Команда `yc init` завершалась с ошибкой, если у пользователя не было роли `viewer` в {{ yandex-cloud }}.

#### Изменения в сервисах {{ yandex-cloud }} {#services}


#### {{ network-load-balancer-name }} {#load-balancer}

* Команды `yc load-balancer network-load-balancer create` и `yc load-balancer network-load-balancer update`.

  Для параметра `--listener` появилась возможность задать свойство `target-port`, позволяющее настроить NAT так, чтобы целевые ресурсы принимали трафик на порте, отличном от порта `listener`.


#### Сервисы управляемых баз данных {#managed-db}

**{{ mch-name }}**

* Команды `{{ yc-mdb-ch }} user create` и `{{ yc-mdb-ch }} user update`.

  Добавлен параметр `--settings`, позволяющий задать пользовательские настройки.

### Версия 0.30.0 (18.06.19) {#version0.30.0}



#### Изменения в сервисах {{ yandex-cloud }} {#services}

#### {{ compute-name }} {#compute}

* Команда `yc compute instance update`.

  Добавлены параметры `--service-account-id` и `--service-account-name`, позволяющие добавить или изменить сервисный аккаунт для существующей ВМ.
* Команда `yc compute instance create`.

  Изменено количество ядер, используемое по умолчанию при создании ВМ с платформой Intel Cascade Lake (`standard-v2`). Теперь `cores: 2`.

#### {{ managed-k8s-name }} {#k8s}

* Команда `yc managed-kubernetes cluster update`.

  Добавлен флаг `--default-gateway-v4-address`, позволяющий обновить адрес шлюза для существующего {{ k8s }} кластера.


### Версия 0.29.0 (11.06.19) {#version0.29.0}

* Небольшие исправления и обновления.

### Версия 0.28.0 (05.06.19) {#version0.28.0}

#### Изменения в CLI {#cli}

* Добавлено автоматическое повторное подключение в случае недоступности любого ресурса, задействованного в выполнении команды. CLI повторит попытку соединения 5 раз, частота повтора вычисляется с помощью экспоненциального откладывания (exponential backoff).

#### Изменения в сервисах {{ yandex-cloud }} {#services}


#### {{ compute-name }} {#compute-cloud}

* Команда `yc compute instance create`.

  Добавлен параметр `--gpus`, позволяющий указать количество графических процессоров у виртуальной машины.


#### Сервисы управляемых баз данных {#managed-db}

**Все сервисы управляемых БД**

* Команда `yc <имя сервиса управляемой БД> cluster get`.

  Улучшен вывод информации о кластере.
* Команда `yc <имя сервиса управляемой БД> cluster create`.

  Добавлен параметр `--backup-window-start`, позволяющий при создании кластера настроить время его ежедневного резервного копирования.

**{{ mch-name }}**

* Команда `{{ yc-mdb-ch }} cluster add-zookeeper`.

  Добавлена возможность добавлять хосты {{ ZK }}.
* Команда: `{{ yc-mdb-ch }} shards add`.

  Изменена логика создания шардов:
  * Если не указан параметр `--host`, параметры для шарда копируются из самого старого шарда.
  * Если указан параметр `--host`, требуется введение всех параметров.
  * Если шарды отсутствуют, для создания шарда также требуется введение всех параметров.

{% include [clickhouse-disclaimer](../_includes/clickhouse-disclaimer.md) %}
