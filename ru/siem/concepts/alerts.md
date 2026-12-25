---
title: Алерты {{ yandex-siem-full-name }}
description: Алерты {{ yandex-siem-full-name }} — уведомления о событиях и проблемах с безопасностью в вашей инфраструктуре.
alternate:
  - href: ru/siem/concepts/alerts.md
    type: text/markdown
    title: Markdown version
---

# Алерты {{ yandex-siem-full-name }}

{{ yandex-siem-full-name }} генерирует _алерты_ — специальные документы, содержащие уведомления или предупреждения о наличии проблем с безопасностью, таких как атаки на инфраструктуру, уязвимости, небезопасные конфигурации, утечки и инциденты. Каждый алерт содержит дополнительную информацию, перечень затронутых ресурсов и рекомендации по устранению проблемы.

Алерты формируются при срабатывании [правил корреляции](./correlation-rules.md) или по итогам запросов к базе данных событий.

Сгенерированные алерты направляются в приемник алертов. Алерты, поступившие в приемник, попадают в очередь алертов, где с ними можно работать: [просматривать](../operations/alerts/view.md), [изменять статус, критичность и классификацию](../operations/alerts/work.md), [добавлять теги](../operations/alerts/tags.md), [скачивать](../operations/alerts/download.md), а также [подписываться на уведомления](../operations/alerts/notification.md).

## Приемники алертов {#alert-sinks}

{% include [alert-sinks-siem-ycdr](../../_includes/security-deck/alert-sinks-siem-ycdr.md) %}

{% note info %}

[Создайте](../quickstart/client-quickstart.md#create-alert-sink) приемник алертов при подключении к сервису.

{% endnote %}

#### Полезные ссылки {#see-also}

* [{#T}](../operations/alerts/index.md)
* [Подключение к {{ yandex-siem-full-name }}](../quickstart/client-quickstart.md)
