---
title: Как настроить алерты {{ monium-full-name }} для ресурсов {{ backup-full-name }}
description: Следуя данной инструкции, вы сможете настроить алерты {{ monium-name }} для ресурсов {{ backup-name }}.
alternate:
  - href: ru/backup/operations/configure-alerts.md
    type: text/markdown
    title: Markdown version
---

# Настроить алерты {{ monium-full-name }} для ресурсов {{ backup-full-name }}

{% include [alert-definition](../../_includes/monium/alert-definition.md) %}

Вы можете [настроить](../../monium/operations/alert/create-alert.md) алерт на любую из метрик [{{ backup-full-name }}](../../backup/index.yaml). Рекомендуется создать алерты на следующие события:

* Доступна новая версия [агента {{ backup-name }}](../concepts/agent.md).
* Агент {{ backup-name }} недоступен.
* Неудачная операция резервного копирования.

{% note info %}

Если метрика еще ни разу не поступала в {{ monium-name }}, система не сможет предложить выбрать эту метрику в выпадающем меню конструктора запросов. В этом случае введите запрос в режиме кода на [языке запросов](../../monium/concepts/querying.md).

{% endnote %}


### Доступные версии агентов {#version-available}

Чтобы создать алерт для уведомлений о доступных версиях агента:

{% list tabs group=instructions %}

- Интерфейс {{ monium-name }} {#console}

  1. [Перейдите]({{ link-monium }}) в {{ monium-name }}.
  1. На панели сверху выберите [проект](../../monium/concepts/glossary.md#project), в котором будет создан алерт.

      Это может быть как проект, автоматически созданный для [каталога](../../resource-manager/concepts/resources-hierarchy.md#folder) (`folder__<идентификатор_каталога>`), так и другой доступный проект.
  1. На панели слева выберите ![shield-exclamation](../../_assets/console-icons/shield-exclamation.svg) **Алерты и SLO**, затем ![megaphone](../../_assets/console-icons/megaphone.svg) **Алерты**.
  1. Вверху справа нажмите **Создать алерт** → **Пользовательский**.
  1. В поле **Название** укажите `agent_available_new_version`
  1. В блоке **Настройки алерта**:
      1. Включите режим кода, нажав ![image](../../_assets/console-icons/code.svg).
      1. Введите запрос на языке запросов:

          ```text
          {project = "folder__<идентификатор_каталога>", cluster = "default", service = "__backup__", resource_type = "agent", name = "agent_version_available", resource_name = "<имя_ресурса>"}
          ```

          Где:

          * `project` — идентификатор [проекта](../../monium/concepts/glossary.md#project) {{ monium-name }}, в который поступают метрики защищаемого ресурса.

              Метрики ресурса передаются в проект {{ monium-name }} `folder__<идентификатор_каталога>`, автоматически созданный для [каталога](../../resource-manager/concepts/resources-hierarchy.md#folder) с этим ресурсом.
          * `cluster` — окружение.
          * `service` — имя сервиса.
          * `resource_type` — тип ресурса.
          * `name` — имя метрики.
          * `resource_name` — имя ВМ {{ compute-name }} или сервера {{ baremetal-name }}. Чтобы выбрать все ресурсы с этой меткой, укажите `"*"`.

  1. В блоке **Условия срабатывания** укажите:
      * **Функция сравнения** — `Не равно`.
      * **{{ ui-key.yacloud.dashboard.monium.statusWarning }}** — удалите значение.
      * **{{ ui-key.yacloud.dashboard.monium.statusAlarm }}** — `0`.

  1. В блоке **Уведомления** добавьте нужные каналы уведомлений.
  1. Нажмите **Создать**.

{% endlist %}


### Агент недоступен {#agent-offline}

Чтобы создать алерт для уведомлений о недоступности агента:

{% list tabs group=instructions %}

- Интерфейс {{ monium-name }} {#console}

  1. [Перейдите]({{ link-monium }}) в {{ monium-name }}.
  1. На панели сверху выберите [проект](../../monium/concepts/glossary.md#project), в котором будет создан алерт.

      Это может быть как проект, автоматически созданный для [каталога](../../resource-manager/concepts/resources-hierarchy.md#folder) (`folder__<идентификатор_каталога>`), так и другой доступный проект.
  1. На панели слева выберите ![shield-exclamation](../../_assets/console-icons/shield-exclamation.svg) **Алерты и SLO**, затем ![megaphone](../../_assets/console-icons/megaphone.svg) **Алерты**.
  1. Вверху справа нажмите **Создать алерт** → **Пользовательский**.
  1. В поле **Название** укажите `agent_status_offline`
  1. В блоке **Настройки алерта**:
      1. Включите режим кода, нажав ![image](../../_assets/console-icons/code.svg).
      1. Введите запрос на языке запросов:

          ```text
          {project = "folder__<идентификатор_каталога>", cluster = "default", service = "__backup__", resource_type = "agent", name = "agent_alive", resource_name = "<имя_ресурса>"}
          ```

          Где:

          * `project` — идентификатор [проекта](../../monium/concepts/glossary.md#project) {{ monium-name }}, в который поступают метрики защищаемого ресурса.

              Метрики ресурса передаются в проект {{ monium-name }} `folder__<идентификатор_каталога>`, автоматически созданный для [каталога](../../resource-manager/concepts/resources-hierarchy.md#folder) с этим ресурсом.
          * `cluster` — окружение.
          * `service` — имя сервиса.
          * `resource_type` — тип ресурса.
          * `name` — имя метрики.
          * `resource_name` — имя ВМ {{ compute-name }} или сервера {{ baremetal-name }}. Чтобы выбрать все ресурсы с этой меткой, укажите `"*"`.

  1. В блоке **Условия срабатывания** укажите:
      * **Функция сравнения** — `Равно`.
      * **{{ ui-key.yacloud.dashboard.monium.statusWarning }}** — удалите значение.
      * **{{ ui-key.yacloud.dashboard.monium.statusAlarm }}** — `0`.

  1. В блоке **Уведомления** добавьте нужные каналы уведомлений.
  1. Нажмите **Создать**.

{% endlist %}


### Неудачная операция резервного копирования {#operation-failure}

Чтобы создать алерт для уведомлений о неудачных операциях резервного копирования:

{% list tabs group=instructions %}

- Интерфейс {{ monium-name }} {#console}

  1. [Перейдите]({{ link-monium }}) в {{ monium-name }}.
  1. На панели сверху выберите [проект](../../monium/concepts/glossary.md#project), в котором будет создан алерт.

      Это может быть как проект, автоматически созданный для [каталога](../../resource-manager/concepts/resources-hierarchy.md#folder) (`folder__<идентификатор_каталога>`), так и другой доступный проект.
  1. На панели слева выберите ![shield-exclamation](../../_assets/console-icons/shield-exclamation.svg) **Алерты и SLO**, затем ![megaphone](../../_assets/console-icons/megaphone.svg) **Алерты**.
  1. Вверху справа нажмите **Создать алерт** → **Пользовательский**.
  1. В поле **Название** укажите `agent_operation_failure`
  1. В блоке **Настройки алерта**:
      1. Включите режим кода, нажав ![image](../../_assets/console-icons/code.svg).
      1. Введите запрос на языке запросов:

          ```text
          {project = "folder__<идентификатор_каталога>", cluster = "default", service = "__backup__", resource_type = "backup", name = "BackupError", action = "CompleteFailed", resource_name = "<имя_ресурса>"}
          ```

          Где:

          * `project` — идентификатор [проекта](../../monium/concepts/glossary.md#project) {{ monium-name }}, в который поступают метрики защищаемого ресурса.

              Метрики ресурса передаются в проект {{ monium-name }} `folder__<идентификатор_каталога>`, автоматически созданный для [каталога](../../resource-manager/concepts/resources-hierarchy.md#folder) с этим ресурсом.
          * `cluster` — окружение.
          * `service` — имя сервиса.
          * `resource_type` — тип ресурса.
          * `name` — имя метрики.
          * `action` — тип действия.
          * `resource_name` — имя ВМ {{ compute-name }} или сервера {{ baremetal-name }}. Чтобы выбрать все ресурсы с этой меткой, укажите `"*"`.

  1. В блоке **Условия срабатывания** укажите:
      * **Функция сравнения** — `Больше`.
      * **{{ ui-key.yacloud.dashboard.monium.statusWarning }}** — удалите значение.
      * **{{ ui-key.yacloud.dashboard.monium.statusAlarm }}** — `0`.

  1. В блоке **Уведомления** добавьте нужные каналы уведомлений.
  1. Нажмите **Создать**.

{% endlist %}


#### Полезные ссылки {#see-also}

* [{#T}](get-stats.md)
* [{#T}](../metrics.md)
