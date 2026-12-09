
Роль `cloud-registry.artifacts.scanner` позволяет сканировать артефакты в реестрах на наличие уязвимостей, а также скачивать артефакты, просматривать информацию об артефактах и реестрах, о назначенных правах доступа к реестрам, а также о квотах сервиса {{ cloud-registry-name }}.

Пользователи с этой ролью могут:
* сканировать [артефакты](../../../cloud-registry/concepts/artifacts/index.md) в [реестрах](../../../cloud-registry/concepts/registry.md) на наличие уязвимостей;
* просматривать настройки и результаты сканирования артефактов на наличие уязвимостей;
* просматривать информацию об артефактах и скачивать их;
* просматривать информацию о реестрах;
* просматривать политики доступа к реестрам;
* просматривать информацию о назначенных [правах доступа](../../../iam/concepts/access-control/index.md) к реестрам, папкам внутри реестров и артефактам;
* просматривать информацию о [политиках жизненного цикла](../../../cloud-registry/concepts/lifecycle-policy.md) реестров;
* просматривать информацию о статусе заданий [миграции](../../../container-registry/tutorials/container-registry-migration.md) с {{ container-registry-name }} на {{ cloud-registry-name }};
* просматривать информацию о квотах сервиса {{ cloud-registry-name }};
* просматривать информацию об [облаке](../../../resource-manager/concepts/resources-hierarchy.md#cloud) и [каталоге](../../../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `cloud-registry.viewer`.