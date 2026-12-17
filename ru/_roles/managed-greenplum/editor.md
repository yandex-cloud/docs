
Роль `managed-greenplum.editor` позволяет управлять кластерами {{ mgp-name }} в сервисе {{ mgp-full-name }}.

Пользователи с этой ролью могут:
* просматривать информацию о [кластерах {{ mgp-name }}](../../managed-greenplum/concepts/index.md), а также создавать, использовать, изменять, удалять, запускать и останавливать их;
* просматривать информацию о назначенных [правах доступа](../../iam/concepts/access-control/index.md) к кластерам {{ mgp-name }};
* просматривать информацию о заданиях на [техническое обслуживание](../../managed-greenplum/concepts/maintenance.md) кластеров {{ mgp-name }} и изменять такие задания;
* просматривать информацию о [хостах](../../managed-greenplum/concepts/instance-types.md) кластеров {{ mgp-name }}, а также создавать, изменять и удалять их;
* просматривать информацию о [резервных копиях](../../managed-greenplum/concepts/backup.md) кластеров {{ mgp-name }}, создавать и удалять резервные копии кластеров, а также восстанавливать кластеры из резервных копий;
* просматривать логи работы кластеров {{ mgp-name }};
* просматривать данные [командного центра](../../managed-greenplum/operations/command-center.md), прерывать запросы и сессии и переносить запросы между ресурсными группами;
* просматривать информацию о [квотах](../../managed-greenplum/concepts/limits.md#quotas) сервиса {{ mgp-full-name }};
* просматривать информацию об операциях с ресурсами сервиса {{ mgp-full-name }}.

Включает разрешения, предоставляемые ролями `managed-greenplum.viewer`, `managed-greenplum.user`, `managed-greenplum.restorer` и `managed-greenplum.operator`.

Для создания кластеров {{ mgp-name }} в сервисе {{ mgp-full-name }} дополнительно необходима роль `vpc.user`.