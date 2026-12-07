[Документация Yandex Cloud](../../index.md) > [Yandex Cloud Router](../index.md) > [Пошаговые инструкции](index.md) > Создать BMS Peering

# Создать BMS Peering для виртуального маршрутизатора

{% note warning %}

Чтобы запросить доступ к данной функции, обратитесь в [техническую поддержку](https://center.yandex.cloud/support).

{% endnote %}

{% note info %}

Для выполнения операции необходима роль [cloud-router.editor](../security/index.md#cloudrouter-editor).

{% endnote %}

Описание **BMS Peering** приведено в [сценарии использования](../scenarios/peering-bms-onprem-default.md#descr).

{% list tabs group=instructions %}

- CLI {#cli}

  Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../cli/quickstart.md#install).

  По умолчанию используется каталог, указанный при [создании](../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
  
  Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

  1. Посмотрите описание команды CLI для создания [виртуального маршрутизатора](../concepts/routing-instance.md):

      ```bash
      yc cloudrouter v2 routing-instance create --help
      ```

  1. Создайте виртуальный маршрутизатор в заданном каталоге:

      ```bash
      yc cloudrouter v2 routing-instance create --name ri1 \
        --description "Routing instance 1" \
        --folder-id b1gqf**********jiz2w \
        --async
      ```

      Дождитесь завершения выполнения операции.

  1. Посмотрите описание команды CLI для добавления пирингов в [виртуальный маршрутизатор](../concepts/routing-instance.md):

      ```bash
      yc cloudrouter v2 peering create --help
      ```

  1. Добавьте пиринг типа `cic-private-connection` в виртуальный маршрутизатор (RI):

     ```bash
     yc cloudrouter v2 peering create \
       --routing-instance-id c3l87**********1dpin \
       --peer-type cic-private-connection \
       --peer-id cf3r5********ke20fo0 \
       --async
     ```

     Где:

      * `--routing-instance-id` — идентификатор виртуального маршрутизатора (RI), в котором создается пиринг.
      * `--peer-type` — тип создаваемого пиринга. В данном случае — `cic-private-connection`.
      * `--peer-id` — идентификатор объекта для указанного типа пиринга. В данном случае — идентификатор приватного соединения Cloud Interconnect.

  1. Добавьте пиринг типа `bms-vrf` в виртуальный маршрутизатор (RI):

     ```bash
     yc cloudrouter v2 peering create \
       --routing-instance-id c3l87**********1dpin \
       --peer-type bms-vrf \
       --peer-id ly5zh**********7q37f \
       --async
     ```

     Где:

      * `--routing-instance-id` — идентификатор виртуального маршрутизатора (RI), в котором создается пиринг.
      * `--peer-type` — тип создаваемого пиринга. В данном случае — `bms-vrf`.
      * `--peer-id` — идентификатор объекта для указанного типа пиринга. В данном случае — идентификатор VRF в Yandex BareMetal.

  1. Убедитесь, что все пиринги созданы успешно:

     ```bash
     yc cloudrouter v2 peering list --folder-id b1gqf**********jiz2w
     ```

     Ожидаемый результат:

     ```
     +----------------------+---------------------+----------------------+------------------------+----------------------+--------+
     |          ID          |        NAME         | ROUTING INSTANCE ID  |       PEER TYPE        |       PEER ID        | STATUS |
     +----------------------+---------------------+----------------------+------------------------+----------------------+--------+
     | cfjj9**********4pqbh | cic-prc-peering     | c3l87**********1dpin | CIC_PRIVATE_CONNECTION | cf3r5********ke20fo0 | ACTIVE |
     | cfjv7**********3fqga | vrf-bms-peering     | c3l87**********1dpin | BMS_VRF                | ly5zh**********7q37f | ACTIVE |
     +----------------------+---------------------+----------------------+------------------------+----------------------+--------+
     ```

  1. Проверьте сетевую связность между соответствующими ресурсами в on-premises и Yandex BareMetal.

{% endlist %}