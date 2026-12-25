[Документация Yandex Cloud](../../index.md) > [Yandex Cloud Detection and Response](../index.md) > [Концепции](index.md) > Алерты

# Алерты Yandex Cloud Detection and Response

Yandex Cloud Detection and Response генерирует _алерты_ — специальные документы, содержащие уведомления или предупреждения о наличии проблем с безопасностью, таких как атаки на инфраструктуру, уязвимости, небезопасные конфигурации, утечки и инциденты. Каждый алерт содержит дополнительную информацию, перечень затронутых ресурсов и рекомендации по устранению проблемы.

Сгенерированные алерты направляются в приемник алертов, который вы создаете при [подключении к Yandex Cloud Detection and Response](../operations/connect.md#create-alert-sink). Алерты, поступившие в приемник, попадают в очередь алертов, где с ними можно работать: [просматривать](../operations/alerts/view.md), [изменять статус, критичность и классификацию](../operations/alerts/work.md), [добавлять теги](../operations/alerts/tags.md), [скачивать](../operations/alerts/download.md), а также [подписываться на уведомления](../operations/alerts/notification.md).

## Приемники алертов {#alert-sinks}

К [окружению](../../security-deck/concepts/workspace.md) Security Deck привязывается _приемник алертов_, в который будут выгружаться алерты, поступающие из всех модулей сервиса, а также Yandex SIEM и Yandex Cloud Detection and Response. Приемник алертов должен располагаться в том же каталоге, который был указан при создании окружения.

При [удалении](../../security-deck/operations/workspaces/delete.md) окружения приемник алертов, использовавшийся окружением, сохраняется.

{% note info %}

[Создайте](../operations/connect.md#create-alert-sink) приемник алертов при подключении к сервису.

{% endnote %}

#### Полезные ссылки {#see-also}

* [Работа с алертами](../operations/alerts/index.md)
* [Подключение к Yandex Cloud Detection and Response](../operations/connect.md)