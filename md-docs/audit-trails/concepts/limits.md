[Документация Yandex Cloud](../../index.md) > [Yandex Audit Trails](../index.md) > [Концепции](index.md) > Квоты и лимиты

# Квоты и лимиты в Yandex Audit Trails

В сервисе Yandex Audit Trails действуют следующие ограничения:

* [_Квоты_](https://console.yandex.cloud/cloud?section=quotas) — организационные ограничения, которые можно изменить по запросу в техническую поддержку.
* _Лимиты_ — технические ограничения, обусловленные особенностями архитектуры Yandex Cloud. Изменить лимиты невозможно.

Если вам необходимо больше ресурсов, увеличьте квоты одним из способов:

* [Сформируйте запрос на увеличение](https://console.yandex.cloud/cloud?section=quotas).
* Обратитесь в [техническую поддержку](https://center.yandex.cloud/support) и расскажите, какие потребляемые квоты нужно увеличить и на сколько.


Чтобы запросить увеличение квот, вам нужна [роль](../../iam/roles-reference.md#quota-manager-requestoperator) `quota-manager.requestOperator` или выше (`editor` или `admin`) на соответствующее облако или организацию.

Управлять квотами позволяет сервис [Cloud Quota Manager](../../quota-manager/quickstart.md).

Квоты устанавливаются на облако, если не указано иное.

#### Квоты {#audit-trails-quotas}

#|
|| Вид ограничения | Значение ||
|| Количество [трейлов](trail.md)
`audit-trails.trails.count` | 3 ||
|#