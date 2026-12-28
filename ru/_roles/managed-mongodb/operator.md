
Роль устарела (Deprecated). Используйте роль `storedoc.operator`.

Роль `managed-mongodb.operator` позволяет запускать и останавливать кластеры {{ SD }}, а также просматривать и изменять задания на их техническое обслуживание.

Пользователи с этой ролью могут:

* просматривать информацию о [кластерах {{ SD }}](../../storedoc/concepts/index.md) и назначенных [правах доступа](../../iam/concepts/access-control/index.md) к ним;
* [запускать и останавливать кластеры {{ SD }}](../../storedoc/operations/cluster-stop.md);
* просматривать и изменять задания на [техническое обслуживание](../../storedoc/concepts/maintenance.md) кластеров;
* просматривать информацию о [хостах](../../storedoc/concepts/instance-types.md) кластеров;
* просматривать информацию о [резервных копиях](../../storedoc/concepts/backup.md) кластеров;
* просматривать информацию о [базах данных](../../storedoc/operations/databases.md#list-db);
* просматривать информацию о [шардах](../../storedoc/concepts/sharding.md);
* просматривать информацию об алертах;
* [перезапускать хосты](../../storedoc/operations/hosts.md#restart) кластеров;
* [переключать мастер-хост](../../storedoc/operations/stepdown.md);
* просматривать информацию о [квотах](../../storedoc/concepts/limits.md) и [операциях с кластерами](../../storedoc/operations/cluster-list.md#get-operations).

Включает разрешения, предоставляемые ролью `managed-mongodb.maintenanceTask.editor`.
