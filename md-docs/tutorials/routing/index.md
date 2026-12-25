[Документация Yandex Cloud](../../index.md) > [Практические руководства](../index.md) > Архитектура, сетевое взаимодействие > Все руководства

# Руководства по работе с сетевой инфраструктурой в Yandex Cloud

## Организация VPN-подключений {#sec-vpn}

* [Создание бастионного хоста](bastion.md)
* [Создание туннеля между двумя подсетями при помощи OpenVPN Access Server](site-to-site-openvpn.md)
* [Защищенный доступ пользователей к облачным ресурсам на основе WireGuard VPN](remote-wireguard-vpn.md)
* [Настройка защищенного туннеля GRE поверх IPsec](gre-over-ipsec.md)

## Сетевая облачная инфраструктура на основе NGFW {#sec-ngfw}

* [Сегментация облачной инфраструктуры с помощью решения Check Point Next-Generation Firewall](network-segmentation-checkpoint.md)
* [Реализация защищенной высокодоступной сетевой инфраструктуры с выделением DMZ на основе Check Point NGFW](high-accessible-dmz.md)
* [Реализация защищенной высокодоступной сетевой инфраструктуры с выделением DMZ на основе UserGate NGFW](high-accessible-dmz-usergate.md)
* [Реализация защищенной высокодоступной сетевой инфраструктуры с выделением DMZ на основе Смарт-Софт NGFW](high-accessible-dmz-ting.md)
* [Реализация защищенной высокодоступной сетевой инфраструктуры с выделением DMZ на основе Ideco NGFW Novum](high-accessible-dmz-ideco.md)
* [Создание и настройка шлюза UserGate в режиме межсетевого экрана](usergate-firewall.md)

## BareMetal {#sec-baremetal}

* [Настройка VRRP для кластера серверов BareMetal с использованием Keepalived](bms-vrf-routing.md)
* [Организация сетевой связности в приватной подсети Yandex BareMetal](bms-simple-subnet.md)
* [Организация сетевой связности между подсетями Yandex BareMetal и Yandex Virtual Private Cloud с помощью Yandex Cloud Interconnect](bm-vrf-and-vpc-interconnect.md)
* [Доставка USB-устройств на сервер BareMetal или виртуальную машину Compute Cloud](usb-over-ip.md)
* [Настройка межсетевого экрана OPNsense в режиме кластера высокой доступности на серверах Yandex BareMetal](opnsense-failover-cluster.md)
* [Развертывание веб-приложения на серверах Yandex BareMetal с L7-балансировщиком и защитой Yandex Smart Web Security](webapp-on-bms-behind-sws.md)

## Cloud Interconnect {#sec-interconnect}

* [Организация сетевой связности между несколькими виртуальными сетями с помощью VPC Stitching](vpc-stitching.md)
* [Организация доступа через Cloud Interconnect к облачным сетям, размещенным за NGFW](cic-with-ngfw.md)

## Настройка сетевых ресурсов и взаимодействие между ними {#sec-network-resources}

* [Настройка сетевого взаимодействия ресурсов из разных каталогов](multi-folder-vpc.md)
* [Реализация отказоустойчивых сценариев для сетевых виртуальных машин](route-switcher.md)
* [Настройка сети для Yandex Data Processing](data-processing-nat-instance.md)
* [Переключение сетевого соединения при пересоздании кластера Yandex Data Processing](data-processing-dns-reconnect.md)

## Подключение к сервисам {#sec-services-connect}

* [Подключение к Object Storage из Virtual Private Cloud](storage-vpc-access.md)
* [Подключение к Container Registry из Virtual Private Cloud](vpc-cr-access.md)
* [Подключение к Cloud Registry из сети Virtual Private Cloud без доступа в интернет](cloud-registry-via-pe/index.md)