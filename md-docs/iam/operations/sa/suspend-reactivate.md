[Документация Yandex Cloud](../../../index.md) > [Yandex Identity and Access Management](../../index.md) > [Пошаговые инструкции](../index.md) > [Сервисные аккаунты](index.md) > Блокировка и разблокировка сервисного аккаунта

# Блокировка и разблокировка сервисного аккаунта

Чтобы [заблокировать](#suspend) или [разблокировать](#reactivate) сервисный аккаунт, достаточно [роли](../../security/index.md#iam-serviceAccounts-operator) `iam.serviceAccounts.operator` на этот аккаунт. Также подойдет роль `editor` на сервисный аккаунт или [роль](../../security/index.md#iam-serviceAccounts-admin) `iam.serviceAccounts.admin` на [каталог](../../../resource-manager/concepts/resources-hierarchy.md#folder), которому принадлежит аккаунт.

## Заблокировать сервисный аккаунт {#suspend}

Чтобы приостановить работу [сервисного аккаунта](../../concepts/users/service-accounts.md) в Yandex Cloud, заблокируйте его. Все роли аккаунта сохраняются, но перестают действовать до разблокировки.

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления](https://console.yandex.cloud) на панели сверху нажмите ![image](../../../_assets/console-icons/layout-side-content-left.svg) или ![image](../../../_assets/console-icons/chevron-down.svg) и выберите каталог, которому принадлежит сервисный аккаунт.
  1. [Перейдите](https://console.yandex.cloud/link/iam) в сервис **Identity and Access Management**.
  1. На панели слева выберите ![FaceRobot](../../../_assets/console-icons/face-robot.svg) **Сервисные аккаунты**.
  1. Выберите нужный сервисный аккаунт.
  1. В правом верхнем углу страницы нажмите **Ещё** и выберите **Деактивировать**.
  1. В открывшемся окне подтвердите деактивацию.

- CLI {#cli}

  Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../../cli/quickstart.md#install).

  По умолчанию используется каталог, указанный при [создании](../../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
  
  Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

  1. Посмотрите описание команды блокировки сервисного аккаунта:

      ```bash
      yc iam service-account suspend --help
      ```

  1. Получите список сервисных аккаунтов в каталоге по умолчанию:

      ```bash
      yc iam service-account list
      ```

      Результат:

      ```text
      +----------------------+------------------+-------------------------------+
      |          ID          |       NAME       |          DESCRIPTION          |
      +----------------------+------------------+-------------------------------+
      | aje6o61dvog2******** | my-robot         |                               |
      | aje9sda1ufvq******** | account_name     | account_description           |
      +----------------------+------------------+-------------------------------+
      ```

  1. Заблокируйте сервисный аккаунт, указав его имя или идентификатор:

      ```bash
      yc iam service-account suspend <имя_или_идентификатор_аккаунта>
      ```

      Например:

      ```bash
      yc iam service-account suspend my-robot
      ```

  1. Проверьте статус аккаунта:

      ```bash
      yc iam service-account get <имя_или_идентификатор_аккаунта>
      ```

      У заблокированного аккаунта в поле `status` будет `SUSPENDED`.

- API {#api}

  Чтобы заблокировать сервисный аккаунт, воспользуйтесь методом REST API [suspend](../../api-ref/ServiceAccount/suspend.md) для ресурса [ServiceAccount](../../api-ref/ServiceAccount/index.md) или вызовом gRPC API [ServiceAccountService/Suspend](../../api-ref/grpc/ServiceAccount/suspend.md).

{% endlist %}

## Разблокировать сервисный аккаунт {#reactivate}

Чтобы возобновить работу [сервисного аккаунта](../../concepts/users/service-accounts.md) в Yandex Cloud, разблокируйте его.

Если система автоматически заблокировала [сервисный аккаунт](../../concepts/users/service-accounts.md#sa-suspend) по истечении срока жизни, разблокируйте его одним из способов:

* Задайте новый срок жизни по [инструкции](update.md#update-expires-at). Система снимет блокировку автоматически.
* Разблокируйте аккаунт по инструкции ниже. При этом срок жизни сервисного аккаунта удалится.

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления](https://console.yandex.cloud) на панели сверху нажмите ![image](../../../_assets/console-icons/layout-side-content-left.svg) или ![image](../../../_assets/console-icons/chevron-down.svg) и выберите каталог, которому принадлежит сервисный аккаунт.
  1. [Перейдите](https://console.yandex.cloud/link/iam) в сервис **Identity and Access Management**.
  1. На панели слева выберите ![FaceRobot](../../../_assets/console-icons/face-robot.svg) **Сервисные аккаунты**.
  1. Выберите нужный сервисный аккаунт.
  1. В правом верхнем углу страницы нажмите кнопку **Активировать**.

- CLI {#cli}

  Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../../cli/quickstart.md#install).

  По умолчанию используется каталог, указанный при [создании](../../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
  
  Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

  1. Посмотрите описание команды разблокировки сервисного аккаунта:

      ```bash
      yc iam service-account reactivate --help
      ```

  1. Получите список сервисных аккаунтов в каталоге по умолчанию:

      ```bash
      yc iam service-account list
      ```

      Результат:

      ```text
      +----------------------+------------------+-------------------------------+
      |          ID          |       NAME       |          DESCRIPTION          |
      +----------------------+------------------+-------------------------------+
      | aje6o61dvog2******** | my-robot         |                               |
      | aje9sda1ufvq******** | account_name     | account_description           |
      +----------------------+------------------+-------------------------------+
      ```

  1. Разблокируйте сервисный аккаунт, указав его имя или идентификатор:

      ```bash
      yc iam service-account reactivate <имя_или_идентификатор_аккаунта>
      ```

      Например:

      ```bash
      yc iam service-account reactivate my-robot
      ```

      Чтобы разблокировать несколько аккаунтов, перечислите их через пробел.

  1. Проверьте статус аккаунта:

      ```bash
      yc iam service-account get my-robot
      ```

      У разблокированного аккаунта в поле `status` будет значение `ACTIVE`, а поле `expires_at` будет пустым.

  1. (Опционально) Чтобы снова ограничить срок жизни аккаунта, выполните команду:

      ```bash
      yc iam service-account update my-robot --expires-at 2027-01-01T00:00:00Z
      ```
      
- API {#api}

  Чтобы разблокировать сервисный аккаунт, воспользуйтесь методом REST API [reactivate](../../api-ref/ServiceAccount/reactivate.md) для ресурса [ServiceAccount](../../api-ref/ServiceAccount/index.md) или вызовом gRPC API [ServiceAccountService/Reactivate](../../api-ref/grpc/ServiceAccount/reactivate.md).

  Чтобы после разблокировки снова ограничить срок жизни сервисного аккаунта, воспользуйтесь методом REST API [update](../../api-ref/ServiceAccount/update.md) или вызовом gRPC API [ServiceAccountService.Update](../../api-ref/grpc/ServiceAccount/update.md). В теле запроса укажите новое значение `expiresAt`.

{% endlist %}

#### Полезные ссылки {#see-also}

* [Сервисные аккаунты](../../concepts/users/service-accounts.md)
* [Создание сервисного аккаунта](create.md)
* [Изменение сервисного аккаунта](update.md)
* [Удаление сервисного аккаунта](delete.md)