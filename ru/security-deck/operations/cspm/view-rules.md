---
title: Просмотр правил контроля безопасности модуля {{ cspm-name }} в {{ sd-full-name }}
description: В данном разделе вы узнаете, как в модуле Контроль конфигурации ({{ cspm-name }}) {{ sd-full-name }} можно посмотреть действующие правила безопасности и узнать о нарушениях этих правил.
alternate:
  - href: ru/security-deck/operations/cspm/view-rules.md
    type: text/markdown
    title: Markdown version
---

# Посмотреть правила контроля безопасности модуля {{ cspm-name }} и их нарушения

{% include [cspm-use-in-workspaces](../../../_includes/security-deck/cspm-use-in-workspaces.md) %}

## Посмотреть общую информацию о правилах контроля безопасности {#general-info}

Чтобы посмотреть [общую информацию](../../concepts/cspm.md#general-info) о действующих правилах контроля безопасности модуля {{ cspm-name }} и случаях их нарушения:

{% list tabs group=instructions %}

- Интерфейс {{ sd-name }} {#cloud-sd}

  1. Перейдите в сервис [{{ sd-full-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![alt](../../../_assets/console-icons/shield.svg) **{{ ui-key.yacloud_org.security-center.overview.title_security-deck }}** → ![file-text](../../../_assets/console-icons/file-text.svg) **{{ ui-key.yacloud_org.app.security.control_rules_rWmUV }}**.
  1. В верхней части окна выберите [окружение](../../concepts/workspace.md), для которого хотите посмотреть информацию о правилах.
  1. На открывшейся странице **{{ ui-key.yacloud_org.security.controls.ControlsPage.security_control_r4yn7 }}** перейдите на вкладку **{{ ui-key.yacloud_org.security.controls.ControlsPageLayout.configuration_w7Kw7 }}**. Открывшийся раздел содержит список правил контроля, которые входят в состав заданных для текущего окружения [стандартов безопасности](../../concepts/workspace.md#standards).

      {% note tip %}

      {% include [rules-display-settings](../../../_includes/security-deck/rules-display-settings.md) %}

      {% endnote %}

      {% include [cspm-view-general-info](../../../_includes/security-deck/cspm-view-general-info.md) %}

{% endlist %}

## Посмотреть подробную информацию о правилах контроля безопасности {#detailed-info}

Чтобы посмотреть [подробную информацию](../../concepts/cspm.md#detailed-info) о конкретном правиле контроля безопасности модуля {{ cspm-name }}:

{% list tabs group=instructions %}

- Интерфейс {{ sd-name }} {#cloud-sd}

  1. Перейдите в сервис [{{ sd-full-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![alt](../../../_assets/console-icons/shield.svg) **{{ ui-key.yacloud_org.security-center.overview.title_security-deck }}** → ![file-text](../../../_assets/console-icons/file-text.svg) **{{ ui-key.yacloud_org.app.security.control_rules_rWmUV }}**.
  1. В верхней части окна выберите [окружение](../../concepts/workspace.md), для которого хотите посмотреть информацию о правилах.
  1. На открывшейся странице **{{ ui-key.yacloud_org.security.controls.ControlsPage.security_control_r4yn7 }}** перейдите на вкладку **{{ ui-key.yacloud_org.security.controls.ControlsPageLayout.configuration_w7Kw7 }}**. Открывшийся раздел содержит список правил контроля, которые входят в состав заданных для текущего окружения [стандартов безопасности](../../concepts/workspace.md#standards).
  1. {% include [cspm-view-detailed-info](../../../_includes/security-deck/cspm-view-detailed-info.md) %}

{% endlist %}

#### Полезные ссылки {#see-also}

* [{#T}](./manage-exceptions.md)
* [{#T}](../../concepts/cspm.md)
* [{#T}](../../concepts/workspace.md)