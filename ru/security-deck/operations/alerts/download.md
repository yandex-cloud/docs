---
title: Скачивание алертов в {{ sd-full-name }}
description: В данном разделе вы узнаете, как в {{ sd-full-name }} можно скачать алерты.
alternate:
  - href: ru/security-deck/operations/alerts/download.md
    type: text/markdown
    title: Markdown version
---

# Скачать алерты

Вы можете скачать необходимые алерты в виде файла в формате JSON. Чтобы отобрать алерты, используйте [поиск](./view.md#search), фильтры и группировку.

{% list tabs group=instructions %}

- Интерфейс {{ sd-name }} {#cloud-sd}

  1. Перейдите в сервис [{{ sd-full-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![alerts](../../../_assets/security-deck/alerts.svg) **{{ ui-key.yacloud_org.security-center.label_alerts }}** → ![alt](../../../_assets/console-icons/list-check.svg) **Очередь алертов**.
  1. В верхней части окна выберите [окружение](../../concepts/workspace.md).
  1. Отметьте ![image](../../../_assets/console-icons/check.svg) алерты, которые необходимо скачать. Чтобы выбрать весь список алертов, поставьте метку в левом верхнем углу списка.
  1. На панели снизу нажмите значок ![alt](../../../_assets/console-icons/ellipsis.svg) и выберите **Экспортировать**.
  1. В открывшемся окне:

     1. Выберите состав файла:

        * **Полная выгрузка** — данные алертов, [срабатывания](*facts) и комментарии.
        * **Без срабатываний** — данные алертов, связанные ресурсы и комментарии без срабатываний.

     1. Нажмите кнопку **Скачать JSON**.

{% endlist %}

[*facts]: {% include [facts](../../../_popups/security-deck/facts.md) %}
