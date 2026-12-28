[Документация Yandex Cloud](../../index.md) > [Yandex MetaData Hub](../index.md) > Квоты и лимиты

# Квоты в Yandex MetaData Hub

Для сервиса Yandex MetaData Hub действуют следующие ограничения:

* [_Квоты_](https://console.yandex.cloud/cloud?section=quotas) — организационные ограничения, которые можно изменить по запросу в техническую поддержку.

## Квоты Connection Manager {#connection-manager-quota}


#|
|| Квота | Значение ||
|| Общее количество подключений в облаке 
`connection-manager.totalConnections.count` | 1 000 ||
|#

## Квоты Apache Hive™ Metastore {#metastore-quota}

#|
|| Вид ограничения | Значение ||
|| Количество кластеров в облаке
`managed-metastore.clusters.count` | 10 ||
|| Суммарное количество vCPU для всех кластеров в облаке
`managed-metastore.cpu.count` | 30 ||
|| Суммарный объем RAM для всех кластеров в облаке
`managed-metastore.memory.size` | 60 ГБ ||
|#


Для [высокодоступного кластера](metastore.md#high-availability) Apache Hive™ Metastore лимиты vCPU и RAM учитывают ресурсы всех реплик кластера.


## Квоты Data Catalog {#data-catalog-quota}


Эта функциональность находится на стадии [Preview](../../overview/concepts/launch-stages.md).

#|
|| Квота | Значение ||
|| Общее количество каталогов метаданных в облаке
`data-catalog.datacatalogs.count` | 5 ||
|| Общее количество наборов метаданных в каталоге 
`data-catalog.assets.count` | 100 000 ||
|| Общее количество классификаций в каталоге
`data-catalog.classifications.count` | 1 000 ||
|| Общее количество глоссариев в каталоге
`data-catalog.glossaries.count` | 1 000 ||
|| Общее количество загрузок в каталоге
`data-catalog.ingestions.count` | 100 ||
|| Общее количество источников загрузок в каталоге
`data-catalog.ingestion_sources.count` | 100 ||
|| Общее количество связей между метаданными в каталоге
`data-catalog.lineages.count` | 100 000 ||
|| Общее количество тегов в каталоге
`data-catalog.tags.count` | 1 000 ||
|| Общее количество доменов в каталоге
`data-catalog.domains.count` | 1 000 ||
|| Общее количество терминов в каталоге
`data-catalog.terms.count` | 1 000 ||

|#

Если вам необходимо больше ресурсов, увеличьте квоты одним из способов:

* [Сформируйте запрос на увеличение](https://console.yandex.cloud/cloud?section=quotas).
* Обратитесь в [техническую поддержку](https://center.yandex.cloud/support) и расскажите, какие потребляемые квоты нужно увеличить и на сколько.


Чтобы запросить увеличение квот, вам нужна [роль](../../iam/roles-reference.md#quota-manager-requestoperator) `quota-manager.requestOperator` или выше (`editor` или `admin`) на соответствующее облако или организацию.

Управлять квотами позволяет сервис [Cloud Quota Manager](../../quota-manager/quickstart.md).

_Apache® и [Apache Hive™](https://hive.apache.org/) являются зарегистрированными товарными знаками или товарными знаками Apache Software Foundation в США и/или других странах._