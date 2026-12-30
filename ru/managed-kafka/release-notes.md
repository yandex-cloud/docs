---
title: История изменений в {{ mkf-full-name }}
description: В разделе представлена история изменений сервиса {{ mkf-name }}.
alternate:
  - href: ru/managed-kafka/release-notes.md
    type: text/markdown
    title: Markdown version
---

# История изменений в {{ mkf-full-name }}


## Декабрь 2026 {#december-2026}


* Добавлена возможность размещать коннектор [Iceberg Sink](operations/cluster-connector.md#settings-iceberg) на выделенном хосте и подключать его к {{ objstorage-name }} через сервисный аккаунт.



* Добавлена [сервисная роль](security/index.md#managed-kafka-operator) `managed-kafka.operator`, которая позволяет запускать и останавливать кластеры, а также управлять заданиями на техническое обслуживание.


* Добавлена возможность [настраивать моратории на техническое обслуживание](operations/cluster-maintenance.md#manage-maintenance-freeze) кластера.


## Ноябрь 2026 {#november-2026}

* Добавлен [эндпоинт кластера](concepts/network.md#cluster-endpoint) — единый адрес для первоначального подключения, который не зависит от состава хостов-брокеров.
* Добавлена поддержка коннектора MirrorMaker Checkpoint для синхронизации [смещений групп потребителей](concepts/producers-consumers.md#consumer-groups) между кластерами.


* Добавлена возможность [изменять зону доступности отдельного хоста {{ ZK }} или выделенного контроллера {{ kraft-short-name }}](operations/host-migration.md#change-coordination-zones) в существующем кластере.



## Октябрь 2026 {#october-2026}


* При [создании кластера](operations/cluster-create.md) теперь можно выбирать зоны доступности для отдельных хостов {{ ZK }} и {{ kraft-short-name }} независимо от зон хостов-брокеров и размещать несколько хостов в одной зоне.


* Добавлена возможность задавать несколько [окон технического обслуживания](concepts/maintenance.md#maintenance-window) в неделю. Для каждого окна можно указать время начала и длительность, а также разрешить временную недоступность записи.


## Сентябрь 2026 {#september-2026}

Для {{ KF }} 4.x (начиная с версии 4.0) минимальное значение настроек [Log segment bytes](concepts/settings-list.md#settings-log-segment-bytes) на уровне кластера и [Segment bytes](concepts/settings-list.md#settings-topic-segment-bytes) на уровне топика увеличено до 1 048 576 байт (1 МиБ).

## Август 2026 {#august-2026}

Добавлена возможность настраивать [тип временной метки в сообщении](concepts/settings-list.md#settings-log-message-timestamp-type). Настройка задается на уровне кластера, ее можно переопределить на уровне топика.

## Июль 2026 {#july-2026}

Изменилась логика определения статуса здоровья хостов. Если топик или партиция находится в состоянии `UnderMinISR`, содержащий их хост теперь переходит в статус `DEGRADED` вместо `DEAD`. Это точнее отображает состояние хоста.

## Июнь 2026 {#june-2026}

* Добавлена возможность [изменить тип диска](operations/storage-space.md#change-disk-size) хостов-брокеров в [высокодоступном кластере](concepts/ha-cluster.md).
* Добавлена поддержка новых версий {{ KF }} 4.1 и 4.2. Эти версии доступны в окружении `PRODUCTION`. Подробнее об изменениях в [документации {{ KF }}](https://kafka.apache.org/community/downloads/#420).

## Май 2026 {#may-2026}

[Шифрование диска](concepts/storage.md#disk-encryption) пользовательским ключом KMS теперь поддерживается для хостов с локальными SSD-дисками.

## Апрель 2026 {#april-2026}

* Добавлена поддержка коннектора [Iceberg Sink](operations/cluster-connector.md#settings-iceberg).
* Обновлена страница мониторинга кластера: добавлены группы метрик [Disk Metrics Details и Problematic partitions](operations/monitoring.md).
* Для платформы AMD Zen 4 добавлена поддержка хранилища на локальных SSD-дисках.
* Добавлена возможность управлять настройкой брокера `transactional.id.expiration.ms`. Подробнее в разделе [{#T}](concepts/settings-list.md#cluster-settings).


## Март 2026 {#march-2026}

Добавлены отдельные роли для просмотра и редактирования задач на техническое обслуживание: [managed-kafka.maintenanceTask.viewer](security/index.md#managed-kafka-maintenanceTask-viewer), [managed-kafka.maintenanceTask.editor](security/index.md#managed-kafka-maintenanceTask-editor).


## Февраль 2026 {#february-2026}

* Добавлена возможность [получения установленной патч-версии {{ KF }}](operations/cluster-patch-version.md) на кластере.
* Добавлена возможность [настроить права доступа к кластеру](operations/cluster-access.md).

## Декабрь 2025 {#december-2025}

* Добавлена поддержка новой версии {{ KF }} 4.0. Эта версия доступна в окружении `PRODUCTION`. Подробнее об изменениях в [документации {{ KF }}](https://kafka.apache.org/community/downloads/#400).
* Добавлена функция [шифрования диска](concepts/storage.md#disk-encryption) пользовательским ключом KMS.

## Ноябрь 2025 {#november-2025}

Для Kafka UI теперь используется [kafbat UI](https://ui.docs.kafbat.io/).

## Октябрь 2025 {#october-2025}

* Добавлены [метрики](metrics.md): `can_read`, `can_write`, `kafka_topic_partition_low_water_mark`, `kafka_topic_partition_high_water_mark`.
* Добавлены новые [классы хостов](concepts/instance-types.md): AMD Zen 4 и AMD Zen 4 HighFreq.

## Сентябрь 2025 {#september-2025}

* Добавлена новая [сервисная роль](security/index.md#managed-kafka-interface-user) `managed-kafka.interfaceUser`, которая позволяет использовать веб-интерфейс {{ kafka-ui }}.
* Добавлена возможность выбора сервиса координации при создании кластера:
   * {{ ZK }} (на отдельных хостах);
   * {{ kraft-short-name }} (комбинированный режим);
   * {{ kraft-short-name }} (на отдельных хостах).
* Поддержано использование {{ ZK }} в кластерах с версиями 3.6 — 3.9 (включительно).

## Август 2025 {#august-2025}

* [Встроенная поддержка веб-интерфейса {{ kafka-ui }}](concepts/kafka-ui.md) стала доступна в [регионе](../overview/concepts/region.md) Казахстан.
* Добавлены новые [роли пользователей](concepts/account-roles.md) для управления ресурсами кластера {{ KF }}: `ACCESS_ROLE_TOPIC_PRODUCER`, `ACCESS_ROLE_TOPIC_CONSUMER`, `ACCESS_ROLE_SCHEMA_READER`, `ACCESS_ROLE_SCHEMA_WRITER`.
* Добавлена [возможность миграции](tutorials/zk-kraft-kafka-migration.md) с хостов {{ ZK }} на {{ kraft-short-name }}.
* Добавлена возможность синхронизации данных из топиков {{ KF }} в бакет {{ objstorage-name }} без использования интернета.
* Изменился лимит по объему данных на брокере при использовании хранилища на сетевых SSD-дисках — 32 768 ГБ.

## Июль 2025 {#july-2025}

* Добавлена [встроенная поддержка веб-интерфейса {{ kafka-ui }}](concepts/kafka-ui.md) для кластера.
* Добавлена [политика обновления версий](concepts/update-policy.md).
* Добавлена новая [роль пользователя](concepts/account-roles.md) для управления топиками: `ACCESS_ROLE_TOPIC_ADMIN`.

## Май 2025 {#may-2025}

В консоли управления добавлен раздел [**{{ ui-key.yacloud.mdb.maintenance.title_maintenance }}**](operations/cluster-maintenance.md).

## Март 2025 {#mar-2025}

* Добавлена поддержка новых версий {{ KF }} 3.7, 3.8 и 3.9. Эти версии доступны в окружении `PRODUCTION`. Подробнее об изменениях в [документации {{ KF }}](https://kafka.apache.org/community/downloads/).
* С 1 марта 2025 года прекращена поддержка {{ KF }} версий 2.8, 3.0, 3.1, 3.2 и 3.3. Создать кластер с этими версиями невозможно.

## Июль 2024 {#jul-2024}

Добавлено автоматическое увеличение размера диска. В [настройках кластера](./operations/cluster-update.md) пользователь может задать порог заполненности дискового хранилища и максимальное значение размера диска. При достижении порогового значения размер диска будет автоматически увеличиваться фиксированными шагами до максимального значения. Настройку можно задать для незамедлительного увеличения размера диска или для увеличения в ближайшее окно обслуживания.

## Март 2024 {#mar-2024}

Добавлена возможность [замены зоны доступности](./operations/host-migration.md) для кластеров {{ mkf-name }}.

## IV квартал 2023 {#q4-2023}

Новая версия {{ KF }} 3.5.1 доступна в окружении `PRODUCTION`. Подробнее об изменениях в [документации {{ KF }} 3.5.0](https://archive.apache.org/dist/kafka/3.5.0/RELEASE_NOTES.html) и [документации {{ KF }} 3.5.1](https://archive.apache.org/dist/kafka/3.5.1/RELEASE_NOTES.html).

## II квартал 2023 {#q2-2023}

Новая версия {{ KF }} 3.4 доступна в окружении `PRODUCTION`. Подробнее об изменениях в [документации {{ KF }}](https://archive.apache.org/dist/kafka/3.4.0/RELEASE_NOTES.html).

## I квартал 2023 {#q1-2023}

Новая версия {{ KF }} 3.3 доступна в окружении `PRODUCTION`.

## IV квартал 2022 {#q4-2022}

* Добавлена поддержка настройки [Sasl enabled mechanisms](concepts/settings-list.md#settings-sasl-enabled-mechanisms), позволяющей задать доступные при подключении к кластеру механизмы шифрования.
* Для пользователей с ролью `admin` добавлена возможность удалять группы потребителей (consumer groups).
* Коннектор [S3 Sink](concepts/connectors.md#s3-sink) теперь доступен в CLI.

## III квартал 2022 {#q3-2022}

* Добавлена поддержка управления коннекторами в CLI с помощью команды `{{ yc-mdb-kf }} connector` и коннекторами типа MirrorMaker с помощью команды `{{ yc-mdb-kf }} connector-mirrormaker`.
* Ускорены операции по изменению прав пользователей при большом количестве топиков.
* Добавлена поддержка [настроек](concepts/settings-list.md#cluster-settings) `Message max bytes`, `Offsets retention minutes`, `Replica fetch max bytes` и `Ssl cipher suites`.
* Добавлена возможность создания кластера на локальных дисках на платформе Intel Ice Lake.
* Исправлен расчет метрики `kafka_group_topic_partition_lag`.  Подробнее в [справочнике метрик](metrics.md). 
* Новая версия {{ KF }} 3.2 доступна в окружении `PRODUCTION`.

## II квартал 2022 {#q2-2022}

* Доступен новый коннектор: [S3 Sink](concepts/connectors.md#s3-sink).
* Новая версия {{ KF }} 3.1 доступна в окружениях `PRESTABLE` и `PRODUCTION`.
* Добавлена возможность загружать SSL-сертификат для соединения с кластером через коннектор MirrorMaker.
* Добавлена поддержка офлайн-обслуживания.
* Добавлена возможность изменять настройку публичного доступа в CLI.
* Запрещено использование флага `preallocate`, провоцирующего `CorruptRecordException` (смотрите тикет [KAFKA-13664](https://issues.apache.org/jira/browse/KAFKA-13664)).
* Добавлена поддержка стандартного сжатия (zstd) для реестра схем (schema registry).

## I квартал 2022 {#q1-2022}

Доступна новая версия {{ KF }} 3.0.
