---
title: Обзор {{ sws-full-name }}
description: Что такое {{ sws-full-name }}, какие типы угроз он помогает предотвращать и из каких компонентов состоит защита веб-приложений.
alternate:
  - href: ru/smartwebsecurity/concepts/index.md
    type: text/markdown
    title: Markdown version
---

# Обзор сервиса {{ sws-full-name }}

{% include [about-sws](../../_includes/smartwebsecurity/about-sws.md) %}

## Принцип работы {#how-it-works}

{{ sws-name }} проверяет HTTP-запросы к защищаемому ресурсу на соответствие [правилам](rules.md), заданным в [профиле безопасности](profiles.md). Профиль безопасности можно подключить к [виртуальному хосту L7-балансировщика](../operations/host-connect.md#host), [домену](../operations/host-connect.md#domain) или [API-шлюзу](../operations/host-connect.md#gateway). В зависимости от результатов проверки запросы направляются к защищаемому ресурсу, блокируются или отправляются в сервис [{{ captcha-full-name }}](../../smartcaptcha/) для дополнительной верификации.

![schema](../../_assets/smartwebsecurity/schema.svg)

{% include [realized-waf-concept](../../_includes/smartwebsecurity/realized-waf-concept.md) %}

{% include [realized-arl-concept](../../_includes/smartwebsecurity/realized-arl-concept.md) %}

## Мониторинг и аудит {#monitoring-audit}

[Метрики](../operations/monitoring.md) {{ sws-name }} передаются в [{{ metrics-name }}](../../monium/metrics/overview.md) в [проект каталога](*monium-folder-project) с балансировщиком или прокси-сервером. Просматривать их можно в разделе **{{ ui-key.yacloud.common.monitoring }}** сервиса {{ sws-name }}.

Логи профилей безопасности и прокси-серверов передаются в [{{ monium-logs-name }}](../../monium/logs/quickstart-resources.md) в [проект каталога](*monium-folder-project) с соответствующим ресурсом. [Просматривать логи](../operations/configure-logging.md#view-logs) можно в интерфейсах {{ sws-name }} и {{ monium-name }}.

Аудитные логи {{ sws-name }} передаются в сервис [{{ at-full-name }}](../../audit-trails/index.yaml).

{% include [user-data-to-ml](../../_includes/smartwebsecurity/user-data-to-ml.md)%}

## Рекомендации по настройке {{ alb-name }} {#alb-settings-recommendation}

{% include [alb-settings-recommendation](../../_includes/smartwebsecurity/alb-settings-recommendation.md) %}


#### Полезные ссылки {#see-also}

* [Удобно или безопасно? Как мы перестали выбирать в защите от роботов](https://yandex.cloud/ru/blog/sws-cockie-challenge-js-challenge)
* [Под капотом одного ползунка: как устроена защита от ботов в Яндексе](https://yandex.cloud/ru/blog/sws-bot-score)
* [Yandex Security: запускаем направление для защиты любой инфраструктуры](https://yandex.cloud/ru/blog/yandex-security-scale-2026)
* [Защита от DDoS на уровнях L3, L4 и L7: гайд с практическими советами](https://yandex.cloud/ru/blog/l3-l4-l7-ddos-protection)
* [Защита облаков в России: основные тенденции и тренды киберугроз в 2025 году](https://yandex.cloud/ru/blog/posts/2025/04/cloud-protection)
* [Как настроить защиту веб‑приложения в облаке с помощью {{ sws-full-name }}](https://yandex.cloud/ru/blog/smart-web-security-how-to)
* [Yandex SWS и CDN: защита и ускорение сайтов для компаний любого масштаба](https://yandex.cloud/ru/blog/sws-cdn-cloudflare-alternative)
* [Что такое SOC: центр мониторинга кибербезопасности](https://yandex.cloud/ru/blog/soc-security-operations-center)
* [Как защитить сайт от накрутки посещаемости и заблокировать ботов](https://yandex.cloud/ru/blog/how-to-stop-bots)


[*monium-folder-project]: {% include notitle [folder-project](../../_popups/monium/folder-project.md) %}
