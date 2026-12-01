* `name` — имя кластера.
* `description` — описание кластера.
* `labels` — список меток. Метки задаются в формате `"<ключ>": "<значение>"`.
* `deletion_protection` — позволяет включить защиту кластера от непреднамеренного удаления. Возможные значения: `true` или `false`.
* `version` — версия {{ metastore-name }}.

  {% include [metastore-version](metastore-version-cluster-create.md) %}

* `config_spec.resources.resource_preset_id` — [конфигурация вычислительных ресурсов](../../metadata-hub/concepts/metastore.md#presets).
* `config_spec.warehouse.s3` — параметры хранилища данных {{ metastore-name }}:

  * `bucket` — имя бакета {{ objstorage-name }}, который будет использоваться в качестве хранилища данных {{ metastore-name }} (warehouse).
  * `path` — путь внутри бакета, который будет использоваться как префикс для данных {{ metastore-name }}. Опциональный параметр.

* `service_account_id` — идентификатор [сервисного аккаунта](../../iam/concepts/users/service-accounts.md).
* `logging` — параметры логирования:

  * `enabled` — позволяет включить логирование. Логи, сгенерированные компонентами {{ metastore-name }}, будут отправляться в {{ cloud-logging-full-name }}. Возможные значения: `true` или `false`.
  * `folder_id` — идентификатор каталога. Логи будут записываться в [лог-группу](../../logging/migration-to-monium.md) по умолчанию для этого каталога.
  * `log_group_id` — идентификатор пользовательской лог-группы. Логи будут записываться в нее.

      Укажите один из двух параметров: `folder_id` либо `log_group_id`.

  * `min_level` — минимальный уровень логирования. Возможные значения: `TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR` и `FATAL`.
