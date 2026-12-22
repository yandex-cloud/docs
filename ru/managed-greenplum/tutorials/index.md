---
title: Сценарии использования {{ mgp-full-name }}
description: Различные сценарии использования {{ mgp-full-name }} в {{ yandex-cloud }}.
alternate:
  - href: ru/managed-greenplum/tutorials/index.md
    type: text/markdown
    title: Markdown version
---

# Практические руководства {{ mgp-name }}

* [{#T}](./data-migration.md)
* [{#T}](./config-server-for-s3.md)
* [{#T}](pxf-named-queries.md)
* [{#T}](./greenplum-to-postgresql.md)
* [{#T}](./greenplum-to-clickhouse.md)
* [{#T}](mmy-to-mgp.md)
* [Выгрузка данных кластера в гибридное хранилище {{ objstorage-full-name }}](yezzey.md)
* [Чтение таблиц Apache Iceberg из {{ objstorage-full-name }} с помощью расширения TEA](tea.md)
* [{#T}](object-storage-to-greenplum.md)
* [{#T}](opensearch-to-greenplum.md)
* [{#T}](./managed-kafka-to-greenplum.md)

## Поставка данных c помощью {{ data-transfer-name }} {#data-transfer}

* [Из {{ KF }} в {{ GP }}](managed-kafka-to-greenplum.md)

Если вы хотите провести миграцию хостов кластера в другую зону доступности, [восстановите кластер из резервной копии](../operations/cluster-backups.md#restore). Во время восстановления укажите нужную зону.

