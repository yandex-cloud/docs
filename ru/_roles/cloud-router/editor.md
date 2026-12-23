
Роль `cloud-router.editor` позволяет управлять виртуальными маршрутизаторами, маршрутными политиками, наборами IP-префиксов и наборами значений атрибута BGP community, а также просматривать информацию о ресурсах сервиса {{ cr-name }}.

Пользователи с этой ролью могут:
* просматривать информацию о [Routing Instance](../../cloud-router/concepts/routing-instance.md), а также создавать, изменять и удалять их;
* добавлять, изменять и удалять [IP-префиксы](../../cloud-router/concepts/announces.md) облачных [подсетей](../../vpc/concepts/network.md#subnet) в Routing Instance;
* просматривать, создавать, изменять и удалять маршрутные политики, наборы IP-префиксов и наборы значений атрибута BGP community, а также перемещать эти ресурсы между каталогами;
* просматривать информацию о квотах сервиса {{ cr-name }};
* просматривать информацию об [облаке](../../resource-manager/concepts/resources-hierarchy.md#cloud);
* просматривать информацию о [каталоге](../../resource-manager/concepts/resources-hierarchy.md#folder).

Включает разрешения, предоставляемые ролями `cloud-router.prefixEditor` и `cloud-router.policyEditor`.