---
title: Просмотр операций и обзор окружения {{ sd-full-name }}
description: Из этой инструкции вы узнаете, как посмотреть дашборд окружения и операции с ним в {{ sd-full-name }}.
alternate:
  - href: ru/security-deck/operations/workspaces/view-dashboard.md
    type: text/markdown
    title: Markdown version
---

# Посмотреть дашборд и операции с окружением {{ sd-name }}

## Посмотреть дашборд {#view-dashboard}

Чтобы посмотреть [дашборд окружения](../../concepts/workspace.md#dashboard) {{ sd-name }}:

{% list tabs group=instructions %}

- Интерфейс {{ sd-name }} {#cloud-sd}

  1. Перейдите в сервис [{{ sd-full-name }}]({{ link-sd-main }}).
  1. В блоке **Окружения Security Deck** выберите окружение.
  1. Перейдите на вкладку **{{ ui-key.yacloud_org.security.workspaces.WorkspacePageLayout.overview_tab }}**.

      На открывшемся дашборде будет отображена основная информация о результатах проверок безопасности в выбранном окружении. В зависимости от настроенных в окружении модулей {{ sd-name }} дашборд содержит карточки с общими сведениями:

      {% include [dashboard-contents](../../../_includes/security-deck/dashboard-contents.md) %}

{% endlist %}

   
   <iframe width="560" height="315" src="https://runtime.strm.yandex.ru/player/video/vplvfwdy4sueao4gglsk?autoplay=0&mute=0" allow="autoplay; fullscreen; accelerometer; gyroscope; picture-in-picture; encrypted-media" frameborder="0" scrolling="no"></iframe>


## Посмотреть операции {#view-operations}

Чтобы посмотреть список операций с [окружением](../../concepts/workspace.md) {{ sd-name }}:

{% list tabs group=instructions %}

- Интерфейс {{ sd-name }} {#cloud-sd}

  1. Перейдите в сервис [{{ sd-full-name }}]({{ link-sd-main }}).
  1. В блоке **Окружения Security Deck** выберите окружение.
  1. Перейдите на вкладку **{{ ui-key.yacloud_org.security.workspaces.WorkspacePageLayout.operations_tab }}**.

      На открывшейся странице отобразится список с операциями, выполненными и выполняемыми с выбранным окружением. Список операций содержит следующую информацию об операциях:

      * статус;
      * идентификатор;
      * логин пользователя, инициировавшего операцию;
      * описание операции;
      * дату и время начала выполнения операции;
      * дату и время изменения статуса операции;
      * сообщение об ошибке, если операция завершилась ошибкой.

{% endlist %}

#### Полезные ссылки {#see-also}

* [{#T}](../../concepts/workspace.md)
* [{#T}](./create.md)
* [{#T}](./update.md)
* [{#T}](./manage-access.md)
* [{#T}](./deactivate-activate.md)
* [{#T}](./delete.md)