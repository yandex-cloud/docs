{% list tabs group=instructions %}

- Консоль управления {#console}

  Чтобы открыть список балансировщиков, дополнительно нужны права на просмотр ресурсов {{ alb-name }}. Подойдет, например, роль [alb.viewer](../../application-load-balancer/security/index.md#alb-viewer) на каталог с балансировщиком.

  1. В [консоли управления]({{ link-console-main }}) выберите каталог с балансировщиком.
  1. Откройте сервис [{{ ui-key.yacloud.iam.folder.dashboard.label_application-load-balancer }}]({{ link-console-main }}/link/application-load-balancer).
  1. Нажмите на имя балансировщика и перейдите на вкладку **{{ ui-key.yacloud.common.logs }}**.
  1. Выберите период поиска логов. В запросе уже заполнены значения меток `project`, `service` и `resource_id` для выбранного балансировщика. Чтобы отфильтровать записи, добавьте условия на [языке запросов {{ monium-name }}](../../monium/logs/query.md).
  1. Нажмите **Выполнить запрос**. Под строкой запроса появятся график количества записей за выбранный период и таблица логов.
  1. Чтобы посмотреть содержимое записи, нажмите на стрелку в начале строки.

  Чтобы продолжить работу с логами в {{ monium-name }}, нажмите **{{ ui-key.yacloud.monitoring.button_open-in-monitoring }}**.


  ## Настроить запись логов {#configure-logs}

  Для настройки записи логов нужна роль [alb.editor](../../application-load-balancer/security/index.md#alb-editor) на каталог с балансировщиком.

  1. На вкладке **{{ ui-key.yacloud.common.logs }}** нажмите **{{ ui-key.yacloud.alb.button_configure-logs }}**.
  1. В открывшемся окне **{{ ui-key.yacloud.alb.section_logs-settings }}** задайте параметры записи.

     {% include [console-log-settings](console-log-settings.md) %}

  1. Нажмите **{{ ui-key.yacloud.common.save }}**.

- {{ monium-name }} {#monium}

  {% include [view-logs-monium-steps](view-logs-monium-steps.md) %}

{% endlist %}
