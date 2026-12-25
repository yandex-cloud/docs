---
title: Алерты {{ ycdr-full-name }}
description: Алерты {{ ycdr-full-name }} — уведомления о событиях и проблемах с безопасностью в вашей инфраструктуре.
alternate:
  - href: ru/ycdr/concepts/alerts.md
    type: text/markdown
    title: Markdown version
---

# Алерты {{ ycdr-full-name }}

{{ ycdr-full-name }} генерирует _алерты_ — специальные документы, содержащие уведомления или предупреждения о наличии проблем с безопасностью, таких как атаки на инфраструктуру, уязвимости, небезопасные конфигурации, утечки и инциденты. Каждый алерт содержит дополнительную информацию, перечень затронутых ресурсов и рекомендации по устранению проблемы.

Сгенерированные алерты направляются в приемник алертов, который вы создаете при [подключении к {{ ycdr-full-name }}](../operations/connect.md#create-alert-sink). Алерты, поступившие в приемник, попадают в очередь алертов, где с ними можно работать: [просматривать](../operations/alerts/view.md), [изменять статус, критичность и классификацию](../operations/alerts/work.md), [добавлять теги](../operations/alerts/tags.md), [скачивать](../operations/alerts/download.md), а также [подписываться на уведомления](../operations/alerts/notification.md).

## Приемники алертов {#alert-sinks}

{% include [alert-sinks-siem-ycdr](../../_includes/security-deck/alert-sinks-siem-ycdr.md) %}

{% note info %}

[Создайте](../operations/connect.md#create-alert-sink) приемник алертов при подключении к сервису.

{% endnote %}

#### Полезные ссылки {#see-also}

* [{#T}](../operations/alerts/index.md)
* [Подключение к {{ ycdr-full-name }}](../operations/connect.md)
