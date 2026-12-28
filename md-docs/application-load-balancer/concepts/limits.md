[Документация Yandex Cloud](../../index.md) > [Yandex Application Load Balancer](../index.md) > [Концепции](index.md) > Квоты и лимиты

# Квоты и лимиты в Application Load Balancer

В сервисе Application Load Balancer действуют следующие ограничения:

* [_Квоты_](https://console.yandex.cloud/cloud?section=quotas) — организационные ограничения, которые можно изменить по запросу в техническую поддержку.
* _Лимиты_ — технические ограничения, обусловленные особенностями архитектуры Yandex Cloud. Изменить лимиты невозможно.

Если вам необходимо больше ресурсов, увеличьте квоты одним из способов:

* [Сформируйте запрос на увеличение](https://console.yandex.cloud/cloud?section=quotas).
* Обратитесь в [техническую поддержку](https://center.yandex.cloud/support) и расскажите, какие потребляемые квоты нужно увеличить и на сколько.


Чтобы запросить увеличение квот, вам нужна [роль](../../iam/roles-reference.md#quota-manager-requestoperator) `quota-manager.requestOperator` или выше (`editor` или `admin`) на соответствующее облако или организацию.

Управлять квотами позволяет сервис [Cloud Quota Manager](../../quota-manager/quickstart.md).

Квоты устанавливаются на облако, если не указано иное.

#### Квоты {#quotas}

#|
|| Вид ограничения | Значение ||
|| Количество [балансировщиков](application-load-balancer.md)
`apploadbalancer.loadBalancers.count` | 4 ||
|| Количество [HTTP-роутеров](http-router.md)
`apploadbalancer.httpRouters.count` | 16 ||
|| Количество [групп бэкендов](backend-group.md)
`apploadbalancer.backendGroups.count` | 32 ||
|| Количество [целевых групп](target-group.md)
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