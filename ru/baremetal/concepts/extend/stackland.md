---
title: '{{ baremetal-extend-stackland-name }}'
description: Из статьи вы узнаете о продукте {{ baremetal-extend-stackland-name }}.
alternate:
  - href: ru/baremetal/concepts/extend/stackland.md
    type: text/markdown
    title: Markdown version
---

# {{ baremetal-extend-stackland-name }}

*{{ baremetal-extend-stackland-name }}* — продукт BareMetal Extend для автоматического развертывания [{{ stackland-full-name }}](../../../stackland/index.yaml) на выделенных физических [серверах {{ baremetal-name }}](../servers.md).

{{ stackland-full-name }} — платформа контейнеризации с интегрированными PaaS-сервисами {{ yandex-cloud }}. Она объединяет [компоненты](../../../stackland/concepts/components/overview.md) для централизованного управления микросервисными и ИИ-приложениями. Платформа основана на [{{ k8s }}](https://kubernetes.io/ru/), поэтому для управления приложениями можно использовать привычные инструменты и API {{ k8s }}.

В кластере можно запускать [контейнерные приложения](../../../glossary/containerization.md#containers-apps) и использовать [платформенные сервисы {{ yandex-cloud }}](../../../stackland/concepts/components/overview.md), в том числе базы данных, объектное хранилище, средства мониторинга, бизнес-аналитики и инструменты для ИИ-приложений.


## Состав кластера {#cluster-composition}

Кластер состоит из узлов {{ stackland-name }} и отдельного [сервера Bastion](#bastion). Для узлов можно арендовать новые серверы, использовать ранее арендованные или сочетать оба варианта. {{ baremetal-name }} подготавливает серверы и устанавливает на них платформу автоматически.


### Серверы {{ stackland-name }} {#stackland-servers}

На серверах {{ stackland-name }} размещаются компоненты платформы и пользовательские приложения. Каждый сервер выполняет одну из ролей:

* `control-plane` — управляющий узел с ключевыми компонентами платформы.
* `worker` — рабочий узел для выполнения пользовательской нагрузки.
* `combined` — узел, совмещающий управление кластером и выполнение пользовательской нагрузки.

Например, всем трем узлам небольшого кластера можно назначить роль `combined`. Если для управления кластером и работы приложений нужны отдельные серверы, используйте роли `control-plane` и `worker`. Подробнее о [сочетании ролей и требованиях к серверам](../../../stackland/quickstart.md#infrastructure) читайте в документации {{ stackland-name }}.

При создании кластера через CLI роль `control-plane` задается ключом `controlplane` в блоке `cluster.host_roles` YAML-запроса.


### Сервер Bastion {#bastion}

*Bastion* — отдельный сервер, на котором работают DNS-сервер и сервер OpenVPN. При создании кластера {{ baremetal-name }} автоматически заказывает Bastion в выбранной конфигурации. Если для узлов кластера включен [доступ к публичной сети](#public-network-access), Bastion также маршрутизирует трафик и выполняет преобразование сетевых адресов (NAT).


## Сетевая модель {#network-model}

При развертывании кластера {{ baremetal-name }} автоматически создает [приватную подсеть](../private-network.md#private-subnet) и [виртуальный сегмент сети (VRF)](../private-network.md#vrf-segment). К подсети подключаются все узлы кластера и Bastion. Прямое подключение к [публичной сети](../public-network.md) есть только у Bastion.


### Доступ к кластеру {#cluster-access}

Для доступа к кластеру извне пользователь устанавливает VPN-соединение с сервером Bastion по его публичному IP-адресу. Через это соединение доступны консоль управления {{ stackland-name }} и API {{ k8s }}. DNS-сервер на Bastion позволяет обращаться к ним по доменным именам.

После развертывания кластера {{ baremetal-name }} сохраняет конфигурацию OpenVPN и другие данные для [подключения к кластеру](../../operations/extend/stackland.md#connect) в [секрете](../../../lockbox/concepts/secret.md) {{ lockbox-name }}.


### Доступ к публичной сети {#public-network-access}

Включить доступ узлов {{ stackland-name }} к публичной сети можно только при создании кластера. По умолчанию доступ отключен. Эта настройка не влияет на возможность подключаться к кластеру через OpenVPN.

Если доступ включен, {{ baremetal-name }} настраивает в таблице маршрутизации VRF маршрут по умолчанию через приватный IP-адрес Bastion. Исходящий трафик проходит по следующему маршруту:

Узел {{ stackland-name }} → шлюз приватной подсети → Bastion с NAT → публичная сеть.

Bastion заменяет приватный IP-адрес узла своим публичным IP-адресом и пересылает пакеты в публичную сеть. При получении ответа Bastion выполняет обратное преобразование адресов и направляет пакеты узлу кластера.


## Примеры использования {#examples}

* [Создать кластер {{ baremetal-extend-stackland-name }}](../../operations/extend/stackland.md).
* [Проверить состояние кластера](../../operations/extend/stackland.md#check-status).


#### Полезные ссылки {#see-also}

* [{#T}](../extend.md)
* [Подготовка к работе с {{ stackland-name }}](../../../stackland/quickstart.md#prerequisites)
* [Установка {{ stackland-name }} на {{ baremetal-name }}](../../../stackland/tutorials/install-on-yc-bms.md)
