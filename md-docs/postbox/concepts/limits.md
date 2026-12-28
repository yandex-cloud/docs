[Документация Yandex Cloud](../../index.md) > [Yandex Cloud Postbox](../index.md) > [Концепции](index.md) > Квоты и лимиты

# Квоты и лимиты в Yandex Cloud Postbox

В сервисе Yandex Cloud Postbox действуют следующие ограничения:

* [_Квоты_](https://console.yandex.cloud/cloud?section=quotas) — организационные ограничения, которые можно изменить по запросу в техническую поддержку.
* _Лимиты_ — технические ограничения, обусловленные особенностями архитектуры Yandex Cloud. Изменить лимиты невозможно.

Если вам необходимо больше ресурсов, увеличьте квоты одним из способов:

* [Сформируйте запрос на увеличение](https://console.yandex.cloud/cloud?section=quotas).
* Обратитесь в [техническую поддержку](https://center.yandex.cloud/support) и расскажите, какие потребляемые квоты нужно увеличить и на сколько.


Чтобы запросить увеличение квот, вам нужна [роль](../../iam/roles-reference.md#quota-manager-requestoperator) `quota-manager.requestOperator` или выше (`editor` или `admin`) на соответствующее облако или организацию.

Управлять квотами позволяет сервис [Cloud Quota Manager](../../quota-manager/quickstart.md).

#### Квоты {#postbox-quotas}

#|
|| Вид ограничения | Значение ||
|| Максимальное количество получателей, указанных в одном письме
`postbox.recipients_per_email.count` | 200 ||
|| Максимальный размер письма вместе с [вложениями](restrictions.md)
`postbox.email.size` | 30 МБ ||
|| Максимальное количество [адресов](glossary.md#address) 
`postbox.identities.count` | 10 ||
|| Максимальная скорость отправки писем 
`postbox.send.rate` | 1 письмо в секунду ||
|| Максимальная частота вызовов метода [SendBulkEmail](../operations/send-bulk-email.md) в одном облаке
`postbox.send_bulk.rate` | 1 запрос в секунду ||
|| Максимальное количество писем, которое можно [отправить](../operations/send-email.md#send-email) за интервал времени, равный 24 часам
`postbox.emailsSent.count` | 200 ||
|| Максимальное количество [конфигураций](glossary.md#configuration)
`postbox.configurationSets.count` | 10 ||
|#

#### Лимиты {#postbox-limits}

Для метода [SendBulkEmail](../operations/send-bulk-email.md) действуют следующие лимиты:

#|
|| Вид ограничения | Значение ||
|| Максимальное количество элементов `BulkEmailEntries` в одном запросе | 50 ||
|| Максимальное суммарное количество получателей во всех элементах `BulkEmailEntries`^1^ | 500 ||
|| Максимальный суммарный размер темы и тела общего шаблона (`TemplateContent.Subject`, `TemplateContent.Text` и `TemplateContent.Html`) | 1 МБ ||
|| Максимальное количество переменных в общем шаблоне | 50 ||
|#

^1^ При подсчете получателей учитываются адреса из `ToAddresses`, `CcAddresses` и `BccAddresses`.