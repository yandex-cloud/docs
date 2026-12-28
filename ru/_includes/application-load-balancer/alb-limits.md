#### Квоты {#quotas}

#|
|| Вид ограничения | Значение ||
|| {{ ui-key.yacloud_quotas.quotas.apploadbalancer.loadBalancers.count }}
`apploadbalancer.loadBalancers.count` | 4 ||
|| {{ ui-key.yacloud_quotas.quotas.apploadbalancer.httpRouters.count }}
`apploadbalancer.httpRouters.count` | 16 ||
|| {{ ui-key.yacloud_quotas.quotas.apploadbalancer.backendGroups.count }}
`apploadbalancer.backendGroups.count` | 32 ||
|| {{ ui-key.yacloud_quotas.quotas.apploadbalancer.targetGroups.count }}
`apploadbalancer.targetGroups.count` | 32 ||
|#

#### Лимиты {#limits}

Вид ограничения | Значение
----- | -----
Максимальное количество ресурсов в целевой группе | 256
Максимальное количество бэкендов в группе бэкендов | 8
Максимальное количество виртуальных хостов в HTTP-роутере | 64
Максимальное количество маршрутов в одном HTTP-роутере | 128
Максимальное количество обработчиков на один L7-балансировщик | 8
Максимальное количество обработчиков SNI на один L7-балансировщик | 32
Максимальное количество заголовков authority, которое можно указать в виртуальном хосте | 32