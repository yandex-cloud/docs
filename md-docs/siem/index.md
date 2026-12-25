[Документация Yandex Cloud](../index.md) > Yandex SIEM > Yandex SIEM

# Yandex SIEM

 - [Подключение](quickstart/client-quickstart.md)

## Начало работы

 - [Начало работы с Yandex SIEM](quickstart/quickstart.md)

## Пошаговые инструкции

 - [Все инструкции](operations/index.md)

### Расследования

 - [Обзор](operations/investigations/index.md)

 - [Управление расследованиями](operations/investigations/manage-investigations.md)

 - [Работа со списком расследований](operations/investigations/investigations-list.md)

### Запросы

 - [Обзор](operations/queries/index.md)

 - [Управление запросами](operations/queries/manage-queries.md)

 - [Работа с шаблонами](operations/queries/work-with-templates.md)

 - [Работа со схемой базы и датасетами](operations/queries/work-with-schema-datasets.md)

 - [История запросов](operations/queries/query-history.md)

### Алерты

 - [Обзор](operations/alerts/index.md)

 - [Просмотр алертов](operations/alerts/view.md)

 - [Работа с алертами](operations/alerts/work.md)

 - [Экспорт алертов](operations/alerts/download.md)

 - [Управление тегами алертов](operations/alerts/tags.md)

 - [Управление подпиской](operations/alerts/notification.md)

 - [Управление плейбуками](operations/alerts/manage-playbooks.md)

### Правила корреляции

 - [Обзор](operations/correlation-rules/index.md)

 - [Управление правилами корреляции](operations/correlation-rules/manage-rules.md)

 - [Работа со списком правил](operations/correlation-rules/rules-list.md)

### Исключения

 - [Обзор](operations/exceptions/index.md)

 - [Управление исключениями](operations/exceptions/manage-exceptions.md)

 - [Работа со списком исключений](operations/exceptions/exceptions-list.md)

 - [Мониторинг](operations/monitoring.md)

## Концепции

 - [О сервисе Yandex SIEM](concepts/index.md)

 - [Мониторинг](concepts/monitoring.md)

 - [Расследования](concepts/investigations.md)

 - [Запросы](concepts/queries.md)

 - [Правила корреляции и исключения](concepts/correlation-rules.md)

 - [Алерты](concepts/alerts.md)

 - [Плейбуки](concepts/playbook.md)

 - [Справочник KQL](kql-reference.md)

## Справочник API

 - [Аутентификация](api-ref/authentication.md)

### gRPC (англ.)

 - [Overview](siem/api-ref/grpc/index.md)

#### Operation

 - [Overview](siem/api-ref/grpc/Operation/index.md)

 - [Get](siem/api-ref/grpc/Operation/get.md)

 - [Cancel](siem/api-ref/grpc/Operation/cancel.md)

#### Yandex Cloud SIEM Instances API

 - [Overview](instances/siem/api-ref/grpc/index.md)

##### SIEMInstance

 - [Overview](instances/siem/api-ref/grpc/SIEMInstance/index.md)

 - [List](instances/siem/api-ref/grpc/SIEMInstance/list.md)

 - [Get](instances/siem/api-ref/grpc/SIEMInstance/get.md)

#### Yandex Cloud SIEM Queries API

 - [Overview](queries/siem/api-ref/grpc/index.md)

##### Dataset

 - [Overview](queries/siem/api-ref/grpc/Dataset/index.md)

 - [GetNormalizateSchema](queries/siem/api-ref/grpc/Dataset/getNormalizateSchema.md)

 - [GetSchema](queries/siem/api-ref/grpc/Dataset/getSchema.md)

 - [GetRecords](queries/siem/api-ref/grpc/Dataset/getRecords.md)

##### Operation

 - [Overview](queries/siem/api-ref/grpc/Operation/index.md)

 - [Get](queries/siem/api-ref/grpc/Operation/get.md)

 - [Cancel](queries/siem/api-ref/grpc/Operation/cancel.md)

##### SearchLaunch

 - [Overview](queries/siem/api-ref/grpc/SearchLaunch/index.md)

 - [Get](queries/siem/api-ref/grpc/SearchLaunch/get.md)

 - [Create](queries/siem/api-ref/grpc/SearchLaunch/create.md)

 - [Cancel](queries/siem/api-ref/grpc/SearchLaunch/cancel.md)

##### Search

 - [Overview](queries/siem/api-ref/grpc/Search/index.md)

 - [Get](queries/siem/api-ref/grpc/Search/get.md)

 - [List](queries/siem/api-ref/grpc/Search/list.md)

 - [Create](queries/siem/api-ref/grpc/Search/create.md)

##### Session

 - [Overview](queries/siem/api-ref/grpc/Session/index.md)

 - [List](queries/siem/api-ref/grpc/Session/list.md)

 - [Get](queries/siem/api-ref/grpc/Session/get.md)

 - [Create](queries/siem/api-ref/grpc/Session/create.md)

### REST (англ.)

 - [Overview](siem/api-ref/index.md)

#### Operation

 - [Overview](siem/api-ref/Operation/index.md)

 - [Get](siem/api-ref/Operation/get.md)

 - [Cancel](siem/api-ref/Operation/cancel.md)

#### Yandex Cloud SIEM Instances API

 - [Overview](instances/siem/api-ref/index.md)

##### SIEMInstance

 - [Overview](instances/siem/api-ref/SIEMInstance/index.md)

 - [List](instances/siem/api-ref/SIEMInstance/list.md)

 - [Get](instances/siem/api-ref/SIEMInstance/get.md)

#### Yandex Cloud SIEM Queries API

 - [Overview](queries/siem/api-ref/index.md)

##### Dataset

 - [Overview](queries/siem/api-ref/Dataset/index.md)

 - [GetNormalizateSchema](queries/siem/api-ref/Dataset/getNormalizateSchema.md)

 - [GetSchema](queries/siem/api-ref/Dataset/getSchema.md)

 - [GetRecords](queries/siem/api-ref/Dataset/getRecords.md)

##### Operation

 - [Overview](queries/siem/api-ref/Operation/index.md)

 - [Get](queries/siem/api-ref/Operation/get.md)

 - [Cancel](queries/siem/api-ref/Operation/cancel.md)

##### SearchLaunch

 - [Overview](queries/siem/api-ref/SearchLaunch/index.md)

 - [Get](queries/siem/api-ref/SearchLaunch/get.md)

 - [Create](queries/siem/api-ref/SearchLaunch/create.md)

 - [Cancel](queries/siem/api-ref/SearchLaunch/cancel.md)

##### Search

 - [Overview](queries/siem/api-ref/Search/index.md)

 - [Get](queries/siem/api-ref/Search/get.md)

 - [List](queries/siem/api-ref/Search/list.md)

 - [Create](queries/siem/api-ref/Search/create.md)

##### Session

 - [Overview](queries/siem/api-ref/Session/index.md)

 - [List](queries/siem/api-ref/Session/list.md)

 - [Get](queries/siem/api-ref/Session/get.md)

 - [Create](queries/siem/api-ref/Session/create.md)

### Алерты

#### gRPC (англ.)

 - [Overview](api-ref/grpc/index.md)

##### Alert

 - [Overview](api-ref/grpc/Alert/index.md)

 - [List](api-ref/grpc/Alert/list.md)

 - [Get](api-ref/grpc/Alert/get.md)

 - [Update](api-ref/grpc/Alert/update.md)

 - [ListRelatedResources](api-ref/grpc/Alert/listRelatedResources.md)

##### Comment

 - [Overview](api-ref/grpc/Comment/index.md)

 - [List](api-ref/grpc/Comment/list.md)

 - [Create](api-ref/grpc/Comment/create.md)

##### Operation

 - [Overview](api-ref/grpc/Operation/index.md)

 - [Get](api-ref/grpc/Operation/get.md)

 - [Cancel](api-ref/grpc/Operation/cancel.md)

#### REST (англ.)

 - [Overview](api-ref/index.md)

##### Alert

 - [Overview](api-ref/Alert/index.md)

 - [List](api-ref/Alert/list.md)

 - [Get](api-ref/Alert/get.md)

 - [Update](api-ref/Alert/update.md)

##### Comment

 - [Overview](api-ref/Comment/index.md)

 - [List](api-ref/Comment/list.md)

 - [Create](api-ref/Comment/create.md)

##### Operation

 - [Overview](api-ref/Operation/index.md)

 - [Get](api-ref/Operation/get.md)

 - [Cancel](api-ref/Operation/cancel.md)

 - [Управление доступом](security/index.md)

 - [Аудитные логи Audit Trails](at-ref.md)

 - [Правила тарификации](pricing.md)