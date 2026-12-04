[Обратитесь]({{ link-console-support }}/tickets/create) в службу технической поддержки для создания `Routing Instance` в вашем каталоге.

Оформите ваше обращение следующим образом:

```text
Тема: [CIC для BareMetal] Создать Routing Instance.

Текст обращения:
Прошу Создать Routing Instance в указанном облачном каталоге со следующими параметрами:

folder_id: <идентификатор_каталога>

vpc:
  vpc_net_id: <идентификатор_сети>
    vpc_subnets:
      <зона_доступности_1>: [CIDR_1_1, CIDR_1_2, ..., CIDR_1_n]
      <зона_доступности_2>: [CIDR_2_1, CIDR_2_2, ..., CIDR_2_n]
      <зона_доступности_3>: [CIDR_3_1, CIDR_3_2, ..., CIDR_3_n]
```

Где:
* `folder_id` — [идентификатор](../../resource-manager/operations/folder/get-id.md) каталога.
* `vpc_net_id` — [идентификатор](../../vpc/operations/network-get-info.md) облачной сети.
* `vpc_subnets` — список [анонсируемых](../../cloud-router/concepts/announces.md#prc-announce) адресных префиксов для каждой из [зон доступности](../../overview/concepts/geo-scope.md). Например, для созданной ранее подсети {{ vpc-short-name }} вы укажете идентификатор ее зоны доступности и префикс `[192.168.11.0/24]`.

    {% note info %}

    {% include [list-zones-yc](../list-zones-yc.md) %}

    {% endnote %}

    Допускается анонсирование адресных префиксов с [агрегированием](../../cloud-router/concepts/aggregates.md#agg-subnets).

{% note info %}

Создание `Routing Instance` службой технической поддержки может занять до 24 часов. В результате вы сможете получить идентификатор созданного `Routing Instance`, выполнив команду [{{ yandex-cloud }} CLI](../../cli/index.yaml) `yc cloudrouter routing-instance list`.

{% endnote %}