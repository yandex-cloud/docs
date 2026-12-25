---
title: Управление плейбуками в {{ yandex-siem-full-name }}
description: В данном разделе вы узнаете, как просматривать полный список плейбуков, создавать, изменять и удалять пользовательские плейбуки, а также включать и выключать плейбуки в {{ yandex-siem-full-name }}.
alternate:
  - href: ru/siem/operations/alerts/manage-playbooks.md
    type: text/markdown
    title: Markdown version
---

# Управлять плейбуками

[Плейбуки](../../concepts/playbook.md) — расширенные экспертные рекомендации, которые автоматически добавляются в [алерты](../../concepts/alerts.md) при срабатывании соответствующих правил безопасности модулей [{{ cspm-name }}](../../../security-deck/concepts/cspm.md), [{{ kspm-name }}](../../../security-deck/concepts/kspm.md) и [{{ td-full-name }} ({{ td-name }})](../../../security-deck/concepts/threat-detector.md) или при выполнении условий, заданных в пользовательском плейбуке. Вендорские плейбуки подготовлены экспертами Яндекса, пользовательские плейбуки создают пользователи организации самостоятельно.

## Просмотреть полный список плейбуков {#view}

Чтобы посмотреть полный список плейбуков:

{% include [manage-playbooks-view](../../../_includes/security-deck/manage-playbooks-view.md) %}

## Создать плейбук {#create}

Чтобы создать пользовательский плейбук:

{% include [manage-playbooks-create](../../../_includes/security-deck/manage-playbooks-create.md) %}

## Изменить плейбук {#update}

Чтобы изменить пользовательский плейбук:

{% include [manage-playbooks-update](../../../_includes/security-deck/manage-playbooks-update.md) %}

## Удалить плейбук {#delete}

Чтобы удалить пользовательский плейбук:

{% include [manage-playbooks-delete](../../../_includes/security-deck/manage-playbooks-delete.md) %}

## Выключить плейбук {#disable}

Чтобы плейбук перестал автоматически добавляться в алерты:

{% include [manage-playbooks-disable](../../../_includes/security-deck/manage-playbooks-disable.md) %}

## Включить плейбук {#enable}

Чтобы плейбук начал автоматически добавляться в алерты:

{% include [manage-playbooks-enable](../../../_includes/security-deck/manage-playbooks-enable.md) %}

#### Полезные ссылки {#see-also}

* [{#T}](../../concepts/playbook.md)
* [Алерты](../../concepts/alerts.md)
