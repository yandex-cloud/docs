---
title: Работать с дашбордом модуля Контроль {{ k8s }}® ({{ kspm-name }}) в {{ sd-full-name }}
description: Инструкция по работе с интерфейсом модуля Контроль {{ k8s }}® ({{ kspm-name }}) в {{ sd-name }}.
alternate:
  - href: ru/security-deck/operations/kspm/use-kspm.md
    type: text/markdown
    title: Markdown version
---

# Работать с дашбордом модуля {{ kspm-name }}

Для работы с дашбордом необходима роль `security-deck.viewer` или выше на каталог, в котором находятся ресурсы модуля {{ kspm-name }}.

{% list tabs group=instructions %}

- Интерфейс {{ sd-name }} {#cloud-sd}

  1. Перейдите в сервис [{{ sd-full-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![alt](../../../_assets/console-icons/shield.svg) **{{ ui-key.yacloud_org.security-center.overview.title_security-deck }}** → ![image](../../../_assets/security-deck/kspm.svg) **Контроль {{ k8s }}®**.
  1. В верхней части окна выберите [окружение](../../concepts/workspace.md).
  1. На вкладке **{{ ui-key.yacloud_org.security-center.kspm.title_clusters }}** убедитесь, что все кластеры подключены к {{ kspm-name }} и находятся в активном статусе контроля.
  1. Изучите вкладку **{{ ui-key.yacloud_org.security-center.kspm.title_dashboard }}**. На ней размещены следующие блоки:
      * **Топ правил с нарушениями** — содержит самые нарушаемые в области контроля правила и количество нарушений.
      * Блок с общей статистикой по области контроля — содержит количество кластеров с ошибками подключения к {{ kspm-name }}, количество кластеров с предупреждениями по безопасности, а также **{{ ui-key.yacloud_org.kspm.TopClustersByErrorsWidget.table_clusters }}** и количество нарушений.
      * Список алертов с указанием типа угрозы, статуса и временем последнего обновления.

        {% include [kspm-alerts](../../../_includes/security-deck/kspm-alerts.md) %}

{% endlist %}