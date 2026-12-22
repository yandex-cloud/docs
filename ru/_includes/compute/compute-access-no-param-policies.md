#### compute.denyMultipleNic {#compute-denyMultipleNic}

Политика запрещает создавать виртуальные машины {{ compute-full-name }} с несколькими [сетевыми интерфейсами](../../compute/concepts/network.md), а также добавлять дополнительные сетевые интерфейсы на существующие ВМ.

{% include [instance-groups-policy-exception](./instance-groups-policy-exception.md) %}

#### compute.denyPublicIpAssigning {#compute-denyPublicIpAssigning}

Политика запрещает создавать виртуальные машины с [публичными IP-адресами](../../vpc/concepts/address.md#public-addresses) или привязывать публичные IP-адреса к [сетевым интерфейсам](../../compute/concepts/network.md) существующих виртуальных машин {{ compute-full-name }}.

{% include [instance-groups-policy-exception](./instance-groups-policy-exception.md) %}

#### compute.denySerialPortEnabling {#compute-denySerialPortEnabling}

Политика запрещает включать доступ к [серийной консоли](../../compute/concepts/serial-console.md) виртуальных машин {{ compute-full-name }}.

{% include [instance-groups-policy-exception](./instance-groups-policy-exception.md) %}
