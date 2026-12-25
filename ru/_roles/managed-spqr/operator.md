
Роль `managed-spqr.operator` позволяет запускать и останавливать кластеры {{ SPQR }}, а также просматривать и изменять задания на их техническое обслуживание.

Пользователи с этой ролью могут:

* просматривать информацию о [кластерах {{ SPQR }}](../../managed-spqr/concepts/index.md) и назначенных [правах доступа](../../iam/concepts/access-control/index.md) к ним;
* запускать и останавливать кластеры {{ SPQR }};
* просматривать и изменять задания на [техническое обслуживание](../../managed-spqr/concepts/maintenance.md) кластеров;
* просматривать информацию о [хостах](../../managed-spqr/concepts/instance-types.md) кластеров;
* просматривать информацию о [резервных копиях](../../managed-spqr/concepts/backup.md) кластеров;
* просматривать информацию о [базах данных](../../managed-spqr/operations/databases.md#list-db);
* просматривать информацию о [квотах](../../managed-spqr/concepts/limits.md) и [операциях с кластерами](../../managed-spqr/operations/cluster-list.md#get-operations).

Включает разрешения, предоставляемые ролью `managed-spqr.maintenanceTask.editor`.
