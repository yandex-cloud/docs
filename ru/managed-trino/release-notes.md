---
title: История изменений в {{ mtr-full-name }}
description: В разделе представлена история изменений сервиса {{ mtr-name }}.
alternate:
  - href: ru/managed-trino/release-notes.md
    type: text/markdown
    title: Markdown version
---

# История изменений в {{ mtr-full-name }}


## Декабрь 2026 {#december-2026}

Опубликована [политика поддержки версий {{ TR }}](concepts/versions.md). После перехода версии в статус `DEPRECATED` у пользователей есть 90 календарных дней, чтобы самостоятельно обновить кластер.


## Октябрь 2026 {#october-2026}

Добавлена возможность [изменять подсеть кластера](operations/cluster-update.md#change-subnet) в текущей облачной сети.

## Сентябрь 2026 {#september-2026}

* Доступна новая версия {{ TR }} [483](https://trino.io/docs/current/release/release-483.html).
* Для кластеров {{ mtr-name }} доступны хосты на новой [платформе v4a](concepts/instance-types.md#amd-zen4) (AMD Zen 4).
* [Коннектор](concepts/greenplum-connector.md) {{ GP }}/Cloudberry перешел в стадию General Availability.

## Июль 2026 {#july-2026}

* Добавлена возможность выбирать [тип хранилища для Exchange Manager](concepts/retry-policy.md#exchange-manager-storage) при создании и изменении кластера: служебный бакет {{ mtr-name }} или пользовательский бакет {{ objstorage-name }}.

## Май 2026 {#may-2026}

[Доступен новый коннектор](concepts/greenplum-connector.md): {{ GP }}/Cloudberry.

## Апрель 2026 {#april-2026}

* Добавлена поддержка приватного доступа к кластеру через [сервисное подключение](concepts/network.md#private-endpoint).
* Добавлена возможность [настраивать группы безопасности](operations/connect.md#configuring-security-groups) для подключения к кластеру, в том числе при работе с коннектором {{ GP }}.

## Март 2026 {#march-2026}

* Добавлены отдельные роли для просмотра и редактирования задач на техническое обслуживание: [managed-trino.maintenanceTask.viewer](security.md#managed-trino-maintenanceTask-viewer), [managed-trino.maintenanceTask.editor](security.md#managed-trino-maintenanceTask-editor).
* Для коннектора Iceberg поддержан тип `REST Catalog`. В консоли управления при работе с коннектором Iceberg теперь доступна настройка подключения **Тип Metastore**: Hive Metastore и REST Metastore.
* В консоли управления обновлен интерфейс для выбора подключений через {{ connection-manager-name }}.
* Добавлена возможность настраивать ресурсные группы через консоль управления.
* Для коннекторов добавлены варианты дополнительных настроек.
* Для коннектора Hudi добавлена возможность управления `VIEW` (представлением): создание, изменение, удаление.

## Февраль 2026 {#february-2026}

* Добавлена возможность [настроить права доступа к кластеру](operations/cluster-access.md).
* Добавлена возможность изменить настройки выполнения запросов при [создании](operations/cluster-create.md) и [изменении](operations/cluster-update.md#change-query-params) кластера.

## Ноябрь 2025 {#november-2025}

* [Доступен новый коннектор](concepts/index.md#connector): {{ MY }}.
* Добавлена возможность загрузить пользовательские сертификаты (параметры TLS) при [создании](operations/cluster-create.md) и [изменении](operations/cluster-update.md#change-additional-settings) кластера.
* Доступна новая версия {{ TR }} [476](https://trino.io/docs/current/release/release-476.html).

## Октябрь 2025 {#october-2025}

* [Доступен новый коннектор](concepts/index.md#connector): Hudi.
* Добавлена возможность настраивать правила доступа к объектам:
   * каталог {{ TR }};
   * схема;
   * таблица;
   * функция;
   * процедура;
   * запрос;
   * свойства сессии каталога;
   * системные свойства сессии.

## Сентябрь 2025 {#september-2025}

Добавлена возможность выбора версии {{ TR }} при [создании](operations/cluster-create.md) и [изменении](operations/cluster-version-update.md#update) кластера.

## Август 2025 {#august-2025}

Добавлена возможность [работать с каталогами в кластере {{ TR }}](operations/index.md#catalogs) с помощью методов [REST](api-ref/Catalog/index.md) и вызова [gRPC](api-ref/grpc/Catalog/index.md).

## Июль 2025 {#july-2025}

* 21 июля 2025 {{ mtr-name }} перешел на стадию [General Availability](../overview/concepts/launch-stages.md), и за его использование начала взиматься плата в соответствии с [правилами тарификации](pricing.md).
* Добавлена возможность [получать подробную информацию об операции для кластера](operations/cluster-list.md).
* Добавлена возможность [получать список каталогов {{ TR }} в кластере](operations/catalog-list.md#list-catalogs).

## Июнь 2025 {#june-2025}

* Поддержано [отказоустойчивое выполнение запросов в кластере](concepts/retry-policy.md).
* Добавлена возможность совершать операции над кластером и каталогами {{ TR }} с помощью [CLI {{ yandex-cloud }}](../cli/cli-ref/managed-trino/cli-ref/index.md), [{{ TF }}](tf-ref.md).

## Май 2025 {#may-2025}

* [Доступен новый коннектор](concepts/index.md#connector): MS SQL Server.
* В консоли управления добавлен раздел [**{{ ui-key.yacloud.mdb.maintenance.title_maintenance }}**](operations/cluster-maintenance.md).

## Апрель 2025 {#april-2025}

* Сервис {{ mtr-full-name }} вышел в [Public Preview](../overview/concepts/launch-stages.md).
* [Доступен новый коннектор](concepts/index.md#connector): Oracle.
* Добавлена интеграция с {{ connection-manager-full-name }}.
* Добавлена возможность совершать операции над кластером {{ TR }} с помощью [API](api-ref/authentication.md).
