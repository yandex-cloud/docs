
Роль `managed-opensearch.operator` позволяет запускать и останавливать кластеры {{ OS }}, а также просматривать и изменять задания на их техническое обслуживание.

Пользователи с этой ролью могут:

* просматривать информацию о [кластерах {{ OS }}](../../managed-opensearch/concepts/index.md) и назначенных [правах доступа](../../iam/concepts/access-control/index.md) к ним;
* [запускать и останавливать кластеры {{ OS }}](../../managed-opensearch/operations/cluster-stop.md);
* просматривать и изменять задания на [техническое обслуживание](../../managed-opensearch/concepts/maintenance.md) кластеров;
* просматривать информацию о [квотах](../../managed-opensearch/concepts/limits.md) и [операциях с кластерами](../../managed-opensearch/operations/cluster-list.md#get-operations).

Включает разрешения, предоставляемые ролью `managed-opensearch.maintenanceTask.editor`.
