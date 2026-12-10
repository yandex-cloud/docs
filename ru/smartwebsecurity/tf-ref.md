---
title: Справочник {{ TF }} для {{ sws-full-name }}
description: На этой странице приведен справочник ресурсов и источников данных провайдера {{ TF }}, которые поддерживаются для сервиса {{ sws-full-name }}.
alternate:
  - href: ru/smartwebsecurity/tf-ref.md
    type: text/markdown
    title: Markdown version
---

# Справочник {{ TF }} для {{ sws-full-name }}

{% include [terraform-ref-intro](../_includes/terraform-ref-intro.md) %}

## Ресурсы {#resources}

Для {{ sws-full-name }} поддерживаются следующие ресурсы провайдера {{ TF }}:

| **Ресурс {{ TF }}** | **Ресурс {{ yandex-cloud }}** |
| --- | --- |
| [sws_security_profile]({{ tf-provider-resources-link }}/sws_security_profile) | [Профиль безопасности](./concepts/profiles.md) |
| [sws_waf_profile]({{ tf-provider-resources-link }}/sws_waf_profile) | [Профили WAF](./concepts/waf.md) |
| [sws_advanced_rate_limiter_profile]({{ tf-provider-resources-link }}/sws_advanced_rate_limiter_profile) | [Профиль ARL](./concepts/arl.md) |
| [sws_load_balancer]({{ tf-provider-resources-link }}/sws_load_balancer) | [Прокси-сервер](./concepts/domain-protect.md#proxy) |
| [sws_domain]({{ tf-provider-resources-link }}/sws_domain) | [Домен](./concepts/domain-protect.md#domain) |
| [sws_match_list]({{ tf-provider-resources-link }}/sws_match_list) | [Пользовательский список](./concepts/lists.md#user-rules) |

## Источники данных {#data-sources}

Для {{ sws-full-name }} поддерживаются следующие источники данных провайдера {{ TF }}:

| **Источник данных {{ TF }}** | **Описание** |
| --- | --- |
| [sws_security_profile]({{ tf-provider-datasources-link }}/sws_security_profile) | Информация о [профиле безопасности](./concepts/profiles.md) |
| [sws_waf_profile]({{ tf-provider-datasources-link }}/sws_waf_profile) | Информация о [профиле WAF](./concepts/waf.md) |
| [sws_waf_rule_set_descriptor]({{ tf-provider-datasources-link }}/sws_waf_rule_set_descriptor) | Информация о [наборе базовых правил](./concepts/waf.md#rules-set) |
| [sws_advanced_rate_limiter_profile]({{ tf-provider-datasources-link }}/sws_advanced_rate_limiter_profile) | Информация о [профиле ARL](./concepts/arl.md) |
| [sws_load_balancer]({{ tf-provider-datasources-link }}/sws_load_balancer) | Информация о [прокси-сервере](./concepts/domain-protect.md#proxy) |
| [sws_domain]({{ tf-provider-datasources-link }}/sws_domain) | Информация о [домене](./concepts/domain-protect.md#domain) |
| [sws_match_list]({{ tf-provider-datasources-link }}/sws_match_list) | Информация о [пользовательском списке](./concepts/lists.md#user-rules) |
