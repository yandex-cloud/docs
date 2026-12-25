---
title: Сервисные роли модуля {{ alerts-name }} в {{ sd-full-name }}
description: На данной странице приведен список сервисных ролей для управления доступом к модулю {{ alerts-name }} в сервисе {{ sd-full-name }}.
alternate:
  - href: ru/security-deck/security/alerts-roles.md
    type: text/markdown
    title: Markdown version
---

# Сервисные роли для модуля {{ alerts-name }}

С помощью сервисных ролей модуля [{{ alerts-name }}](../concepts/alerts.md) вы можете управлять ресурсами модуля и доступом к ним.

{% include [roles-security-deck-alerts](../../_mermaid/roles/security-deck-alerts.md) %}

#### security-deck.alertSinks.user {#security-deck-alertSinks-user}

{% include [security-deck.alertSinks.user](../../_roles/security-deck/alertSinks/user.md) %}

#### security-deck.alertSinks.auditor {#security-deck-alertSinks-auditor}

{% include [security-deck.alertSinks.auditor](../../_roles/security-deck/alertSinks/auditor.md) %}

#### security-deck.alertSinks.viewer {#security-deck-alertSinks-viewer}

{% include [security-deck.alertSinks.viewer](../../_roles/security-deck/alertSinks/viewer.md) %}

#### security-deck.alertSinks.editor {#security-deck-alertSinks-editor}

{% include [security-deck.alertSinks.editor](../../_roles/security-deck/alertSinks/editor.md) %}

#### security-deck.alertSinks.admin {#security-deck-alertSinks-admin}

{% include [security-deck.alertSinks.admin](../../_roles/security-deck/alertSinks/admin.md) %}

#### soar.viewer {#soar-viewer}

{% include [soar.viewer](../../_roles/soar/viewer.md) %}

#### soar.editor {#soar-editor}

{% include [soar.editor](../../_roles/soar/editor.md) %}