[Документация Yandex Cloud](../../index.md) > [Yandex Managed Service for Trino](../index.md) > [Концепции](index.md) > Имперсонация

# Имперсонация в Managed Service for Trino

_Имперсонацией_ в Managed Service for Trino называется выполнение кластером Trino действий с пользовательскими ресурсами от имени сервисного аккаунта.

По умолчанию кластер Trino не имеет прав доступа к пользовательским ресурсам. Чтобы обеспечить доступ к ним, [создайте сервисный аккаунт](../../iam/operations/sa/create.md#create-sa) с нужными ролями и привяжите его к кластеру Trino при [создании](../operations/cluster-create.md#create-cluster) или [изменении](../operations/cluster-update.md#change-sa) кластера. После этого [координатор](index.md#coordinator) и [воркеры](index.md#workers) смогут аутентифицироваться от имени сервисного аккаунта. Например, аутентификация в хранилище Object Storage для [коннекторов](index.md#connector) Hive, Iceberg и Delta Lake выполняется от имени сервисного аккаунта кластера.

Благодаря имперсонации кластер Trino поддерживает интеграцию с другими сервисами Yandex Cloud. Среди них [Monium Logs](../../monium/logs/logs-explorer.md), [Monium Metrics](../../monium/metrics/overview.md), [Yandex Connection Manager](../../metadata-hub/concepts/connection-manager.md) и [Yandex Object Storage](../../storage/concepts/index.md).

Назначьте сервисному аккаунту роль [managed-trino.integrationProvider](../security.md#managed-trino-integrationProvider) на каталог Yandex Cloud, в котором находится кластер. Эта роль позволяет кластеру отправлять метрики и логи в Monium. Дополнительно назначать роль [monium.logs.writer](../../monium/security/index.md#monium-logs-writer) не нужно.

Дополнительные роли зависят от того, к каким ресурсам обращается кластер.

* Для Connection Manager — [connection-manager.user](../../metadata-hub/security/connection-manager-roles.md#connection-manager-user) на подключение и [lockbox.payloadViewer](../../lockbox/security/index.md#lockbox-payloadViewer) на [секрет](../../metadata-hub/concepts/secret.md) этого подключения в Yandex Lockbox.
* Для чтения и записи данных в вашем бакете Object Storage — [storage.editor](../../storage/security/index.md#storage-editor) на бакет.

## Доступные для интеграции сервисы {#services}

### Connection Manager {#connection-manager-integration}

Connection Manager — это сервис управления параметрами подключений к пользовательским инсталляциям баз данных с безопасным хранением паролей к ним. Если в [каталоге](index.md#catalog) кластера Managed Service for Trino указан тип подключения **Connection Manager**, сервисный аккаунт кластера получает параметры подключения (сетевые адреса, порты, зашифрованные имя и пароль пользователя) по его идентификатору в Connection Manager.

### Monium Logs {#cloud-logging-integration}

Monium Logs — сервис для сбора, хранения и анализа логов приложений и ресурсов Yandex Cloud. В нем можно [просматривать логи кластера](../operations/cluster-logs.md) за выбранный период и находить сообщения об ошибках.

Включить логирование можно при [создании](../operations/cluster-create.md) или [изменении](../operations/cluster-update.md#change-additional-settings) кластера.

### Monium Metrics {#monitoring-integration}

Monium Metrics собирает и хранит метрики сервисов Yandex Cloud. Во всех кластерах Managed Service for Trino метрики доступны по умолчанию. Графики состояния и работоспособности кластера отображаются на его странице на вкладке **Мониторинг**. Список доступных метрик приведен в [справочнике метрик](../metrics.md).

### Object Storage {#objstorage-integration}

Object Storage — это сервис для хранения данных. Для чтения и записи данных в бакете сервисному аккаунту кластера Managed Service for Trino нужно назначить роль `storage.editor`. Если для хранения метаданных используется кластер Apache Hive™ Metastore, эту роль также нужно назначить сервисному аккаунту кластера Apache Hive™ Metastore.

Способ хранения метаданных зависит от коннектора: например, [коннектор Iceberg](../operations/catalog-create.md#iceberg) поддерживает Apache Hive™ Metastore и REST Catalog. Для использования бакета в качестве [хранилища промежуточных результатов Exchange Manager](retry-policy.md#exchange-manager-storage) кластер Apache Hive™ Metastore не требуется.