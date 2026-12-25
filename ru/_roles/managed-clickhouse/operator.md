
Роль `managed-clickhouse.operator` позволяет запускать и останавливать кластеры {{ CH }}, а также просматривать и изменять задания на их техническое обслуживание.

Пользователи с этой ролью могут:

* просматривать информацию о [кластерах {{ CH }}](../../managed-clickhouse/concepts/index.md) и назначенных [правах доступа](../../iam/concepts/access-control/index.md) к ним;
* [запускать и останавливать кластеры {{ CH }}](../../managed-clickhouse/operations/cluster-stop.md);
* просматривать и изменять задания на [техническое обслуживание](../../managed-clickhouse/concepts/maintenance.md) кластеров;
* просматривать результаты [диагностики производительности](../../managed-clickhouse/operations/performance-diagnostics.md);
* просматривать информацию о [квотах](../../managed-clickhouse/concepts/limits.md) и [операциях с кластерами](../../managed-clickhouse/operations/cluster-list.md#get-operations).

Включает разрешения, предоставляемые ролью `managed-clickhouse.maintenanceTask.editor`.
