---
alternate:
  - href: ru/troubleshooting/billing/known-issues/cloud-logging-unexpectedly-charges-in-billing-account-details.md
    type: text/markdown
    title: Markdown version
---
# В детализации по платежному аккаунту стало отображаться потребление по сервису {{ cloud-logging-name }}


## Описание проблемы {#issue-description}

В детализации потребления услуг {{ yandex-cloud }} появился сервис {{ cloud-logging-name }}, несмотря на то, что лог-группы не создавались явным образом.

## Решение {#issue-resolution}

С 1 ноября 2022 года в рамках сервиса {{ cloud-logging-name }} тарифицируется объем записываемых данных и время их хранения. В лог-группу, которая по умолчанию создается для каждого каталога, автоматически пишутся журналы работы сервисов {{ sf-name }}, {{ api-gw-full-name }} и {{ serverless-containers-name }}.

{% note info %}

Лог-группа по умолчанию создается автоматически даже после того, как она была ранее удалена вручную. Отключить или удалить ее полностью не получится.

{% endnote %}

Если вам не нужно хранение журналов работы {{ sf-name }}, {{ api-gw-full-name }} и {{ serverless-containers-name }} в вашем облаке, вы можете [установить минимальный срок хранения записей в 1 час](../../../logging/migration-to-monium.md).

Для этого выполните следующую команду в YC CLI:

```
yc logging group update --name=<имя группы> --retention-period=1h
```
Установить и настроить CLI можно по этой [инструкции](../../../cli/quickstart.md).

С тарификацией {{ cloud-logging-name }} можно ознакомиться на этой [странице](../../../logging/migration-to-monium.md).