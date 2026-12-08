[Документация Yandex Cloud](../../index.md) > [Yandex Cloud Console](../index.md) > Концепции > Карта инфраструктуры

# Карта инфраструктуры

Карта инфраструктуры отображает ресурсы выбранного [каталога](*folder), а также связанные с ними [сети](*network) и [подсети](*subnet) этого облака. Сети и подсети могут находиться в любом каталоге облака.

Пример карты инфраструктуры:

![image](../../_assets/vpc/network-map.png)

Карту инфраструктуры можно использовать, чтобы получить визуальное представление о сетях. Например, с помощью карты можно узнать, какие подсети наиболее нагружены или для каких подсетей настроены [таблицы маршрутизации](*route-table).

## Ресурсы, отображаемые на карте инфраструктуры {#resources}

* [группы виртуальных машин](../../compute/concepts/instance-groups/index.md);
* [виртуальные машины](../../compute/concepts/vm.md);
* [кластеры Yandex Managed Service for Kubernetes](../../managed-kubernetes/concepts/index.md#kubernetes-cluster);
* [узлы и группы узлов Managed Service for Kubernetes](../../managed-kubernetes/concepts/index.md#node-group);
* [кластеры Yandex Managed Service for PostgreSQL](../../managed-postgresql/concepts/index.md);
* [кластеры Yandex Managed Service for ClickHouse®](../../managed-clickhouse/concepts/index.md);
* [кластеры Yandex Managed Service for MySQL®](../../managed-mysql/concepts/index.md);
* [кластеры Yandex Managed Service for Apache Kafka®](../../managed-kafka/concepts/index.md);
* [кластеры Yandex Managed Service for OpenSearch](../../managed-opensearch/concepts/index.md);
* [кластеры Yandex Managed Service for Valkey™](../../managed-valkey/concepts/index.md);
* [кластеры Yandex MPP Analytics for PostgreSQL](../../managed-greenplum/concepts/index.md);
* [кластеры Yandex StoreDoc](../../storedoc/concepts/index.md);
* [облачные сети](../../vpc/concepts/network.md#network);
* [подсети](../../vpc/concepts/network.md#subnet);
* [таблицы маршрутизации](../../vpc/concepts/routing.md#rt-vpc).

На карте можно отобразить взаимосвязи с сетями только нужных ресурсов. Это удобно, если настроена обширная сеть с множеством ресурсов. Также из карты в один клик можно перейти на страницу ресурса. Подробнее о работе с картой в [инструкции](../operations/view-infrastructure-map.md).

#### Полезные ссылки {#see-also}

* [Анализ карты инфраструктуры](../operations/view-infrastructure-map.md)

[*network]: Облачная сеть — это аналог традиционной локальной сети в дата-центре. Облачные сети создаются в каталогах и используются для передачи информации между облачными ресурсами и связи ресурсов с интернетом. Подробнее читайте в разделе [Облачные сети](../../vpc/concepts/network.md#network).

[*subnet]: Подсеть — это диапазон IP-адресов в облачной сети. Адреса из этого диапазона могут назначаться облачным ресурсам, например виртуальным машинам и кластерам баз данных. Подробнее читайте в разделе [Подсети](../../vpc/concepts/network.md#subnet).

[*folder]: Каталог — это логическое пространство, в котором создаются и группируются ресурсы Yandex Cloud. Как и каталоги в файловой системе, каталоги в Yandex Cloud упрощают управление ресурсами. Подробнее читайте в разделе [Каталог](../../resource-manager/concepts/resources-hierarchy.md#folder).

[*route-table]: #### Таблица маршрутизации {#route-table}
                
                Таблица маршрутизации VPC создается внутри облачной сети и может быть применена в любой ее подсети. Подробнее в статье [Маршрутизация](../../vpc/concepts/routing.md).