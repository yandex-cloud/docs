---
alternate:
  - href: ru/metadata-hub/security/metastore-roles.md
    type: text/markdown
    title: Markdown version
---
# Сервисные роли для работы с метаданными в кластере {{ metastore-full-name }}

С помощью сервисных ролей {{ metastore-name }} вы можете просматривать информацию о кластерах {{ metastore-name }} и управлять ими.

{% include [roles-metastore](../../_mermaid/roles/metastore.md) %}

## {{ roles.metastore.maintenanceTask.viewer }} {#managed-metastore-maintenanceTask-viewer}

{% include [managed-metastore.maintenanceTask.viewer](../../_roles/managed-metastore/maintenanceTask/viewer.md) %}

## {{ roles.metastore.maintenanceTask.editor }} {#managed-metastore-maintenanceTask-editor}

{% include [managed-metastore.maintenanceTask.editor](../../_roles/managed-metastore/maintenanceTask/editor.md) %}

## {{ roles.metastore.auditor }} {#managed-metastore-auditor}

{% include [managed-metastore.auditor](../../_roles/managed-metastore/auditor.md) %}

## {{ roles.metastore.viewer }} {#managed-metastore-viewer}

{% include [managed-metastore.viewer](../../_roles/managed-metastore/viewer.md) %}


## managed-metastore.operator {#managed-metastore-operator}

{% include [managed-metastore.operator](../../_roles/managed-metastore/operator.md) %}


## {{ roles.metastore.editor }} {#managed-metastore-editor}

{% include [managed-metastore.editor](../../_roles/managed-metastore/editor.md) %}

## {{ roles.metastore.admin }} {#managed-metastore-admin}

{% include [managed-metastore.admin](../../_roles/managed-metastore/admin.md) %}

## {{ roles.metastore.integrationProvider }} {#managed-metastore-integrationProvider}

{% include [managed-metastore.integrationProvider](../../_roles/managed-metastore/integrationProvider.md) %}

{% include [metastore-trademark](../../_includes/metadata-hub/metastore-trademark.md) %}
