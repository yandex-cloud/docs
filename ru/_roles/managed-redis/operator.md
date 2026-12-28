
Роль устарела (Deprecated). Используйте роль `managed-valkey.operator`.

Роль `managed-redis.operator` позволяет запускать и останавливать кластеры {{ VLK }}, а также просматривать и изменять задания на их техническое обслуживание.

Пользователи с этой ролью могут:

* просматривать информацию о [кластерах {{ VLK }}](../../managed-valkey/concepts/index.md) и назначенных [правах доступа](../../iam/concepts/access-control/index.md) к ним;
* [запускать и останавливать кластеры {{ VLK }}](../../managed-valkey/operations/cluster-stop.md);
* просматривать и изменять задания на [техническое обслуживание](../../managed-valkey/concepts/maintenance.md) кластеров;
* просматривать информацию о [хостах](../../managed-valkey/concepts/instance-types.md) кластеров;
* просматривать информацию о [резервных копиях](../../managed-valkey/concepts/backup.md) кластеров;
* просматривать информацию о [шардах](../../managed-valkey/concepts/sharding.md);
* просматривать информацию об алертах;
* [переключать мастер-хост](../../managed-valkey/operations/failover.md);
* просматривать информацию о [квотах](../../managed-valkey/concepts/limits.md) и [операциях с кластерами](../../managed-valkey/operations/cluster-list.md#get-operations).

Включает разрешения, предоставляемые ролью `managed-redis.maintenanceTask.editor`.
