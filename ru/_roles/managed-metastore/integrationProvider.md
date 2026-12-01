
Роль `managed-metastore.integrationProvider` позволяет кластеру {{ metastore-name }} взаимодействовать от имени сервисного аккаунта с пользовательскими ресурсами, необходимыми для работы кластера. Роль назначается сервисному аккаунту, привязанному к кластеру {{ metastore-name }}.

Пользователи с этой ролью могут:
* добавлять записи в [лог-группы](../../logging/migration-to-monium.md);
* просматривать информацию о лог-группах;
* просматривать информацию о приемниках логов;
* просматривать информацию о назначенных [правах доступа](../../iam/concepts/access-control/index.md) к ресурсам сервиса {{ cloud-logging-name }};
* просматривать информацию о выгрузках логов;
* просматривать информацию о [метриках](../../monium/concepts/data-model.md#metric) {{ monitoring-name }} и их [метках](../../monium/concepts/data-model.md#label), а также загружать и выгружать метрики;
* просматривать список [дашбордов](../../monium/concepts/visualization/dashboard.md) и [виджетов](../../monium/concepts/visualization/widget.md) {{ monitoring-name }} и информацию о них, а также создавать, изменять и удалять дашборды и виджеты;
* просматривать историю [уведомлений](../../monium/concepts/alerting/notification-channel.md) {{ monitoring-name }};
* просматривать информацию о [квотах](../../monium/concepts/limits.md#default-quotas) сервиса {{ monitoring-name }};
* просматривать информацию об [облаке](../../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролями `logging.writer` и `monitoring.editor`.
