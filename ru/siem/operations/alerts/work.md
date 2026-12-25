---
title: Работа с алертами в {{ yandex-siem-full-name }}
description: В данном разделе вы узнаете, как в {{ yandex-siem-full-name }} работать с алертами.
alternate:
  - href: ru/siem/operations/alerts/work.md
    type: text/markdown
    title: Markdown version
---

# Работа с алертами

{% include [table-columns-tip](../../../_includes/security-deck/table-columns-tip.md) %}

## Изменить статус алерта {#status}

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Перейдите на вкладку [{{ security-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![alerts](../../../_assets/security-deck/alerts.svg) **{{ ui-key.yacloud_org.security-center.label_alerts }}** → ![list-check](../../../_assets/console-icons/list-check.svg) **Очередь алертов**.
  1. В верхней части окна выберите окружение.
  1. В фильтре **Источник** выберите `SIEM`.
  1. Нажмите на строку таблицы с именем [алерта](../../concepts/alerts.md).
  1. В открывшемся окне в левом верхнем углу выберите статус.

- API {#api}

  Чтобы изменить статус [алерта](../../concepts/alerts.md), воспользуйтесь методом REST API [Alert.Update](../../api-ref/Alert/update.md) для ресурса [Alert](../../api-ref/Alert/index.md) или вызовом gRPC API [AlertService/Update](../../api-ref/grpc/Alert/update.md).

{% endlist %}

## Изменить несколько алертов {#update-batch}

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Перейдите на вкладку [{{ security-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![alerts](../../../_assets/security-deck/alerts.svg) **{{ ui-key.yacloud_org.security-center.label_alerts }}** → ![list-check](../../../_assets/console-icons/list-check.svg) **Очередь алертов**.
  1. В верхней части окна выберите окружение.
  1. В фильтре **Источник** выберите `SIEM`.
  1. Выберите один или несколько алертов с помощью опций слева от названий алертов.
  1. На панели внизу выберите действие.
  1. В открывшемся окне внесите изменения и нажмите **{{ ui-key.yacloud.common.save }}**.

{% endlist %}

## Оставить комментарий к алерту {#comment}

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Перейдите на вкладку [{{ security-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![alerts](../../../_assets/security-deck/alerts.svg) **{{ ui-key.yacloud_org.security-center.label_alerts }}** → ![list-check](../../../_assets/console-icons/list-check.svg) **Очередь алертов**.
  1. В верхней части окна выберите окружение.
  1. В фильтре **Источник** выберите `SIEM`.
  1. Нажмите на строку таблицы с именем алерта.
  1. В открывшемся окне перейдите на вкладку **{{ ui-key.yacloud_org.security-center.alerts.title_alert_comments }}**.
  1. Введите и оформите комментарий, затем нажмите ![paper-plane](../../../_assets/console-icons/paper-plane.svg) **{{ ui-key.yacloud_org.security.alerts.comment_form.send }}**.

- API {#api}

  Чтобы оставить комментарий к алерту, воспользуйтесь методом REST API [Comment.Create](../../api-ref/Comment/create.md) для ресурса [Comment](../../api-ref/Comment/index.md).

{% endlist %}
