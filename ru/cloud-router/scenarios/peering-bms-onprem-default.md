---
title: Организация сетевой связности между ресурсами в on-premises и подсетями {{ baremetal-full-name }} для префикса 0.0.0.0/0
description: Сценарий настройки BMS Peering между ресурсами в on-premises и подсетями {{ baremetal-name }} с использованием маршрута по умолчанию 0.0.0.0/0.
noIndex: true
alternate:
  - href: ru/cloud-router/scenarios/peering-bms-onprem-default.md
    type: text/markdown
    title: Markdown version
---

# Организация сетевой связности между ресурсами в on-premises и подсетями {{ baremetal-full-name }} для префикса 0.0.0.0/0


{% include [cic-cr-access](../../_includes/interconnect/cic-cr-access.md) %}


{% include [bms-peering-descr](../../_includes/cloud-router/bms-peering-descr.md) %}

![peering-bms-onprem-default](../../_assets/cloud-router/peering-bms-onprem-default.svg)

{% include [bms-peering-description](../../_includes/cloud-router/bms-peering-example-descr.md) %}

* Распространение маршрутной информации об IP-префиксах по протоколу BGP через приватные соединения {{ interconnect-name }} будет следующим:
  * из on-premises — распространяется только **маршрут по умолчанию 0.0.0.0/0**, покрывающий все подсети в on-premises;
  * в on-premises — 172.28.2.0/24 и 172.28.4.0/24.

[Пошаговая инструкция по настройке BMS Peering](../operations/peering-bms-onprem-create.md)

