
Роль `managed-mysql.operator` позволяет запускать и останавливать кластеры {{ MY }}, а также просматривать и изменять задания на их техническое обслуживание.

Пользователи с этой ролью могут:

* просматривать информацию о [кластерах {{ MY }}](../../managed-mysql/concepts/index.md) и назначенных [правах доступа](../../iam/concepts/access-control/index.md) к ним;
* [запускать и останавливать кластеры {{ MY }}](../../managed-mysql/operations/cluster-stop.md);
* просматривать и изменять задания на [техническое обслуживание](../../managed-mysql/concepts/maintenance.md) кластеров;
* просматривать информацию о [хостах](../../managed-mysql/concepts/instance-types.md) кластеров;
* просматривать информацию о [резервных копиях](../../managed-mysql/concepts/backup.md) кластеров;
* просматривать информацию о [базах данных](../../managed-mysql/operations/databases.md#list-db);
* просматривать информацию об алертах;
* просматривать результаты [диагностики производительности](../../managed-mysql/operations/performance-diagnostics.md);
* [переключать мастер-хост](../../managed-mysql/operations/update.md#start-manual-failover);
* просматривать информацию о [квотах](../../managed-mysql/concepts/limits.md) и [операциях с кластерами](../../managed-mysql/operations/cluster-list.md#get-operations).

Включает разрешения, предоставляемые ролью `managed-mysql.maintenanceTask.editor`.
