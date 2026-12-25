---
title: Скачивание алертов в {{ yandex-siem-full-name }}
description: В данном разделе вы узнаете, как в {{ yandex-siem-full-name }} можно скачать алерты.
alternate:
  - href: ru/siem/operations/alerts/download.md
    type: text/markdown
    title: Markdown version
---

# Экспорт алертов

Вы можете скачать необходимые алерты в виде файла в формате JSON.

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Перейдите на вкладку [{{ security-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![alerts](../../../_assets/security-deck/alerts.svg) **{{ ui-key.yacloud_org.security-center.label_alerts }}** → ![list-check](../../../_assets/console-icons/list-check.svg) **Очередь алертов**.
  1. В верхней части окна выберите окружение.
  1. В фильтре **Источник** выберите `SIEM`.
  1. Отметьте ![image](../../../_assets/console-icons/check.svg) алерты, которые необходимо скачать. Чтобы выбрать весь список алертов, поставьте метку в левом верхнем углу списка.
  1. На панели внизу нажмите значок ![image](../../../_assets/console-icons/ellipsis.svg) и выберите **Экспортировать**.
  1. В открывшемся окне:

      1. Выберите состав файла:

         * **Полная выгрузка** — данные алертов, [срабатывания](*facts) и комментарии.
         * **Без срабатываний** — данные алертов, связанные ресурсы и комментарии без срабатываний.

      1. Нажмите кнопку **Скачать JSON**.

{% endlist %}

{% include [facts-siem-ycdr](../../../_popups/security-deck/facts-siem-ycdr.md) %}
