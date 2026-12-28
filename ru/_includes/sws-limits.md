#### Квоты {#quotas}

#|
|| Вид ограничения | Значение по умолчанию ||
|| {{ ui-key.yacloud_quotas.quotas.smart-web-security.securityProfiles.count }}
`smart-web-security.securityProfiles.count` | 20 ||
|| {{ ui-key.yacloud_quotas.quotas.smart-web-security.advancedRateLimiterProfiles.count }}
`smart-web-security.advancedRateLimiterProfiles.count` | 15 ||
|| {{ ui-key.yacloud_quotas.quotas.smart-web-security.wafProfiles.count }}
`smart-web-security.wafProfiles.count` | 20 ||
|| Количество [профилей SolidWall WAF](../smartwebsecurity/concepts/solidwall-waf.md#resources)
`smart-web-security.solidWafProfiles.count` | 1 ||
|| {{ ui-key.yacloud_quotas.quotas.smart-web-security.securityProfileRules.count }}
`smart-web-security.securityProfileRules.count` | 250 ||
|| {{ ui-key.yacloud_quotas.quotas.smart-web-security.wafProfileExclusionRules.count }}
`smart-web-security.wafProfileExclusionRules.count` | 250 ||
|| {{ ui-key.yacloud_quotas.quotas.smart-web-security.advancedRateLimiterProfileRules.count }}
`smart-web-security.advancedRateLimiterProfileRules.count` | 250 ||
|| {{ ui-key.yacloud_quotas.quotas.smart-web-security.ipMatchers.count }}
`smart-web-security.ipMatchers.count` | 2 500 ||
|| {{ ui-key.yacloud_quotas.quotas.smart-web-security.ipMatchLists.count }}
`smart-web-security.ipMatchLists.count` | 20 ||
|| {{ ui-key.yacloud_quotas.quotas.smart-web-security.asnMatchLists.count }}
`smart-web-security.asnMatchLists.count` | 20 ||
|| {{ ui-key.yacloud_quotas.quotas.smart-web-security.strMatchLists.count }}
`smart-web-security.strMatchLists.count` | 20 ||
|| {{ ui-key.yacloud_quotas.quotas.smart-web-security.regExpMatchLists.count }}
`smart-web-security.regExpMatchLists.count` | 2 ||
|| {{ ui-key.yacloud_quotas.quotas.smart-web-security.uniqueIPMatchListsPerProfile.count }}
`smart-web-security.uniqueIPMatchListsPerProfile.count` | 40 ||
|| {{ ui-key.yacloud_quotas.quotas.smart-web-security.ipMatchListsPerProfile.count }}
`smart-web-security.ipMatchListsPerProfile.count` | 100 ||
|| {{ ui-key.yacloud_quotas.quotas.smart-web-security.uniqueAsnMatchListsPerProfile.count }}
`smart-web-security.uniqueAsnMatchListsPerProfile.count` | 40 ||
|| {{ ui-key.yacloud_quotas.quotas.smart-web-security.asnMatchListsPerProfile.count }}
`smart-web-security.asnMatchListsPerProfile.count` | 100 ||
|| {{ ui-key.yacloud_quotas.quotas.smart-web-security.uniqueStrMatchListsPerProfile.count }}
`smart-web-security.uniqueStrMatchListsPerProfile.count` | 40 ||
|| {{ ui-key.yacloud_quotas.quotas.smart-web-security.strMatchListsPerProfile.count }}
`smart-web-security.strMatchListsPerProfile.count` | 100 ||
|| {{ ui-key.yacloud_quotas.quotas.smart-web-security.uniqueRegExpMatchListsPerProfile.count }}
`smart-web-security.uniqueRegExpMatchListsPerProfile.count` | 10 ||
|| {{ ui-key.yacloud_quotas.quotas.smart-web-security.regExpMatchListsPerProfile.count }}
`smart-web-security.regExpMatchListsPerProfile.count` | 10 ||
|| {{ ui-key.yacloud_quotas.quotas.smart-web-security.ipMatchListItems.count }}
`smart-web-security.ipMatchListItems.count` | 10 000 ||
|| {{ ui-key.yacloud_quotas.quotas.smart-web-security.asnMatchListItems.count }}
`smart-web-security.asnMatchListItems.count` | 200 ||
|| {{ ui-key.yacloud_quotas.quotas.smart-web-security.strMatchListItems.count }}
`smart-web-security.strMatchListItems.count` | 100 ||
|| {{ ui-key.yacloud_quotas.quotas.smart-web-security.regExpMatchListItems.count }}
`smart-web-security.regExpMatchListItems.count` | 10 ||
|| {{ ui-key.yacloud_quotas.quotas.smart-web-security.loadBalancers.count }}
`smart-web-security.loadBalancers.count` | 8 ||
|| {{ ui-key.yacloud_quotas.quotas.smart-web-security.loadBalancerDomains.count }}
`smart-web-security.loadBalancerDomains.count` | 60 ||
|| {{ ui-key.yacloud_quotas.quotas.smart-web-security.loadBalancerDomainsPerBalancer.count }}
`smart-web-security.loadBalancerDomainsPerBalancer.count` | 30 ||
|| {{ ui-key.yacloud_quotas.quotas.smart-web-security.customPages.count }}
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
Количество запросов в секунду (RPS) суммарно на все [виртуальные хосты](../application-load-balancer/concepts/http-router.md#virtual-host)<br/> балансировщика, подключенные к одному профилю безопасности^1^ | 20 000
Максимальное количество доменов на одном прокси-сервере | 50
Количество IP-адресов целевых ресурсов для одного домена | 20
Количество элементов в списке IP-адресов | 100 000
Количество элементов в списке ASN | 2 000
Количество элементов в строковом списке | 2 000
Количество элементов в списке регулярных выражений | 100

^1^ Если вы ожидаете большее количество запросов в секунду, обратитесь к вашему аккаунт-менеджеру {{ yandex-cloud }}.

#### Лимиты SolidWall WAF {#solidwall-waf-limits}

#|
|| **Лимит** | **Значение** ||
|| Запросы с одного IP-адреса на профиль SolidWall WAF | 1 000 запросов в секунду ||
|| Запросы на виртуальный хост или маршрут на профиль SolidWall WAF | 20 000 запросов в секунду ||
|| Размер анализируемого тела запроса или ответа | 64 КБ ||
|| Размер загружаемого файла | 1 ГБ ||
|#

Увеличить лимиты можно через службу поддержки.