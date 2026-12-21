[Документация Yandex Cloud](../../index.md) > [Yandex Managed Service for Sharded PostgreSQL](../index.md) > [Концепции](index.md) > Квоты и лимиты

# Квоты и лимиты в Managed Service for Sharded PostgreSQL


В сервисе Managed Service for Sharded PostgreSQL действуют следующие ограничения:

* [_Квоты_](https://console.yandex.cloud/cloud?section=quotas) — организационные ограничения, которые можно изменить по запросу в техническую поддержку.
* _Лимиты_ — технические ограничения, обусловленные особенностями архитектуры Yandex Cloud. Изменить лимиты невозможно.

Если вам необходимо больше ресурсов, увеличьте квоты одним из способов:

* [Сформируйте запрос на увеличение](https://console.yandex.cloud/cloud?section=quotas).
* Обратитесь в [техническую поддержку](https://center.yandex.cloud/support) и расскажите, какие потребляемые квоты нужно увеличить и на сколько.


Чтобы ваш запрос был рассмотрен, у вас должна быть [роль](../../iam/roles-reference.md#quota-manager-requestoperator) `quota-manager.requestOperator` или выше (`editor` или `admin`).

Управлять квотами позволяет сервис [Cloud Quota Manager](../../quota-manager/quickstart.md).

#### Квоты {#mspqr-quotas}

#|
|| **Вид ограничения** | **Значение** ||
|| Длительность соединения | 12 часов ||
|| Количество кластеров в одном облаке
`mdb.clusters.count` | 16 ||
|| Суммарное количество ядер процессора для всех хостов баз данных в одном облаке
`mdb.cpu.count` | 64 ||
|| Суммарный объем виртуальной памяти для всех хостов баз данных в одном облаке
`mdb.memory.size` | 512 ГБ ||
|| Суммарный объем хранилищ для всех кластеров в одном облаке
`mdb.ssd.size` | 4 096 ГБ ||
|| Количество GPU 
`mdb.gpu.count` | 0 ||
|#

#### Лимиты {#mspqr-limits}

Лимиты кластеров PostgreSQL описаны в [документации Managed Service for PostgreSQL](../../managed-postgresql/concepts/limits.md#mpg-limits).

#|
|| **Вид ограничения** | **Минимальное значение** | **Максимальное значение** ||
|| Класс хоста | m3-c2-m16 (2 × [50%](../../compute/concepts/performance-levels.md) vCPU Intel Ice Lake, 16 ГБ RAM) | m4a-c80-m640 (80 vCPU AMD Zen 3, 640 ГБ RAM) ||
|| Количество шардов в кластере | 1 | Не ограничено ||
|| Количество хостов `INFRA` в кластере (стандартное шардирование) | 1 | 7 ||
|| Количество хостов `ROUTER` в кластере (расширенное шардирование) | 1 | 100 ||
|| Количество хостов `COORDINATOR` в кластере (расширенное шардирование) | 1 | 3 ||
|| Размер хранилища на локальных SSD-дисках | 10 ГБ | 20 ГБ ||
|#