---
title: Практические руководства {{ objstorage-full-name }}
description: На странице представлен список практических руководств {{ objstorage-name }}.
alternate:
  - href: ru/storage/tutorials/index.md
    type: text/markdown
    title: Markdown version
---

# Практические руководства {{ objstorage-name }}

В этом разделе собраны практические руководства по использованию {{ objstorage-name }} для хостинга сайтов, резервного копирования, работы с данными и других задач. {#other}


## Хостинг сайтов и веб-приложений {#hosting}

* [{#T}](./static/index.md)
* [{#T}](./gatsby-static-website.md)
* [{#T}](cdn-hosting/index.md)
* [{#T}](./cdn-storage-integration/index.md)
* [{#T}](integrate-nextcloud/index.md)
* [{#T}](./ghost-cms-cloudapp.md)
* [{#T}](./wordpress-cloudapp.md)
* [{#T}](./wordpress-ha-cloudapp.md)



## Резервное копирование {#backup}

* [Обзор](storage-backup-overview.md)
* [{#T}](./storage-backup-aws-s3-sync.md)
* [{#T}](./storage-backup-rclone.md)
* [{#T}](./backup-with-veeam.md)
* [{#T}](./storage-backup-geesefs.md)
* [{#T}](./object-storage-duplicati.md)
* [{#T}](./kubernetes-backup.md)
* [{#T}](./object-storage-cloudberry.md)
* [{#T}](./backup-with-bacula.md)
* [{#T}](./object-storage-veritas.md)


## Сбор и анализ логов {#logs}

* [{#T}](./server-logs.md)
* [{#T}](./user-agent-statistics.md)


* [{#T}](./search-events-audit-logs/index.md)


* [{#T}](./storage-logs-analysis.md)


* [{#T}](./server-logs-yq.md)
* [{#T}](./log-ingestion.md)
* [{#T}](search-events-bucket.md)
* [{#T}](./export-logs-to-arcsight.md)
* [{#T}](./replicate-logs-to-storage.md)
* [{#T}](./replicate-logs-to-storage-via-data-streams.md)
* [{#T}](./export-logs-to-splunk.md)
* [{#T}](search-events-query.md)



## Разработка и развертывание приложений {#applications}

* [{#T}](./telegram-bot-serverless/index.md)
* [{#T}](./serverless-url-shortener/index.md)
* [{#T}](./blue-green-canary-deployment.md)
* [{#T}](video-converting-queue/index.md)
* [{#T}](./alice-shareable-todolist.md)
* [{#T}](prefetch.md)
* [{#T}](./api-gw-integration.md)
* [{#T}](./java-servlet-todo-list.md)
* [{#T}](./websocket-app.md)
* [{#T}](jwt-authorizer-firebase.md)



## Безопасность и управление доступом {#security}

* [{#T}](./server-side-encryption.md)
* [{#T}](./storage-vpc-access.md)
* [{#T}](./static-key-in-lockbox/index.md)


## Работа с файловыми системами {#file-systems}

* [{#T}](./s3-disk-connect.md)


* [{#T}](./data-processing-init-actions-geesefs.md)


## Перенос данных и интеграция с базами данных {#data-transfer}


* [{#T}](./bucket-to-bucket.md)


* [{#T}](./clickhouse-hybrid-storage.md)
* [{#T}](./mpg-to-objstorage.md)
* [{#T}](./greenplum-yezzey.md)


* [{#T}](./data-transfer-direct-to-mch.md)
* [{#T}](./yds-obj-migration.md)


* [{#T}](./object-storage-to-postgresql.md)
* [{#T}](./mmy-objs-migration.md)
* [{#T}](./opensearch-to-object-storage.md)
* [{#T}](./ydb-to-object-storage.md)
* [{#T}](./object-storage-to-greenplum.md)
* [{#T}](./object-storage-to-clickhouse.md)
* [{#T}](./objs-mmy-migration.md)
* [{#T}](bigquery-to-clickhouse.md)
* [{#T}](./object-storage-to-ydb.md)

## Обработка и анализ данных {#data-analysis}

* [{#T}](./billing-resource-detailing.md)


* [{#T}](./copy-files-from-object-storage.md)
* [{#T}](./s3-data-processing-ch.md)
* [{#T}](./yq-storage.md)


* [{#T}](mgp-config-server-for-s3.md)


* [{#T}](airflow-auto-tasks.md)
* [{#T}](./dp-mch-data-exchange.md)


* [{#T}](spark-objstorage-integration.md)
* [{#T}](spark-without-hive.md)


* [{#T}](./sqoop-mmy.md)
* [{#T}](./sqoop-mpg.md)
* [{#T}](yq-federative-queries.md)
* [{#T}](./data-from-yandex-query-visualization.md)
* [{#T}](./object-storage-trino-iceberg-lakehouse.md)



## Машинное обучение и искусственный интеллект {#machine-learning}

* [{#T}](./s3-to-datasphere.md)
* [{#T}](./batch-recognition-stt.md)
* [{#T}](vision-ocrrecognizer-storage.md)
* [{#T}](archive-from-vision-to-object-storage.md)
* [{#T}](./mlflow-datasphere.md)



## Управление инфраструктурой с {{ TF }} {#infrastructure}

* [{#T}](./terraform-state-storage.md)
* [{#T}](./terraform-state-lock.md)


#### Полезные ссылки {#see-also}

* [Вебинар: как с помощью {{ cdn-name }} и {{ objstorage-name }} разгрузить высоконагруженную инфраструктуру](https://yandex.cloud/ru/events/1489?utm_source=docs&utm_medium=yandex&utm_campaign=infra&utm_content=vebinar&utm_term=cdns3)
