---
title: Управление плейбуками в {{ sd-full-name }}
description: В данном разделе вы узнаете, как просматривать полный список плейбуков, создавать, изменять и удалять пользовательские плейбуки, а также включать и выключать плейбуки в {{ sd-full-name }}.
alternate:
  - href: ru/security-deck/operations/alerts/manage-playbooks.md
    type: text/markdown
    title: Markdown version
---

# Управлять плейбуками

[Плейбуки](../../concepts/playbook.md) — расширенные экспертные рекомендации, которые автоматически добавляются в [алерты](../../concepts/alerts.md) при срабатывании соответствующих правил безопасности модулей [{{ cspm-name }}](../../concepts/cspm.md), [{{ kspm-name }}](../../concepts/kspm.md) и [{{ td-full-name }} ({{ td-name }})](../../concepts/threat-detector.md) или при выполнении условий, заданных в пользовательском плейбуке. Вендорские плейбуки подготовлены экспертами Яндекса, пользовательские плейбуки создают пользователи организации самостоятельно.

## Просмотреть полный список плейбуков {#view}

Чтобы посмотреть полный список плейбуков:

{% include [manage-playbooks-view](../../../_includes/security-deck/manage-playbooks-view.md) %}

## Создать плейбук {#create}

Чтобы создать пользовательский плейбук:

{% list tabs group=instructions %}

- Интерфейс {{ sd-name }} {#cloud-sd}

  1. Перейдите на вкладку [{{ security-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![alerts](../../../_assets/security-deck/alerts.svg) **{{ ui-key.yacloud_org.security-center.label_alerts }}** → ![books](../../../_assets/console-icons/books.svg) **{{ ui-key.yacloud_org.security-center.label_playbooks }}**.
  1. Начните создание плейбука:

      * Чтобы создать плейбук с нуля, нажмите **Создать плейбук**.
      * Чтобы создать плейбук на основании существующего, в строке с нужным плейбуком нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![copy](../../../_assets/console-icons/copy.svg) **Создать копию**.

          {% note info %}

          Создание плейбуков на основании вендорских доступно только для следующих модулей {{ sd-name }}:

          * [Контроль конфигурации ({{ cspm-name }})](../../concepts/cspm.md);
          * [Контроль {{ k8s }}® ({{ kspm-name }})](../../concepts/kspm.md);
          * [{{ td-full-name }} ({{ td-name }})](../../concepts/threat-detector.md).

          {% endnote %}

  1. Выберите языки.
  1. Укажите название плейбука.
  1. Добавьте шаги по работе с алертом:

      1. Нажмите **Добавить шаг**.
      1. Введите имя и текст инструкции для каждого языка.

          Визуальный редактор поддерживает формат Markdown и шаблонные переменные из контекста алерта.

      Чтобы удалить шаг, нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите **Удалить**.

  1. Настройте, в каких алертах будет показываться плейбук:

      1. Нажмите **Добавить фильтр**.
      1. Выберите фильтры и нажмите **Применить**.
      1. Для каждого фильтра выберите значения.

      Чтобы удалить фильтр, нажмите значок ![trash-bin](../../../_assets/console-icons/trash-bin.svg).

  1. Завершите создание плейбука. Нажмите:

      * **Создать и опубликовать** — чтобы плейбук участвовал в срабатываниях и отображался в карточке алерта при выполнении условий.
      * **Сохранить как черновик** — чтобы плейбук не участвовал в срабатываниях и отображался только в библиотеке.

{% endlist %}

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
