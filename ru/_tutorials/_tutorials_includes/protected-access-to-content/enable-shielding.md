Чтобы сервис {{ cdn-name }} обращался к бакету-источнику только с экранирующих серверов, включите для CDN-ресурса [экранирование источников](../../../cdn/concepts/origins-shielding.md):

{% include [cdn-payment-warning](../../../_includes/cdn/cdn-payment-warning.md) %}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором вы создали ресурсы.
  1. [Перейдите]({{ link-console-main }}/link/cdn) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_cdn }}** и выберите ваш CDN-ресурс.
  1. Перейдите на вкладку **{{ ui-key.yacloud.cdn.label_shielding }}**.
  1. Нажмите кнопку ![image](../../../_assets/console-icons/power.svg) **{{ ui-key.yacloud.cdn.button_activate-shielding }}** и в открывшемся окне:

      1. В поле **{{ ui-key.yacloud.cdn.label_shielding-location }}** выберите необходимую локацию.
      1. Нажмите кнопку **{{ ui-key.yacloud.cdn.button_activate-shielding }}**.
  1. Дождитесь, когда статус экранирования изменится с `Not activated` на `Active`.
  1. Очистите кеш:

      1. Перейдите на вкладку **{{ ui-key.yacloud.cdn.label_resource-content }}**.
      1. Нажмите кнопку ![broom-motion](../../../_assets/console-icons/broom-motion.svg) **{{ ui-key.yacloud.cdn.button_resource-content-purge-cache }}**.
      1. В поле **{{ ui-key.yacloud.cdn.label_resource-content-purging-cache-type }}** выберите `{{ ui-key.yacloud.cdn.label_resource-content-purging-cache-type-full }}`.
      1. Нажмите кнопку **{{ ui-key.yacloud.cdn.button_resource-content-purge-cache }}**.

{% endlist %}