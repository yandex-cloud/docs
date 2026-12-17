
Роль `backup.viewer` позволяет просматривать информацию о защищаемых ресурсах, подключенных к сервису {{ backup-name }}, о политиках резервного копирования и резервных копиях, а также о квотах сервиса, облаке и каталоге.

Пользователи с этой ролью могут:
* просматривать информацию о подключенных [провайдерах](../../backup/concepts/index.md#providers) резервного копирования;
* просматривать информацию о назначенных [правах доступа](../../iam/concepts/access-control/index.md) к политикам резервного копирования;
* просматривать информацию о [политиках резервного копирования](../../backup/concepts/policy.md) и привязанных к ним [ресурсах](../../backup/concepts/index.md#protected-resources);
* просматривать информацию о [подключенных](../../backup/concepts/vm-connection/index.md) к {{ backup-name }} ресурсах;
* просматривать информацию о [резервных копиях](../../backup/concepts/backup.md);
* просматривать информацию о [квотах](../../backup/concepts/limits.md#backup-quotas) сервиса {{ backup-name }};
* просматривать информацию об [облаке](../../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../../resource-manager/concepts/resources-hierarchy.md#folder) и его статистику.

Включает разрешения, предоставляемые ролью `backup.auditor`.

Назначить роль `backup.viewer` может пользователь с ролью `admin` в облаке или `backup.admin` в каталоге.