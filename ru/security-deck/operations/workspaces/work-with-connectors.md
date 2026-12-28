---
title: Управление коннекторами окружения {{ sd-full-name }}
description: Следуя данной инструкции, вы узнаете как управлять коннекторами окружения сервиса {{ sd-full-name }}.
alternate:
  - href: ru/security-deck/operations/workspaces/work-with-connectors.md
    type: text/markdown
    title: Markdown version
---

# Управлять коннекторами окружения {{ sd-full-name }}

## Создать коннектор {{ yandex-cloud }} {#create-yc}

{% list tabs group=instructions %}

- Интерфейс {{ sd-name }} {#cloud-sd}

  1. Перейдите в сервис [{{ sd-full-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![alt](../../../_assets/console-icons/shield.svg) **{{ ui-key.yacloud_org.security.label_security-deck_wtaTT }}** → ![alt](../../../_assets/console-icons/sliders.svg) **Настройки сервиса**.
  1. Перейдите на вкладку **{{ ui-key.yacloud_org.security.settings.SettingsPageLayout.connectorsLabel_2NoP9 }}**.
  1. Нажмите кнопку **{{ ui-key.yacloud_org.security.workspaces.ConnectorAddField.addNewConnector }}**. В открывшемся окне:
  
      1. В поле **{{ ui-key.yacloud_org.security.workspaces.ConnectorDialog.labelNameField }}** укажите имя [коннектора](../../concepts/workspace.md#connectors).
      1. (Опционально) В поле **{{ ui-key.yacloud_org.security.workspaces.ConnectorDialog.labelDescriptionField }}** задайте произвольное описание коннектора.
      1. В поле **Каталог** выберите [каталог](../../../resource-manager/concepts/resources-hierarchy.md#folder), в котором находятся ваши ресурсы.
      1. В поле **{{ ui-key.yacloud_org.security.workspaces.ConnectorDialog.labelServiceAccountField }}** выберите [сервисный аккаунт](../../../iam/concepts/users/service-accounts.md), от имени которого будет осуществляться доступ к облачным ресурсам.

          {% include [workspace-create-step2-create-connector-view-sa-scope](../../../_includes/security-deck/workspace-create-step2-create-connector-view-sa-scope.md) %}
  
      1. Нажмите кнопку **{{ ui-key.yacloud_org.security.workspaces.ConnectorDialog.createConnectorButton }}**.

{% endlist %}

## Изменить коннектор {#edit}

{% list tabs group=instructions %}

- Интерфейс {{ sd-name }} {#cloud-sd}

  1. Перейдите в сервис [{{ sd-full-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![alt](../../../_assets/console-icons/shield.svg) **{{ ui-key.yacloud_org.security.label_security-deck_wtaTT }}** → ![alt](../../../_assets/console-icons/sliders.svg) **Настройки сервиса**.
  1. Перейдите на вкладку **{{ ui-key.yacloud_org.security.settings.SettingsPageLayout.connectorsLabel_2NoP9 }}**.
  1. Слева от коннектора нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![pencil](../../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud_org.actions.edit }}**.
  1. В открывшемся окне измените настройки коннектора и нажмите кнопку **{{ ui-key.yacloud.common.save }}**.

{% endlist %}

   
   <iframe width="560" height="315" src="https://runtime.strm.yandex.ru/player/video/vplvl5oipvkgalzcbwka?autoplay=0&mute=0" allow="autoplay; fullscreen; accelerometer; gyroscope; picture-in-picture; encrypted-media" frameborder="0" scrolling="no"></iframe>


## Отвязать коннектор от окружения {#unlink}

{% list tabs group=instructions %}

- Интерфейс {{ sd-name }} {#cloud-sd}

  1. Перейдите в сервис [{{ sd-full-name }}]({{ link-sd-main }}).
  1. В блоке **Окружения Security Deck** справа от имени окружения нажмите ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![alt text](../../../_assets/console-icons/wrench.svg) **{{ ui-key.yacloud_org.security.workspaces.WorkspaceOverviewPage.empty_view_action_kcXZL }}**.
  1. Перейдите на вкладку **{{ ui-key.yacloud_org.security.workspaces.WorkspaceEditPageLayout.tabResources_vJuSN }}**.
  1. В блоке с именем коннектора нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![trash-bin](../../../_assets/console-icons/trash-bin.svg) **{{ ui-key.yacloud.common.delete }}**.

{% endlist %}

## Удалить коннектор {#delete}

Перед удалением коннектора необходимо [отвязать](#unlink) его от окружения.

{% list tabs group=instructions %}

- Интерфейс {{ sd-name }} {#cloud-sd}

  1. Перейдите в сервис [{{ sd-full-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![alt](../../../_assets/console-icons/shield.svg) **{{ ui-key.yacloud_org.security.label_security-deck_wtaTT }}** → ![alt](../../../_assets/console-icons/sliders.svg) **Настройки сервиса**.
  1. Перейдите на вкладку **{{ ui-key.yacloud_org.security.settings.SettingsPageLayout.connectorsLabel_2NoP9 }}**.
  1. Слева от коннектора нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![trash-bin](../../../_assets/console-icons/trash-bin.svg) **{{ ui-key.yacloud_org.security.workspaces.WorkspaceResourcesForm.actionDelete }}**.
  1. В открывшемся окне подтвердите удаление.

{% endlist %}