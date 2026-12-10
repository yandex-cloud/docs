---
title: '{{ TF }} reference for {{ sws-full-name }}'
description: This page gives information about the {{ TF }} provider resources and data sources supported by {{ sws-full-name }}.
alternate:
  - href: en/smartwebsecurity/tf-ref.md
    type: text/markdown
    title: Markdown version
---

# {{ TF }} reference for {{ sws-full-name }}

{% include [terraform-ref-intro](../_includes/terraform-ref-intro.md) %}

## Resources {#resources}

{{ sws-full-name }} supports the following {{ TF }} provider resources:

| **{{ TF }} resource** | **{{ yandex-cloud }} resource** |
| --- | --- |
| [sws_security_profile]({{ tf-provider-resources-link }}/sws_security_profile) | [Security profile](./concepts/profiles.md) |
| [sws_waf_profile]({{ tf-provider-resources-link }}/sws_waf_profile) | [WAF profiles](./concepts/waf.md) |
| [sws_advanced_rate_limiter_profile]({{ tf-provider-resources-link }}/sws_advanced_rate_limiter_profile) | [ARL profile](./concepts/arl.md) |
| [sws_load_balancer]({{ tf-provider-resources-link }}/sws_load_balancer) | [Proxy server](./concepts/domain-protect.md#proxy) |
| [sws_domain]({{ tf-provider-resources-link }}/sws_domain) | [Domain](./concepts/domain-protect.md#domain) |
| [sws_match_list]({{ tf-provider-resources-link }}/sws_match_list) | [Custom list](./concepts/lists.md#user-rules) |

## Data sources {#data-sources}

{{ sws-full-name }} supports the following {{ TF }} provider data sources:

| **{{ TF }} data source** | **Description** |
| --- | --- |
| [sws_security_profile]({{ tf-provider-datasources-link }}/sws_security_profile) | [Security profile](./concepts/profiles.md) information |
| [sws_waf_profile]({{ tf-provider-datasources-link }}/sws_waf_profile) | [WAF profile](./concepts/waf.md) information |
| [sws_waf_rule_set_descriptor]({{ tf-provider-datasources-link }}/sws_waf_rule_set_descriptor) | [Basic rule set](./concepts/waf.md#rules-set) information |
| [sws_advanced_rate_limiter_profile]({{ tf-provider-datasources-link }}/sws_advanced_rate_limiter_profile) | [ARL profile](./concepts/arl.md) information |
| [sws_load_balancer]({{ tf-provider-datasources-link }}/sws_load_balancer) | [Proxy server](./concepts/domain-protect.md#proxy) information |
| [sws_domain]({{ tf-provider-datasources-link }}/sws_domain) | [Domain](./concepts/domain-protect.md#domain) information |
| [sws_match_list]({{ tf-provider-datasources-link }}/sws_match_list) | [Custom list](./concepts/lists.md#user-rules) information |
