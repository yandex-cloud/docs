#### Quotas {#quotas}

Custom quotas for a cloud remain in effect when default quotas change.

#|
|| Type of limit | Default value ||
|| {{ ui-key.yacloud_quotas.quotas.smart-web-security.securityProfiles.count }}
`smart-web-security.securityProfiles.count` | 20 ||
|| {{ ui-key.yacloud_quotas.quotas.smart-web-security.advancedRateLimiterProfiles.count }}
`smart-web-security.advancedRateLimiterProfiles.count` | 15 ||
|| {{ ui-key.yacloud_quotas.quotas.smart-web-security.wafProfiles.count }}
`smart-web-security.wafProfiles.count` | 20 ||
|| Number of [SolidWall WAF profiles](../smartwebsecurity/concepts/solidwall-waf.md#resources)
`smart-web-security.solidWafProfiles.count` | 1 ||
|| {{ ui-key.yacloud_quotas.quotas.smart-web-security.securityProfileRules.count }}
`smart-web-security.securityProfileRules.count` | 250 ||
|| {{ ui-key.yacloud_quotas.quotas.smart-web-security.wafProfileExclusionRules.count }}
`smart-web-security.wafProfileExclusionRules.count` | 250 ||
|| {{ ui-key.yacloud_quotas.quotas.smart-web-security.advancedRateLimiterProfileRules.count }}
`smart-web-security.advancedRateLimiterProfileRules.count` | 250 ||
|| {{ ui-key.yacloud_quotas.quotas.smart-web-security.ipMatchers.count }}
`smart-web-security.ipMatchers.count` | 2,500 ||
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
`smart-web-security.ipMatchListItems.count` | 10,000 ||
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

#### Limits {#limits}

**Type of limit** | **Value**
----- | -----
Number of `HTTP header` conditions per rule | 20
Number of `Query Match` conditions per rule | 20
Number of IP addresses, prefixes, or IP address ranges per condition | 10,000
Number of `HTTP method` conditions per rule | 20
Number of `Host` conditions per rule | 20
Regular expression string length | 255 characters
Number of requests per second (RPS) in total for all load balancer [virtual hosts](../application-load-balancer/concepts/http-router.md#virtual-host)<br/> connected to the same security profile^1^ | 20,000
Maximum number of domains per proxy server | 50
Number of target IP addresses per domain | 20
Number of items per IP address list | 100,000
Number of items per ASN list | 2,000
Number of items per string list | 2,000
Number of items per regular expression list | 100

^1^ If you expect more requests per second, contact your {{ yandex-cloud }} account manager.

#### SolidWall WAF limits {#solidwall-waf-limits}

#|
|| **Limit** | **Value** ||
|| Requests per IP address per SolidWall WAF profile | 1,000 requests per second ||
|| Virtual host or route requests per SolidWall WAF profile | 20,000 requests per second ||
|| Size of the request or response body to analyze | 64 KB ||
|| File size to upload | 1 GB ||
|#

Contact support to increase the limits.