[Документация Yandex Cloud](../index.md) > [Yandex Cloud Interconnect](index.md) > Аудитные логи Audit Trails

# Справочник аудитных логов Yandex Audit Trails

В Audit Trails можно отслеживать [события уровня конфигурации](../audit-trails/concepts/format.md) (Control Plane) сервиса Yandex Cloud Interconnect.

Значение поля `event_type` (_тип события_) включает имя сервиса и имя события.

```text
yandex.cloud.audit.cic.<имя_события>
```

Имя события | Описание
--- | ---
`CreatePrivateConnection` | Создание [приватного соединения](concepts/priv-con.md)
`CreatePublicConnection` | Создание [публичного соединения](concepts/pub-con.md)
`CreateTrunkConnection` | Создание [транкового подключения](concepts/trunk.md)
`DeletePrivateConnection` | Удаление приватного соединения
`DeletePublicConnection` | Удаление публичного соединения
`DeleteTrunkConnection` | Удаление транкового подключения
`MovePrivateConnection` | Перемещение приватного соединения в другой каталог
`MovePublicConnection` | Перемещение публичного соединения в другой каталог
`MoveTrunkConnection` | Перемещение транкового подключения в другой каталог
`RemovePrivateConnectionStaticRoute` | Удаление [статических маршрутов](operations/priv-con-update.md) из приватного соединения
`UpdatePrivateConnection` | Изменение параметров приватного соединения
`UpdatePublicConnection` | Изменение параметров публичного соединения
`UpdateTrunkConnection` | Изменение параметров транкового подключения
`UpsertPrivateConnectionStaticRoute` | Добавление или изменение статических маршрутов приватного соединения