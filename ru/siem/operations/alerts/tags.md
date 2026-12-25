---
title: Управление тегами алертов в {{ yandex-siem-full-name }}
description: В данном разделе вы узнаете, как в {{ yandex-siem-full-name }} можно добавить или удалить теги алертов.
alternate:
  - href: ru/siem/operations/alerts/tags.md
    type: text/markdown
    title: Markdown version
---

# Управление тегами алертов

Теги упрощают поиск алертов и позволяют добавить к ним контекст.

## Добавить теги алерту {#add-tag}

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Перейдите на вкладку [{{ security-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![alerts](../../../_assets/security-deck/alerts.svg) **{{ ui-key.yacloud_org.security-center.label_alerts }}** → ![list-check](../../../_assets/console-icons/list-check.svg) **Очередь алертов**.
  1. В верхней части окна выберите окружение.
  1. В фильтре **Источник** выберите `SIEM`.
  1. Выберите алерт.
  1. В поле **{{ ui-key.yacloud_org.security-center.alert.overview_tags }}**:

      * Если у алерта нет тегов, нажмите **Добавить тег**.
      * Если у алерта есть теги, нажмите значок ![image](../../../_assets/security-deck/add-tag.svg).

  1. Введите название тега или выберите из списка.

{% endlist %}

## Добавить теги нескольким алертам {#add-tag-multiple}

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Перейдите на вкладку [{{ security-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![alerts](../../../_assets/security-deck/alerts.svg) **{{ ui-key.yacloud_org.security-center.label_alerts }}** → ![list-check](../../../_assets/console-icons/list-check.svg) **Очередь алертов**.
  1. В верхней части окна выберите окружение.
  1. В фильтре **Источник** выберите `SIEM`.
  1. Отметьте ![image](../../../_assets/console-icons/check.svg) необходимые алерты и нажмите ![image](../../../_assets/console-icons/tag.svg) **Добавить тег**.
  1. В открывшемся окне нажмите **Добавить тег** и введите название тега или выберите из списка.

{% endlist %}

## Удалить теги алерта {#remove-tag}

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Перейдите на вкладку [{{ security-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![alerts](../../../_assets/security-deck/alerts.svg) **{{ ui-key.yacloud_org.security-center.label_alerts }}** → ![list-check](../../../_assets/console-icons/list-check.svg) **Очередь алертов**.
  1. В верхней части окна выберите окружение.
  1. В фильтре **Источник** выберите `SIEM`.
  1. Выберите алерт.
  1. В поле **{{ ui-key.yacloud_org.security-center.alert.overview_tags }}** нажмите значок ![image](../../../_assets/security-deck/xmark.svg) рядом с тегом, который необходимо удалить.

{% endlist %}
