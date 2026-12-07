---
title: Организация сетевой связности между ресурсами в on-premises и подсетями {{ baremetal-full-name }} для отдельных IP-префиксов
description: Сценарий настройки BMS Peering между ресурсами в on-premises и подсетями {{ baremetal-name }} с анонсированием отдельных IP-префиксов.
noIndex: true
alternate:
  - href: ru/cloud-router/scenarios/peering-bms-onprem-spec.md
    type: text/markdown
    title: Markdown version
---

# Организация сетевой связности между ресурсами в on-premises и подсетями {{ baremetal-full-name }} для отдельных IP-префиксов


{% include [cic-cr-access](../../_includes/interconnect/cic-cr-access.md) %}


{% include [bms-peering-descr](../../_includes/cloud-router/bms-peering-descr.md) %}

![peering-bms-onprem-spec](../../_assets/cloud-router/peering-bms-onprem-spec.svg)

{% include [bms-peering-example-descr](../../_includes/cloud-router/bms-peering-example-descr.md) %}

* Распространение маршрутной информации об IP-префиксах по протоколу BGP через приватные соединения {{ interconnect-name }} будет следующим:
  * из on-premises — 192.168.1.0/24 и 192.168.2.0/24;
  * в on-premises — 172.28.2.0/24 и 172.28.4.0/24.

[Пошаговая инструкция по настройке BMS Peering](../operations/peering-bms-onprem-create.md)

