---
alternate:
  - href: ru/managed-trino/concepts/impersonation.md
    type: text/markdown
    title: Markdown version
---
# Имперсонация в {{ mtr-name }}

_Имперсонацией_ в {{ mtr-name }} называется выполнение кластером {{ TR }} действий с пользовательскими ресурсами от имени сервисного аккаунта.

По умолчанию кластер {{ TR }} не имеет прав доступа к пользовательским ресурсам. Чтобы обеспечить доступ к ним, [создайте сервисный аккаунт](../../iam/operations/sa/create.md#create-sa) с нужными ролями и привяжите его к кластеру {{ TR }} при [создании](../operations/cluster-create.md#create-cluster) или [изменении](../operations/cluster-update.md#change-sa) кластера. После этого [координатор](index.md#coordinator) и [воркеры](index.md#workers) смогут аутентифицироваться от имени сервисного аккаунта. Например, аутентификация в хранилище {{ objstorage-name }} для [коннекторов](index.md#connector) Hive, Iceberg и Delta Lake выполняется от имени сервисного аккаунта кластера.

Благодаря имперсонации кластер {{ TR }} поддерживает интеграцию с другими сервисами {{ yandex-cloud }}. Среди них [{{ monium-logs-name }}](../../monium/logs/logs-explorer.md), [{{ metrics-name }}](../../monium/metrics/overview.md), [{{ connection-manager-full-name }}](../../metadata-hub/concepts/connection-manager.md) и [{{ objstorage-full-name }}](../../storage/concepts/index.md).

Назначьте сервисному аккаунту роль [managed-trino.integrationProvider](../security.md#managed-trino-integrationProvider) на каталог {{ yandex-cloud }}, в котором находится кластер. Эта роль позволяет кластеру отправлять метрики и логи в {{ monium-name }}. Дополнительно назначать роль [monium.logs.writer](../../monium/security/index.md#monium-logs-writer) не нужно.

Дополнительные роли зависят от того, к каким ресурсам обращается кластер.

* Для {{ connection-manager-name }} — [connection-manager.user](../../metadata-hub/security/connection-manager-roles.md#connection-manager-user) на подключение и [lockbox.payloadViewer](../../lockbox/security/index.md#lockbox-payloadViewer) на [секрет](../../metadata-hub/concepts/secret.md) этого подключения в {{ lockbox-full-name }}.
* Для чтения и записи данных в вашем бакете {{ objstorage-name }} — [storage.editor](../../storage/security/index.md#storage-editor) на бакет.

## Доступные для интеграции сервисы {#services}

### {{ connection-manager-name }} {#connection-manager-integration}

{{ connection-manager-name }} — это сервис управления параметрами подключений к пользовательским инсталляциям баз данных с безопасным хранением паролей к ним. Если в [каталоге](index.md#catalog) кластера {{ mtr-name }} указан тип подключения **Connection Manager**, сервисный аккаунт кластера получает параметры подключения (сетевые адреса, порты, зашифрованные имя и пароль пользователя) по его идентификатору в {{ connection-manager-name }}.

### {{ monium-logs-name }} {#cloud-logging-integration}

{{ monium-logs-name }} — сервис для сбора, хранения и анализа логов приложений и ресурсов {{ yandex-cloud }}. В нем можно [просматривать логи кластера](../operations/cluster-logs.md) за выбранный период и находить сообщения об ошибках.

Включить логирование можно при [создании](../operations/cluster-create.md) или [изменении](../operations/cluster-update.md#change-additional-settings) кластера.

### {{ metrics-name }} {#monitoring-integration}

{{ metrics-name }} собирает и хранит метрики сервисов {{ yandex-cloud }}. Во всех кластерах {{ mtr-name }} метрики доступны по умолчанию. Графики состояния и работоспособности кластера отображаются на его странице на вкладке **{{ ui-key.yacloud.mdb.cluster.switch_monitoring }}**. Список доступных метрик приведен в [справочнике метрик](../metrics.md).

### {{ objstorage-name }} {#objstorage-integration}

{{ objstorage-name }} — это сервис для хранения данных. Для чтения и записи данных в бакете сервисному аккаунту кластера {{ mtr-name }} нужно назначить роль `storage.editor`. Если для хранения метаданных используется кластер {{ metastore-full-name }}, эту роль также нужно назначить сервисному аккаунту кластера {{ metastore-name }}.

Способ хранения метаданных зависит от коннектора: например, [коннектор Iceberg](../operations/catalog-create.md#iceberg) поддерживает {{ metastore-name }} и REST Catalog. Для использования бакета в качестве [хранилища промежуточных результатов Exchange Manager](retry-policy.md#exchange-manager-storage) кластер {{ metastore-name }} не требуется.
