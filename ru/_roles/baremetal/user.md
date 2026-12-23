
Роль `baremetal.user` позволяет использовать [виртуальные сегменты сети (VRF)](../../baremetal/concepts/private-network.md#vrf-segment) и просматривать информацию о ресурсах {{ baremetal-full-name }}.

Например, с этой ролью можно использовать VRF при создании [пиринга](../../cloud-router/operations/peering-bms-onprem-create.md). Для создания самого пиринга нужны права в {{ cr-name }}.

Пользователи с этой ролью могут просматривать информацию:

* о [серверах](../../baremetal/concepts/servers.md) и их [конфигурациях](../../baremetal/concepts/server-configurations.md);
* о [приватных подсетях](../../baremetal/concepts/private-network.md#private-subnet) и VRF;
* о загруженных образах операционных систем серверов;
* о [квотах](../../baremetal/concepts/limits.md#baremetal-quotas) сервиса {{ baremetal-name }};
* о [каталоге](../../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролью `baremetal.viewer`.
