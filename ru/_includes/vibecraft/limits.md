#### Квоты {#vc-quotas}

{{ vc-name }} основывается на компонентах {{ src-name }} и {{ yandex-cloud }}, в которых установлены определенные ограничения:
* [Квоты в {{ ca-full-name }}]({{ link-src-docs }}/code-assistant/concepts/limits)
* [Квоты и лимиты в {{ src-full-name }}]({{ link-src-docs }}/sourcecraft/concepts/limits)
* [Квоты и лимиты {{ container-registry-full-name }}](../../container-registry/concepts/limits.md)
* [Квоты и лимиты {{ serverless-containers-full-name }}](../../serverless-containers/concepts/limits.md)
* [Квоты и лимиты {{ lockbox-full-name }}](../../lockbox/concepts/limits.md)
* [Квоты и лимиты {{ ydb-full-name }}](../../ydb/concepts/limits.md)
* [Квоты и лимиты {{ api-gw-full-name }}](../../api-gateway/concepts/limits.md)
* [Квоты и лимиты {{ dns-full-name }}](../../dns/concepts/limits.md)

#### Лимиты {#vc-limits}

Вид ограничения | Значение
--- | ---
Количество одновременно редактируемых проектов | 3
Количество опубликованных проектов | 10

{% note tip %}

Помимо лимитов учитывайте квоты {{ src-name }} и {{ yandex-cloud }}.

На платной подписке {{ src-name }} можно самостоятельно [увеличить квоту нейрокредитов]({{ link-src-docs }}/sourcecraft/operations/increase-neurocredit-quota) или [квоты на время работы CI-процессов и хранилища приватных репозиториев]({{ link-src-docs }}/sourcecraft/operations/increase-resource-quotas). Фактическое потребление сверх объема, включенного в подписку, [оплачивается отдельно]({{ link-src-docs }}/sourcecraft/pricing#payg).

Для увеличения квот публичных репозиториев образовательных и опенсорс-проектов обратитесь в [техническую поддержку]({{ link-console-support }}?createTicket=true).

Если вам необходимо больше ресурсов {{ yandex-cloud }}, увеличьте квоты одним из способов:
* [Сформируйте запрос на увеличение]({{ link-console-quotas }}).
* Обратитесь в [техническую поддержку]({{ link-console-support }}) и расскажите, какие потребляемые квоты нужно увеличить и на сколько.

Управлять квотами {{ yandex-cloud }} позволяет сервис [{{ quota-manager-full-name }}](../../quota-manager/quickstart.md).

{% endnote %}
