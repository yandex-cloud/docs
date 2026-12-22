---
title: Управление доступом в {{ monium-full-name }}
description: Управление доступом в сервисе мониторинга, который позволяет собирать и хранить метрики, а также отображать их в виде графиков на дашбордах — {{ monium-full-name }}. Чтобы разрешить доступ к ресурсам сервиса {{ monium-name }}, назначьте пользователю нужные роли из приведенного списка.
alternate:
  - href: ru/monium/security/index.md
    type: text/markdown
    title: Markdown version
---

# Управление доступом в {{ monium-name }}

{% include [operate-via-roles-paragraph](../../_includes/iam/operate-via-roles-paragraph.md) %}

Чтобы разрешить доступ к ресурсам {{ monium-full-name }}, назначьте [роли](#roles-list) аккаунту на Яндексе, [сервисному аккаунту](../../iam/concepts/users/service-accounts.md), [федеративным](../../iam/concepts/users/accounts.md#saml-federation) или [локальным](../../iam/concepts/users/accounts.md#local) пользователям, [группе пользователей](../../organization/operations/manage-groups.md), [системной группе](../../iam/concepts/access-control/system-group.md) или [публичной группе](../../iam/concepts/access-control/public-group.md).

По умолчанию роль действует на весь проект. Для чтения и записи метрик, а также для чтения трейсов можно назначить роль на [отдельные ресурсы проекта](#granular-access).

Проект [наследует роли](../../resource-manager/concepts/resources-hierarchy.md#access-rights-inheritance), назначенные на родительский каталог или облако. Права по всем назначениям складываются. Если у пользователя уже есть доступ ко всему проекту, назначение роли на шард не ограничит этот доступ.

Для записи телеметрии из приложений и агентов можно использовать [ключи приложений](application-keys.md). Каждый ключ разрешает запись выбранных типов телеметрии только в один проект.

Чтобы скрыть отдельные значения в доступных пользователю спанах, настройте [чувствительные атрибуты спанов](../traces/operations/sensitive-attributes.md).


## Доступ к отдельным ресурсам проекта {#granular-access}

Роли [monium.metrics.reader](#monium-metrics-reader), [monium.metrics.writer](#monium-metrics-writer) и [monium.traces.reader](#monium-traces-reader) можно назначить не только на проект, но и на отдельный кластер, сервис или шард.

#|
|| **Ресурс** | **Область действия роли** ||
|| Проект | Все шарды проекта ||
|| Кластер | Все сервисы в выбранном кластере ||
|| Сервис | Выбранный сервис во всех кластерах проекта ||
|| [Шард](../collector/shard.md) | Один сервис в одном кластере ||
|#

Например, чтобы открыть доступ только к метрикам сервиса `checkout` в кластере `production`, назначьте роль `monium.metrics.reader` на шард. Если назначить роль на сервис и кластер по отдельности, пользователь сможет читать все метрики сервиса `checkout` и все метрики кластера `production`.

При [записи метрик](../operations/metric/add.md) {{ monium-name }} проверяет право на запись в целевой шард, а при [просмотре трейса](../traces/operations/trace-view.md) — право на чтение каждого спана.


### Проверка прав при чтении метрик и поиске трейсов {#granular-query-authorization}

При чтении метрик и [поиске трейсов и спанов](../traces/operations/traces-explorer.md) в проекте уровень проверки прав зависит от [селекторов](../concepts/querying.md#expressions) `service` и `cluster`. Имя сервиса или кластера считается неточным, если оно пропущено или задано маской.

#|
|| **Какие имена указаны точно** | **Пример условий в запросе** | **На что нужны права** ||
|| Сервис и кластер | `service="checkout", cluster="production"` | На шард ||
|| Только сервис | `service="checkout", cluster="prod*"` | На сервис ||
|| Только кластер | `cluster="production"` | На кластер ||
|| Ни сервис, ни кластер | `service="*", cluster="*"` | На проект ||
|#

Точные имена можно перечислить через `|`. Для каждого ресурса нужны права на уровне, указанном в таблице. Например, для `service="checkout|billing"` без `cluster` нужны права на оба сервиса.

Если точно заданы и сервисы, и кластеры, {{ monium-name }} проверяет права на каждую пару «сервис — кластер». Запрос с `service="checkout", cluster="staging|production"` завершится ошибкой, если недоступен хотя бы один из двух шардов. Если заменить `production` на маску `prod*`, понадобятся права на весь сервис `checkout`.

Если при чтении метрик одному набору селекторов соответствует больше 500 ресурсов, {{ monium-name }} проверяет права на более высоком уровне. При превышении лимита на уровне проектов запрос завершится ошибкой.


## Какие роли действуют в сервисе {#roles-list}

{% cut "Роли алертинга" %}

{% include [monium-alerts](../../_mermaid/roles/monium-alerts.md) %}

{% endcut %}

{% cut "Роли телеметрии" %}

{% include [monium-telemetry](../../_mermaid/roles/monium-telemetry.md) %}

{% endcut %}

{% cut "Роли конфигурации и визуализации" %}

{% include [monium-dashboards](../../_mermaid/roles/monium-dashboards.md) %}

{% endcut %}

Для управления правами доступа в {{ monium-name }} можно использовать как сервисные, так и примитивные роли.

### Сервисные роли {#service-roles}

#### monium.alerts.viewer {#monium-alerts-viewer}

{% include [monium.alerts.viewer](../../_roles/monium/alerts/viewer.md) %}

#### monium.alerts.editor {#monium-alerts-editor}

{% include [monium.alerts.editor](../../_roles/monium/alerts/editor.md) %}

#### monium.channels.viewer {#monium-channels-viewer}

{% include [monium.channels.viewer](../../_roles/monium/channels/viewer.md) %}

#### monium.channels.editor {#monium-channels-editor}

{% include [monium.channels.editor](../../_roles/monium/channels/editor.md) %}

#### monium.contextLinks.viewer {#monium-contextlinks-viewer}

{% include [monium.contextLinks.viewer](../../_roles/monium/contextLinks/viewer.md) %}

#### monium.contextLinks.editor {#monium-contextLinks-editor}

{% include [monium.contextLinks.editor](../../_roles/monium/contextLinks/editor.md) %}

#### monium.quickLinks.viewer {#monium-quickLinks-viewer}

{% include [monium.quickLinks.viewer](../../_roles/monium/quickLinks/viewer.md) %}

#### monium.quickLinks.editor {#monium-quickLinks-editor}

{% include [monium.quickLinks.editor](../../_roles/monium/quickLinks/editor.md) %}

#### monium.dashboards.viewer {#monium-dashboards-viewer}

{% include [monium.dashboards.viewer](../../_roles/monium/dashboards/viewer.md) %}

#### monium.dashboards.editor {#monium-dashboards-editor}

{% include [monium.dashboards.editor](../../_roles/monium/dashboards/editor.md) %}

#### monium.escalations.viewer {#monium-escalations-viewer}

{% include [monium.escalations.viewer](../../_roles/monium/escalations/viewer.md) %}

#### monium.escalations.editor {#monium-escalations-editor}

{% include [monium.escalations.editor](../../_roles/monium/escalations/editor.md) %}

#### monium.escalationPolicies.viewer {#monium-escalationPolicies-viewer}

{% include [monium.escalationPolicies.viewer](../../_roles/monium/escalationPolicies/viewer.md) %}

#### monium.escalationPolicies.editor {#monium-escalationPolicies-editor}

{% include [monium.escalationPolicies.editor](../../_roles/monium/escalationPolicies/editor.md) %}

#### monium.logErrorLabels.viewer {#monium-logErrorLabels-viewer}

{% include [monium.logErrorLabels.viewer](../../_roles/monium/logErrorLabels/viewer.md) %}

#### monium.logErrorLabels.editor {#monium-logErrorLabels-editor}

{% include [monium.logErrorLabels.editor](../../_roles/monium/logErrorLabels/editor.md) %}

#### monium.mutes.viewer {#monium-mutes-viewer}

{% include [monium.mutes.viewer](../../_roles/monium/mutes/viewer.md) %}

#### monium.mutes.editor {#monium-mutes-editor}

{% include [monium.mutes.editor](../../_roles/monium/mutes/editor.md) %}

#### monium.serviceLevelObjectives.viewer {#monium-serviceLevelObjectives-viewer}

{% include [monium.serviceLevelObjectives.viewer](../../_roles/monium/serviceLevelObjectives/viewer.md) %}

#### monium.serviceLevelObjectives.editor {#monium-serviceLevelObjectives-editor}

{% include [monium.serviceLevelObjectives.editor](../../_roles/monium/serviceLevelObjectives/editor.md) %}

#### monium.shards.viewer {#monium-shards-viewer}

{% include [monium.shards.viewer](../../_roles/monium/shards/viewer.md) %}

#### monium.shards.editor {#monium-shards-editor}

{% include [monium.shards.editor](../../_roles/monium/shards/editor.md) %}

#### monium.metrics.reader {#monium-metrics-reader}

{% include [monium.metrics.reader](../../_roles/monium/metrics/reader.md) %}

#### monium.metrics.writer {#monium-metrics-writer}

{% include [monium.metrics.writer](../../_roles/monium/metrics/writer.md) %}

#### monium.logs.reader {#monium-logs-reader}

{% include [monium.logs.reader](../../_roles/monium/logs/reader.md) %}

#### monium.logs.writer {#monium-logs-writer}

{% include [monium.logs.writer](../../_roles/monium/logs/writer.md) %}

#### monium.traces.reader {#monium-traces-reader}

{% include [monium.traces.reader](../../_roles/monium/traces/reader.md) %}

#### monium.traces.sensitiveAttributesReader {#monium-traces-sensitiveattributesreader}

{% include [monium.traces.sensitiveAttributesReader](../../_roles/monium/traces/sensitiveAttributesReader.md) %}

#### monium.traces.writer {#monium-traces-writer}

{% include [monium.traces.writer](../../_roles/monium/traces/writer.md) %}

#### monium.telemetry.reader {#monium-telemetry-reader}

{% include [monium.telemetry.reader](../../_roles/monium/telemetry/reader.md) %}

#### monium.telemetry.writer {#monium-telemetry-writer}

{% include [monium.telemetry.writer](../../_roles/monium/telemetry/writer.md) %}

#### monium.auditor {#monium-auditor}

{% include [monium.auditor](../../_roles/monium/auditor.md) %}

#### monium.viewer {#monium-viewer}

{% include [monium.viewer](../../_roles/monium/viewer.md) %}

#### monium.editor {#monium-editor}

{% include [monium.editor](../../_roles/monium/editor.md) %}

#### monium.admin {#monium-admin}

{% include [monium.admin](../../_roles/monium/admin.md) %}

### Примитивные роли {#primitive-roles}

{% include [roles-primitive](../../_includes/roles-primitive.md) %}

{% include [primitive-roles-footnote](../../_includes/primitive-roles-footnote.md) %}


## Назначение ролей {#grant-roles}

Администратор проекта (роль [monium.admin](#monium-admin)) может назначать роли на проект и его отдельные ресурсы в [настройках доступа {{ monium-name }}](../collector/project.md#project-access).


### Назначение ролей на каталог или облако {#grant-folder-or-cloud-role}

{% include [roles-assign](../../_includes/iam/roles-assign.md) %}

В консоли управления можно [назначить роль на каталог](../../resource-manager/operations/folder/set-access-bindings.md#access-to-user) или [на облако](#grant-cloud-role).


#### Назначить роль на облако {#grant-cloud-role}

{% include [grant-role-console](../../_includes/grant-role-console.md) %}
