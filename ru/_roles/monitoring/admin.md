Роль `monitoring.admin` позволяет управлять дашбордами и виджетами, загружать и выгружать метрики, а также просматривать историю уведомлений, информацию о квотах сервиса и метаданные каталога.

Пользователи с этой ролью могут:
* просматривать информацию о [метриках](../../monium/concepts/data-model.md#metric) и их [метках](../../monium/concepts/data-model.md#label), а также загружать и выгружать метрики;
* просматривать список [дашбордов](../../monium/concepts/visualization/dashboard.md) и [виджетов](../../monium/concepts/visualization/widget.md) и информацию о них, а также создавать, изменять и удалять дашборды и виджеты;
* просматривать историю [уведомлений](../../monium/concepts/alerting/notification-channel.md);
* просматривать информацию о [квотах](../../monium/concepts/limits.md#default-quotas) сервиса {{ monitoring-name }};
* просматривать информацию о [каталоге](../../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `monitoring.editor`.