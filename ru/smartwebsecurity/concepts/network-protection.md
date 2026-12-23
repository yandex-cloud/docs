---
title: Network Protection в {{ sws-full-name }}
description: Как Network Protection защищает прокси-серверы {{ sws-name }} от DDoS-атак на уровнях L3–L4 и какие метрики доступны для контроля защиты.
alternate:
  - href: ru/smartwebsecurity/concepts/network-protection.md
    type: text/markdown
    title: Markdown version
---

# Network Protection


{% note info %}

Network Protection находится на стадии [Preview](../../overview/concepts/launch-stages.md). С 1 декабря 2026 года использование Network Protection [тарифицируется](../pricing.md#network-protection).

{% endnote %}


_Network Protection_ — компонент {{ sws-name }} для защиты от DDoS-атак на сетевом (L3) и транспортном (L4) уровнях модели [OSI](*osi). Он помогает сохранить доступность веб-приложения при атаках на канал связи и сетевые ресурсы [прокси-сервера](*proxy-server).

Защита включается автоматически при создании прокси-сервера {{ sws-name }}. Фильтрацию выполняет собственная система {{ yandex-cloud }} без участия сторонних сервисов.

Network Protection отбрасывает пакеты атак до их поступления на прокси-сервер. На прикладном уровне L7 защиту обеспечивают [Smart Protection](rules.md#smart-protection-rules), [WAF](waf.md) и [ARL](arl.md), настроенные в профиле безопасности.

## Как работает защита {#how-it-works}

Входящий трафик проходит следующие этапы проверки:

1. Трафик на публичный IP-адрес прокси-сервера поступает на узлы очистки.
1. Узел очистки принимает TCP-соединение от клиента, проверяет его и отбрасывает пакеты атак.
1. Легитимный трафик передается с узла очистки на прокси-сервер по протоколу [PROXY v2](https://www.haproxy.org/download/3.0/doc/proxy-protocol.txt). Его заголовок содержит исходный IP-адрес и порт клиента. На сервере приложения настраивать этот протокол не нужно.
1. Прокси-сервер проверяет запросы правилами профиля безопасности. Условия по IP-адресам и геолокации, а также группировка по IP-адресу в ARL используют исходный IP-адрес клиента.

## От каких атак защищает {#attacks}

* **Атаки на TCP** — TCP SYN Flood, ACK Flood, SYN/ACK Flood, RST/FIN Flood и TCP Connection Flood. Узел очистки использует [SYN cookie](*syn-cookie) и отслеживает состояние соединений, чтобы отбрасывать пакеты атак до передачи трафика на прокси-сервер.
* **Флуд по UDP** — UDP Flood, DNS Flood, NTP Flood, Portmap Flood, атаки фрагментированными UDP-пакетами и пакетами с медиаданными. Прокси-сервер принимает только TCP-соединения, поэтому весь UDP-трафик отбрасывается на узлах очистки.
* **Атаки с отражением и усилением трафика (reflection/amplification)** — через DNS, NTP, SNMP, SSDP, CLDAP, Memcached, STUN, QOTD, Echo и RIPv1. UDP-ответы сторонних серверов, используемых в атаке, отбрасываются файрволом.
* **Атаки на сетевом уровне** — ICMP Flood, Ping Flood, Smurf, Ping of Death, GRE Flood, LAND, IP Null и атаки фрагментированными IP-пакетами.

## Метрики {#metrics}

Метрики Network Protection автоматически передаются в [{{ metrics-name }}](../../monium/metrics/overview.md) в [проект каталога](*monium-folder-project) с прокси-сервером. Они показывают объем входящего, отброшенного и пропущенного трафика.

Для просмотра метрик выберите сервис `__antiddos__`.

Порядок просмотра и пример запроса приведены в [инструкции](../operations/monitoring.md#network-protection), все доступные метрики и их метки — в [справочнике](../metrics.md#network-protection-metrics).

## Ограничения {#restrictions}

* На стадии Preview отключить защиту или изменить ее настройки нельзя.
* Защищается только публичный IPv4-адрес прокси-сервера.

[*osi]: {% include notitle [osi](../../_popups/vpc/osi.md) %}

[*proxy-server]: {% include notitle [proxy-server](../../_popups/sws/proxy-server.md) %}

[*syn-cookie]: {% include notitle [syn-cookie](../../_popups/sws/syn-cookie.md) %}

[*monium-folder-project]: {% include notitle [folder-project](../../_popups/monium/folder-project.md) %}
