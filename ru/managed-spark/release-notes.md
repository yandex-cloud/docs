---
title: История изменений в {{ msp-full-name }}
description: В разделе представлена история изменений сервиса {{ msp-name }}.
alternate:
  - href: ru/managed-spark/release-notes.md
    type: text/markdown
    title: Markdown version
---

# История изменений в {{ msp-full-name }}


## Декабрь 2026 {#december-2026}

* Добавлена возможность [использовать отдельный сервисный аккаунт для каждого задания](concepts/index.md#service-accounts) в одном кластере.

* В базовых окружениях стала доступна [библиотека OpenLineage](operations/openlineage.md). С ее помощью можно собирать метаданные о выполнении заданий Spark и PySpark, включая сведения о входных и выходных данных.


## Октябрь 2026 {#october-2026}

* Добавлена возможность [изменять подсеть кластера](operations/cluster-update.md#change-subnet) в текущей облачной сети.


* Добавлена возможность использовать [прерываемые хосты](concepts/instance-types.md#preemptible) для исполнителей.


## Август 2026 {#august-2026}

Добавлена возможность использовать [базовые и пользовательские окружения](operations/environment-create.md) с заданными версиями {{ SPRK }} и Python и дополнительными pip- и deb-пакетами.

## Март 2026 {#march-2026}

Добавлены отдельные роли для просмотра и редактирования задач на техническое обслуживание: [managed-spark.maintenanceTask.viewer](security.md#managed-spark-maintenanceTask-viewer), [managed-spark.maintenanceTask.editor](security.md#managed-spark-maintenanceTask-editor).

## Февраль 2026 {#february-2026}

* В консоли управления добавлен раздел [**{{ ui-key.yacloud.mdb.maintenance.title_maintenance }}**](operations/cluster-maintenance.md).
* Добавлена возможность [настроить права доступа к кластеру](operations/cluster-access.md).

## Декабрь 2025 {#december-2025}

* Добавлена возможность [выбирать и обновлять версию {{ SPRK }}](operations/cluster-version-update.md) для кластера.

## Сентябрь 2025 {#september-2025}

* 22 сентября 2025 {{ msp-full-name }} перешел на стадию [General Availability](../overview/concepts/launch-stages.md), и за его использование начала взиматься плата в соответствии с [правилами тарификации](pricing.md).
* Добавлена возможность работать с [заданиями SparkConnect](operations/jobs-sparkconnect.md).

## Август 2025 {#august-2025}

* Сервис {{ msp-full-name }} стал доступен в [регионе](../overview/concepts/region.md) Казахстан.
* Добавлена возможность [изменять настройки кластера {{ SPRK }}](operations/cluster-update.md) после его создания.

## Май 2025 {#may-2025}

* Сервис {{ msp-full-name }} вышел в [Public Preview](../overview/concepts/launch-stages.md).
* Добавлена возможность совершать операции над кластером {{ SPRK }} с помощью [Terraform](tf-ref.md) и [API](api-ref/authentication.md).
