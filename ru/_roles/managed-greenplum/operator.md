
Роль `managed-greenplum.operator` позволяет запускать и останавливать кластеры {{ mgp-name }}, управлять заданиями на техническое обслуживание, а также запросами и сессиями в командном центре.

Пользователи с этой ролью могут:

* просматривать информацию о [кластерах {{ mgp-name }}](../../managed-greenplum/concepts/index.md), запускать и останавливать кластеры;
* просматривать информацию о назначенных [правах доступа](../../iam/concepts/access-control/index.md) к кластерам;
* просматривать информацию о заданиях на [техническое обслуживание](../../managed-greenplum/concepts/maintenance.md) кластеров и изменять такие задания;
* просматривать информацию о [хостах](../../managed-greenplum/concepts/instance-types.md) и [резервных копиях](../../managed-greenplum/concepts/backup.md) кластеров;
* просматривать данные [командного центра](../../managed-greenplum/operations/command-center.md), прерывать запросы и сессии, в том числе несколько сессий одновременно, и переносить запросы между [ресурсными группами](../../managed-greenplum/concepts/resource-groups.md);
* просматривать информацию о [квотах](../../managed-greenplum/concepts/limits.md#quotas) и операциях с ресурсами сервиса {{ mgp-full-name }}.

Включает разрешения, предоставляемые ролью `managed-greenplum.maintenanceTask.editor`.
