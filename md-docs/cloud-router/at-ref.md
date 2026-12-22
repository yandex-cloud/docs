[Документация Yandex Cloud](../index.md) > [Yandex Cloud Router](index.md) > Аудитные логи Audit Trails

# Справочник аудитных логов Yandex Audit Trails

В Audit Trails можно отслеживать [события уровня конфигурации](../audit-trails/concepts/format.md) (Control Plane) сервиса Yandex Cloud Router.

Значение поля `event_type` (_тип события_) включает имя сервиса и имя события.

```text
yandex.cloud.audit.cloudrouter.<имя_события>
```

Имя события | Описание
--- | ---
`AddRoutingInstancePrivateConnection` | Добавление [приватного соединения](../interconnect/concepts/priv-con.md) в [виртуальный маршрутизатор](concepts/routing-instance.md)
`CreateRoutingInstance` | Создание виртуального маршрутизатора
`DeleteRoutingInstance` | Удаление виртуального маршрутизатора
`MoveRoutingInstance` | Перемещение виртуального маршрутизатора в другой каталог
`MoveRoutingInstancePrefix` | Перемещение [IP-префикса](concepts/announces.md) виртуального маршрутизатора в другую [зону доступности](../overview/concepts/geo-scope.md)
`RemoveRoutingInstancePrefixes` | Удаление IP-префиксов из виртуального маршрутизатора
`RemoveRoutingInstancePrivateConnection` | Удаление приватного соединения из виртуального маршрутизатора
`UpdateRoutingInstance` | Изменение параметров виртуального маршрутизатора
`UpdateRoutingInstanceNetworks` | Изменение списка [облачных сетей](../vpc/concepts/network.md#network) и их IP-префиксов в виртуальном маршрутизаторе
`UpdateRoutingInstancePrefixMask` | Изменение маски IP-префикса в виртуальном маршрутизаторе
`UpdateRoutingInstancePrivateConnections` | Изменение списка приватных соединений виртуального маршрутизатора
`UpsertRoutingInstancePrefixes` | Добавление или изменение IP-префиксов в виртуальном маршрутизаторе