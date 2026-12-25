
Роль `managed-postgresql.operator` позволяет запускать и останавливать кластеры {{ PG }}, а также просматривать и изменять задания на их техническое обслуживание.

Пользователи с этой ролью могут:

* просматривать информацию о [кластерах {{ PG }}](../../managed-postgresql/concepts/index.md) и назначенных [правах доступа](../../iam/concepts/access-control/index.md) к ним;
* [запускать и останавливать кластеры {{ PG }}](../../managed-postgresql/operations/cluster-stop.md);
* просматривать и изменять задания на [техническое обслуживание](../../managed-postgresql/concepts/maintenance.md) кластеров;
* просматривать информацию о [хостах](../../managed-postgresql/concepts/instance-types.md) кластеров;
* просматривать информацию о [резервных копиях](../../managed-postgresql/concepts/backup.md) кластеров;
* просматривать информацию о [базах данных](../../managed-postgresql/operations/databases.md#list-db);
* просматривать информацию об алертах;
* просматривать результаты [диагностики производительности](../../managed-postgresql/operations/performance-diagnostics.md);
* [переключать мастер-хост](../../managed-postgresql/operations/update.md#start-manual-failover);
* просматривать информацию о [квотах](../../managed-postgresql/concepts/limits.md) и [операциях с кластерами](../../managed-postgresql/operations/cluster-list.md#get-operations).

Включает разрешения, предоставляемые ролью `managed-postgresql.maintenanceTask.editor`.
