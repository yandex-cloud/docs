
Роль `cloud-router.policyEditor` позволяет управлять маршрутными политиками, наборами IP-префиксов и наборами значений атрибута BGP community в {{ cr-name }}.

Пользователи с этой ролью могут:

* просматривать, создавать, изменять и удалять маршрутные политики, наборы IP-префиксов и наборы значений атрибута BGP community, а также перемещать эти ресурсы между [каталогами](../../resource-manager/concepts/resources-hierarchy.md#folder);
* просматривать информацию о [виртуальных маршрутизаторах](../../cloud-router/concepts/routing-instance.md), связанных с ними ресурсах и пирингах;
* просматривать информацию о [квотах](../../cloud-router/concepts/limits.md) сервиса {{ cr-name }}, [облаке](../../resource-manager/concepts/resources-hierarchy.md#cloud) и каталоге.

Включает разрешения, предоставляемые ролью `cloud-router.viewer`.
