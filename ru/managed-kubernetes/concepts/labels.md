---
title: Метки в {{ managed-k8s-name }}
description: Виды меток в {{ managed-k8s-name }}, их связь с ресурсами {{ yandex-cloud }} и использование в детализации расходов.
alternate:
  - href: ru/managed-kubernetes/concepts/labels.md
    type: text/markdown
    title: Markdown version
---

# Метки в {{ managed-k8s-name }}

_Метка_ — это пара «ключ — значение», которую используют для группировки и маркировки ресурсов.

{{ managed-k8s-name }} поддерживает два вида меток:

* [Облачные метки](#cloud-labels) — метки ресурсов {{ yandex-cloud }} для их логической группировки и отслеживания расходов.
* [{{ k8s }}-метки](#k8s-labels) — метки объектов {{ k8s }} для их группировки и распределения подов по узлам.

## Облачные метки {#cloud-labels}

[Облачные метки](../../resource-manager/concepts/labels.md) используются для логического разделения и маркировки ресурсов. Например, с помощью облачных меток можно [следить за расходами](#billing-details) на различные группы узлов.

### Метки кластера {#cloud-labels-cluster}

С помощью [облачных меток](../../resource-manager/concepts/labels.md) можно разделять кластеры {{ k8s }} по логическим группам. Подробнее читайте в разделе [Изменение кластера](../operations/kubernetes-cluster/kubernetes-cluster-update.md#manage-label).

{% cut "Ограничения в именах и значениях меток" %}

{% include [label-restrictions](../../_includes/managed-kubernetes/cloud-labels-restrictions-cluster.md) %}

{% endcut %}

{% note info %}

Кластеру нельзя назначить [{{ k8s }}-метки](#k8s-labels).

{% endnote %}

### Метки группы узлов и связанных ресурсов {#cloud-labels-node}

Облачные метки [группы узлов](./index.md#node-group) и ее виртуальных машин задаются отдельно:

#|
|| **Ресурс** | **Параметр {{ yandex-cloud }} CLI** | **Параметр {{ TF }}** | **Параметр API** ||
|| Группа узлов | `--labels` | `labels` | `labels` ||
|| ВМ в группе узлов | `--template-labels` | `instance_template.labels` | `nodeTemplate.labels` ||
|#

Пользовательские облачные метки группы узлов передаются связанной [группе ВМ](../../compute/concepts/instance-groups/index.md), но не копируются автоматически на отдельные ВМ и их загрузочные диски. Чтобы группировать расходы по пользовательским меткам, назначьте метки самим ВМ и дискам. Об управлении метками группы узлов и ее ВМ читайте в разделе [Изменение группы узлов](../operations/node-group/node-group-update.md#manage-label).

Метки ВМ, заданные через `--template-labels`, также не копируются на их загрузочные диски.

Для автоматического копирования меток группы узлов на ВМ и их загрузочные диски используйте решение [yc-k8s-labels-duplicator](https://github.com/yandex-cloud-examples/yc-k8s-labels-duplicator). Решение разворачивает функцию {{ sf-name }}, которая запускается по расписанию и автоматически копирует пользовательские метки групп узлов на связанные ресурсы.

{% cut "Ограничения в именах и значениях меток группы узлов" %}

{% include [label-restrictions](../../_includes/managed-kubernetes/cloud-labels-restrictions-nodes.md) %}

{% endcut %}

Для меток ВМ действуют другие ограничения. Ключ может содержать строчные буквы латинского алфавита, цифры и символы `-_./@`. Длина ключа — от 1 до 63 символов, первый символ — буква. Максимальная длина значения — 128 символов. Значение может быть пустым. В шаблоне ВМ можно задать не более 32 меток.

### Автоматические метки ресурсов {#cloud-labels-infra}

{{ managed-k8s-name }} добавляет облачные метки, которые связывают инфраструктурные ресурсы с объектами {{ k8s }}. Для группы узлов создаются группа ВМ и входящие в нее виртуальные машины. При динамическом выделении постоянного тома (`PersistentVolume`) драйвером {{ managed-k8s-name }} создается диск или файловое хранилище {{ compute-name }} в зависимости от класса хранилищ, а для ресурса `Service` типа `LoadBalancer` — сетевой балансировщик {{ network-load-balancer-name }}.

#|
|| **Ресурс** | **Автоматические метки** ||
|| ВМ и группа ВМ |

* `managed-kubernetes-cluster-id` — идентификатор кластера.
* `managed-kubernetes-node-group-id` — идентификатор группы узлов {{ managed-k8s-name }}.

||
|| Диск, созданный для `PersistentVolume` |

* `managed-kubernetes-cluster-id` — идентификатор кластера.
* `managed-kubernetes-volume-name` — имя `PersistentVolume`.
* `managed-kubernetes-pvc-name` — имя `PersistentVolumeClaim`.
* `managed-kubernetes-pvc-namespace` — пространство имен `PersistentVolumeClaim`.

||
|| Файловое хранилище, созданное для `PersistentVolume` |

* `managed-kubernetes-cluster-id` — идентификатор кластера.
* `managed-kubernetes-volume-name` — имя `PersistentVolume`.

||
|| Сетевой балансировщик {{ network-load-balancer-name }}, созданный для `Service` |

* `cluster-name` — идентификатор кластера.
* `service-name` — имя ресурса `Service`.
* `service-namespace` — пространство имен ресурса `Service`.
* `service-uid` — UID ресурса `Service`.

||
|#

Загрузочные диски ВМ не получают перечисленные автоматические метки. Набор меток балансировщиков {{ alb-name }}, создаваемых контроллерами Ingress или Gwin, зависит от контроллера и отличается от меток {{ network-load-balancer-name }}.

## Метки {{ k8s }} {#k8s-labels}

[{{ k8s }}-метки]({{ k8s-docs }}/concepts/overview/working-with-objects/labels/) используются для группировки объектов {{ k8s }} и [распределения подов по узлам кластера](https://kubernetes.io/docs/tasks/configure-pod-container/assign-pods-nodes). Чтобы задать метки узлов, используйте параметр `--node-labels` в {{ yandex-cloud }} CLI или `node_labels` в {{ TF }}.

При назначении {{ k8s }}-меток указывайте характеристики узлов, по которым вы будете группировать объекты. Примеры {{ k8s }}-меток приведены в [документации {{ k8s }}]({{ k8s-docs }}/concepts/overview/working-with-objects/labels/#причины-использования).

Для каждого объекта можно задать набор {{ k8s }}-меток `ключ: значение`. Ключи меток в пределах одного объекта должны быть уникальными.

{% include [k8s-labels-restrictions-nodes](../../_includes/managed-kubernetes/k8s-labels-restrictions-nodes.md) %}

Вы можете управлять {{ k8s }}-метками через интерфейсы {{ yandex-cloud }} и [API {{ k8s }}]({{ k8s-docs }}/concepts/overview/kubernetes-api). При управлении метками через API {{ k8s }} учитывайте следующие ограничения:

* {{ k8s }}-метки, добавленные через API {{ k8s }}, могут быть потеряны при [обновлении или изменении групп узлов](../operations/node-group/node-group-update.md): часть узлов пересоздается с другим именем, а часть старых — удаляется.
* Если {{ k8s }}-метки заданы в настройках группы узлов через интерфейсы {{ yandex-cloud }}, удаляйте их в этих же настройках. Удаление метки с отдельного узла через API {{ k8s }} не меняет настройки группы: метка может появиться снова при синхронизации или пересоздании узла.

{% note warning %}

Чтобы избежать потери меток, используйте интерфейсы {{ yandex-cloud }}.

{% endnote %}

Как добавлять или удалять {{ k8s }}-метки, читайте в разделе [{#T}](../operations/node-group/node-label-management.md). {{ k8s }}-метки могут использоваться одновременно с облачными метками узлов.

## Как использовать метки в детализации расходов {#billing-details}

Облачные метки отображаются в детализации расходов. С их помощью можно определить расходы на конкретный кластер или группу узлов, а также отследить стоимость дисков, созданных для объектов `PersistentVolume` кластера.

Чтобы получить поресурсную детализацию расходов, дополненную облачными метками, экспортируйте [расширенную детализацию](../../billing/operations/get-folder-report.md#format).

{% note info %}

{{ k8s }}-метки не попадают в выгрузки {{ billing-name }}. Для отслеживания расходов используйте облачные метки.

{% endnote %}
