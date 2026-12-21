[Документация Yandex Cloud](../../index.md) > [Yandex Managed Service for Trino](../index.md) > [Пошаговые инструкции](index.md) > Правила доступа к объектам > Получение правил доступа

# Получение правил доступа в Managed Service for Trino

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления](https://console.yandex.cloud) выберите каталог.
  1. [Перейдите](https://console.yandex.cloud/link/managed-trino) в сервис **Managed Service for&nbsp;Trino**.
  1. Нажмите на имя нужного кластера и перейдите на вкладку **Обзор**.

     Правила доступа описаны в блоке **Настройки доступа**.

- CLI {#cli}

  Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../cli/quickstart.md#install).

  По умолчанию используется каталог, указанный при [создании](../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
  
  Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

  Чтобы узнать, какие правила доступа назначены для кластера Managed Service for Trino, выполните команду:

  ```bash
  yc managed-trino cluster get-access-control <имя_или_идентификатор_кластера>
  ```

  Идентификатор и имя кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

- REST API {#api}

  Чтобы узнать, какие правила доступа назначены для кластера Managed Service for Trino, [получите детальную информацию](cluster-list.md#get-cluster) об этом кластере. Правила доступа описаны в поле `trino.accessControl`.

- gRPC API {#grpc-api}

  Чтобы узнать, какие правила доступа назначены для кластера Managed Service for Trino, [получите детальную информацию](cluster-list.md#get-cluster) об этом кластере. Правила доступа описаны в поле `trino.access_control`.

{% endlist %}