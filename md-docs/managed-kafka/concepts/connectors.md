[Документация Yandex Cloud](../../index.md) > [Yandex Managed Service for Apache Kafka®](../index.md) > [Концепции](index.md) > Коннекторы

# Коннекторы

Коннекторы — это [встроенные в Managed Service for Apache Kafka®](#supported-connectors) компоненты инструмента Kafka Connect для передачи информации между Apache Kafka® и другими хранилищами данных. Коннектор можно использовать для непрерывной миграции данных в кластер Managed Service for Apache Kafka® или из него.

Задачи коннектора выполняют *воркеры* — процессы-исполнители Kafka Connect. Один воркер может выполнять несколько задач одновременно. Подробнее о Kafka Connect в [документации Apache Kafka®](https://kafka.apache.org/42/kafka-connect/overview/).

Коннектор выполняет следующие функции:

* Подключение к кластеру Managed Service for Apache Kafka® и другим хранилищам данных.
* Чтение и запись данных.
* Управление процессом работы с данными.

Для любого типа коннекторов можно указать:

* Лимит задач — максимальное количество задач, которые коннектор может выполнять одновременно.
* Дополнительные свойства.

Пошаговые инструкции по работе с коннекторами в разделе [Управление коннекторами](../operations/cluster-connector.md).

## Поддерживаемые коннекторы {#supported-connectors}

### MirrorMaker {#mirrormaker}

{% note info %}

В сервисе Managed Service for Apache Kafka® поддержан **MirrorMaker** версии 2.

{% endnote %}

Коннектор **MirrorMaker** используется для межкластерной репликации топиков Apache Kafka®.

Воркер обращается к хостам-брокерам кластера Managed Service for Apache Kafka® и реплицирует топики, указанные в шаблоне фильтрации коннектора. В зависимости от фактора репликации коннектора подключение происходит к одному или нескольким брокерам.

По умолчанию имена топиков в кластере-приемнике имеют вид `<псевдоним_кластера-источника>.<имя_топика>`. Чтобы сохранить исходные имена топиков, создайте коннектор с помощью CLI и [настройте перенос без префиксов](../operations/cluster-connector.md#settings-mm2).

Подробнее о том, как MirrorMaker выполняет перенос данных, в [документации Apache Kafka®](https://kafka.apache.org/42/operations/geo-replication-cross-cluster-data-mirroring/).

### S3 Sink {#s3-sink}

Коннектор **S3 Sink** используется только в качестве приемника для экспорта данных из топиков Apache Kafka® в хранилище S3.

Коннектор периодически запрашивает данные из Apache Kafka® и загружает их в хранилище S3. Данные разделяются на куски (chunks), которые представляют собой файл-объекты S3. Размер каждого такого куска данных зависит от заданного максимального количества записей в нем.

Подробнее о том, как S3 Sink выполняет перенос данных, в [документации коннектора](https://github.com/aiven/s3-connector-for-apache-kafka).

### Iceberg Sink {#iceberg-sink}

Коннектор **Iceberg Sink** передает данные из топиков Apache Kafka® в таблицы Apache Iceberg™.


По умолчанию коннектор работает на хостах-брокерах. При создании коннектора вы можете разместить его на *выделенном хосте*. Настроить [размещение коннектора](../operations/cluster-connector.md#settings-iceberg) можно в консоли управления, с помощью CLI, Terraform или API.

В кластере доступен один выделенный хост. Задачи всех коннекторов на этом хосте выполняет один общий воркер Kafka Connect. Вычислительные ресурсы хоста (vCPU и RAM) изолированы от ресурсов брокеров и [оплачиваются отдельно](../pricing.md#rules-connector-hosts).

Если коннектор работает на выделенном хосте, рекомендуем подключать его к Yandex Object Storage через [сервисный аккаунт](../../iam/concepts/users/service-accounts.md) с доступом к бакету. В этом случае статический ключ доступа не нужен.


Подробнее о том, как Iceberg Sink выполняет перенос данных, в [документации коннектора](https://iceberg.apache.org/docs/nightly/kafka-connect/).

## Примеры использования {#examples}

* [Настройка Kafka Connect для работы с кластером Managed Service for Apache Kafka®](../tutorials/kafka-connect.md)
* [Миграция базы данных из стороннего кластера Apache Kafka®](../tutorials/kafka-connectors.md)
* [Перенос данных между кластерами Managed Service for Apache Kafka® с помощью Yandex Data Transfer](../tutorials/mkf-to-mkf-transfer.md)