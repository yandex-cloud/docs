[Документация Yandex Cloud](../../index.md) > [Yandex Smart Web Security](../index.md) > [Концепции](index.md) > Квоты и лимиты

# Квоты и лимиты Smart Web Security

В сервисе Smart Web Security действуют следующие ограничения:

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
|| Вид ограничения | Значение по умолчанию ||
|| Количество [профилей безопасности](profiles.md)
`smart-web-security.securityProfiles.count` | 20 ||
|| Количество [профилей ARL](arl.md)
`smart-web-security.advancedRateLimiterProfiles.count` | 15 ||
|| Количество [профилей WAF](waf.md)
`smart-web-security.wafProfiles.count` | 20 ||
|| Количество [профилей SolidWall WAF](solidwall-waf.md#resources)
`smart-web-security.solidWafProfiles.count` | 1 ||
|| Суммарное количество [правил профилей безопасности](rules.md)
`smart-web-security.securityProfileRules.count` | 250 ||
|| Суммарное количество [правил-исключений WAF](waf.md#exclusion-rules)
`smart-web-security.wafProfileExclusionRules.count` | 250 ||
|| Суммарное количество [правил в профилях ARL](rules.md#arl-rules)
`smart-web-security.advancedRateLimiterProfileRules.count` | 250 ||
|| Суммарное количество [условий](conditions.md) для сопоставления IP-адресов
`smart-web-security.ipMatchers.count` | 2 500 ||
|| Количество [списков IP-адресов](lists.md#user-rules)
`smart-web-security.ipMatchLists.count` | 20 ||
|| Количество [списков ASN](lists.md#user-rules)
`smart-web-security.asnMatchLists.count` | 20 ||
|| Количество [строковых списков](lists.md#user-rules)
`smart-web-security.strMatchLists.count` | 20 ||
|| Количество [списков регулярных выражений](lists.md#user-rules)
`smart-web-security.regExpMatchLists.count` | 2 ||
|| Количество уникальных [списков IP-адресов](lists.md#user-rules) в одном профиле
`smart-web-security.uniqueIPMatchListsPerProfile.count` | 40 ||
|| Суммарное количество [списков IP-адресов](lists.md#user-rules) в одном профиле (с учетом повторений)
`smart-web-security.ipMatchListsPerProfile.count` | 100 ||
|| Количество уникальных [списков ASN](lists.md#user-rules) в одном профиле
`smart-web-security.uniqueAsnMatchListsPerProfile.count` | 40 ||
|| Суммарное количество [списков ASN](lists.md#user-rules) в одном профиле (с учетом повторений)
`smart-web-security.asnMatchListsPerProfile.count` | 100 ||
|| Количество уникальных [строковых списков](lists.md#user-rules) в одном профиле
`smart-web-security.uniqueStrMatchListsPerProfile.count` | 40 ||
|| Суммарное количество [строковых списков](lists.md#user-rules) в одном профиле (с учетом повторений)
`smart-web-security.strMatchListsPerProfile.count` | 100 ||
|| Количество уникальных [списков регулярных выражений](lists.md#user-rules) в одном профиле
`smart-web-security.uniqueRegExpMatchListsPerProfile.count` | 10 ||
|| Суммарное количество [списков регулярных выражений](lists.md#user-rules) в одном профиле (с учетом повторений)
`smart-web-security.regExpMatchListsPerProfile.count` | 10 ||
|| Количество [элементов](lists.md#list-item-types) в списке IP-адресов
`smart-web-security.ipMatchListItems.count` | 10 000 ||
|| Количество [элементов](lists.md#list-item-types) в списке ASN
`smart-web-security.asnMatchListItems.count` | 200 ||
|| Количество [элементов](lists.md#list-item-types) в строковом списке
`smart-web-security.strMatchListItems.count` | 100 ||
|| Количество [элементов](lists.md#list-item-types) в списке регулярных выражений
`smart-web-security.regExpMatchListItems.count` | 10 ||
|| Суммарное количество [прокси-серверов](domain-protect.md#proxy)
`smart-web-security.loadBalancers.count` | 8 ||
|| Суммарное количество [доменов](domain-protect.md#domain) на всех [прокси-серверах](domain-protect.md#proxy)
`smart-web-security.loadBalancerDomains.count` | 60 ||
|| Количество [доменов](domain-protect.md#domain) на одном [прокси-сервере](domain-protect.md#proxy)
`smart-web-security.loadBalancerDomainsPerBalancer.count` | 30 ||
|| Суммарное количество [шаблонов ответа](response-templates.md)
`smart-web-security.customPages.count` | 20 ||
|#

#### Лимиты {#limits}

**Вид ограничения** | **Значение**
----- | -----
Количество условий `HTTP header` в одном правиле | 20
Количество условий `Query Match` в одном правиле | 20
Количество IP-адресов, префиксов или диапазонов адресов в одном условии | 10 000
Количество условий `HTTP method` в одном правиле | 20
Количество условий `Host` в одном правиле | 20
Длина строки регулярного выражения | 255 символов
Количество запросов в секунду (RPS) суммарно на все [виртуальные хосты](../../application-load-balancer/concepts/http-router.md#virtual-host)<br/> балансировщика, подключенные к одному профилю безопасности^1^ | 20 000
Максимальное количество доменов на одном прокси-сервере | 50
Количество IP-адресов целевых ресурсов для одного домена | 20
Количество элементов в списке IP-адресов | 100 000
Количество элементов в списке ASN | 2 000
Количество элементов в строковом списке | 2 000
Количество элементов в списке регулярных выражений | 100

^1^ Если вы ожидаете большее количество запросов в секунду, обратитесь к вашему аккаунт-менеджеру Yandex Cloud.

#### Лимиты SolidWall WAF {#solidwall-waf-limits}

#|
|| **Лимит** | **Значение** ||
|| Запросы с одного IP-адреса на профиль SolidWall WAF | 1 000 запросов в секунду ||
|| Запросы на виртуальный хост или маршрут на профиль SolidWall WAF | 20 000 запросов в секунду ||
|| Размер анализируемого тела запроса или ответа | 64 КБ ||
|| Размер загружаемого файла | 1 ГБ ||
|#

Увеличить лимиты можно через службу поддержки.