[Документация Yandex Cloud](../../index.md) > [Yandex Cloud Stackland](../index.md) > [Установка Stackland в существующий Kubernetes](index.md) > Назначить права доступа

# Назначить права доступа

Вы можете назначить роли пользователям, группам и сервисным аккаунтам. Права доступа назначаются на двух уровнях:

* На уровне кластера — с помощью ресурса `ClusterAccessBinding`. Роль действует на всю организацию.
* На уровне проекта — с помощью ресурса `AccessBinding`. Роль действует в рамках конкретного пространства имен.

Эти назначения задают права IAM. Для доступа к Kubernetes API используются отдельные ресурсы `RoleBinding` и `ClusterRoleBinding`; назначение роли IAM не создает их автоматически.

{% note info %}

Для назначения прав доступа на уровне кластера необходимы права администратора организации.

{% endnote %}

{% note warning %}

Для пользователя один ресурс `*AccessBinding` закрепляется за первым успешно
разрешённым IAM-пользователем. После появления `status.boundSubjectID` изменение
`spec.subject` не переносит роль другому пользователю. Чтобы сменить получателя,
удалите ресурс привязки и создайте новый. Неоднозначное имя можно исправить через
`subject.id` или `federationId` только до первого успешного назначения.

{% endnote %}


## Назначить роль на уровне кластера {#cluster-level}

Используйте ресурс `ClusterAccessBinding` для назначения ролей на уровне организации.

### Назначить роль пользователю {#assign-to-user}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В консоли управления перейдите в раздел **Пользователи и группы**.
  1. На вкладке **ClusterAccessBindings** нажмите **Создать привязку**.
  1. В поле **Субъект** выберите пользователя из списка.
  1. В поле **Роль** выберите нужную роль.
  1. Проверьте **Имя привязки**: оно должно быть уникальным и не начинаться со `stackland`.
  1. Нажмите **Сохранить**.

- CLI {#cli}

  1. Создайте файл `user-role-binding.yaml`:

      ```yaml
      apiVersion: iam.stackland.yandex.cloud/v1alpha1
      kind: ClusterAccessBinding
      metadata:
        name: user-admin-role
      spec:
        roleID: admin
        subject:
          kind: User
          name: alice@stackland
      ```

      Где:

      * `metadata.name` — уникальное имя привязки роли.
      * `roleID` — идентификатор роли (например, `admin`, `editor`, `viewer`).
      * `kind` — тип субъекта. Для пользователя укажите `User`.
      * `name` — полное имя локального пользователя с доменом пула, например `alice@stackland`; для федеративного пользователя — полное значение `preferred_username` либо адрес из `email` в профиле IAM. Если имя встречается в нескольких федерациях, добавьте `subject.federationId` с ID нужной федерации из ее статуса.

  1. Примените конфигурацию:

      ```bash
      kubectl apply -f user-role-binding.yaml
      ```

  1. Проверьте созданную привязку:

      ```bash
      kubectl get clusteraccessbinding user-admin-role
      ```

{% endlist %}

### Назначить роль группе {#assign-to-group}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В консоли управления перейдите в раздел **Пользователи и группы**.
  1. На вкладке **ClusterAccessBindings** нажмите **Создать привязку**.
  1. В поле **Субъект** выберите группу из списка.
  1. В поле **Роль** выберите нужную роль.
  1. Проверьте **Имя привязки**: оно должно быть уникальным и не начинаться со `stackland`.
  1. Нажмите **Сохранить**.

- CLI {#cli}

  1. Создайте файл `group-role-binding.yaml`:

      ```yaml
      apiVersion: iam.stackland.yandex.cloud/v1alpha1
      kind: ClusterAccessBinding
      metadata:
        name: developers-editor-role
      spec:
        roleID: editor
        subject:
          kind: Group
          name: developers
      ```

      Где:

      * `metadata.name` — уникальное имя привязки роли.
      * `roleID` — идентификатор роли.
      * `kind` — тип субъекта. Для группы укажите `Group`.
      * `name` — имя группы.

  1. Примените конфигурацию:

      ```bash
      kubectl apply -f group-role-binding.yaml
      ```

  1. Проверьте созданную привязку:

      ```bash
      kubectl get clusteraccessbinding developers-editor-role
      ```

{% endlist %}

## Назначить роль на уровне проекта {#project-level}

Используйте ресурс `AccessBinding` для назначения ролей в рамках конкретного пространства имен.

### Назначить роль пользователю в проекте {#assign-to-user-project}

{% list tabs group=instructions %}

- CLI {#cli}

  1. Создайте файл `user-project-role-binding.yaml`:

      ```yaml
      apiVersion: iam.stackland.yandex.cloud/v1alpha1
      kind: AccessBinding
      metadata:
        name: bob-is-storage-admin
        namespace: warehouse
      spec:
        roleID: storage.admin
        subject:
          kind: User
          name: bob@stackland
      ```

      Где:

      * `metadata.name` — уникальное имя привязки роли.
      * `metadata.namespace` — пространство имен, в котором назначается роль.
      * `roleID` — идентификатор роли.
      * `kind` — тип субъекта. Для пользователя укажите `User`.
      * `name` — имя пользователя.

  1. Примените конфигурацию:

      ```bash
      kubectl apply -f user-project-role-binding.yaml
      ```

  1. Проверьте созданную привязку:

      ```bash
      kubectl get accessbinding bob-is-storage-admin -n warehouse
      ```

{% endlist %}

### Назначить роль сервисному аккаунту в проекте {#assign-to-sa}

{% list tabs group=instructions %}

- CLI {#cli}

  1. Создайте файл `sa-role-binding.yaml`:

      ```yaml
      apiVersion: iam.stackland.yandex.cloud/v1alpha1
      kind: AccessBinding
      metadata:
        namespace: warehouse
        name: app-sa-is-storage-viewer
      spec:
        roleID: storage.viewer
        subject:
          kind: ServiceAccount
          name: app-sa
          namespace: warehouse
      ```

      Где:

      * `metadata.name` — уникальное имя привязки роли.
      * `metadata.namespace` — пространство имен, в котором назначается роль.
      * `roleID` — идентификатор роли.
      * `kind` — тип субъекта. Для сервисного аккаунта укажите `ServiceAccount`.
      * `name` — имя сервисного аккаунта.
      * `namespace` — пространство имен, в котором создан сервисный аккаунт.

  1. Примените конфигурацию:

      ```bash
      kubectl apply -f sa-role-binding.yaml
      ```

  1. Проверьте созданную привязку:

      ```bash
      kubectl get accessbinding app-sa-is-storage-viewer -n warehouse
      ```

{% endlist %}

## Доступные роли {#available-roles}

Основные роли в системе:

* `admin` — полный доступ ко всем ресурсам организации.
* `editor` — права на создание и изменение ресурсов.
* `viewer` — права только на просмотр ресурсов.

Для получения полного списка доступных ролей обратитесь к разделу [Управление доступом](../access-management.md).

## Отозвать роль {#revoke-role}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В консоли управления перейдите в раздел **Пользователи и группы**.
  1. На вкладке **ClusterAccessBindings** найдите нужную привязку роли.
  1. Нажмите значок ![image](../_assets/console-icons/ellipsis.svg) и выберите **Удалить привязку**.
  1. Подтвердите удаление.

- CLI {#cli}

  Для отзыва роли на уровне кластера удалите ресурс `ClusterAccessBinding`:

  ```bash
  kubectl delete clusteraccessbinding <имя_привязки>
  ```

  Для отзыва роли на уровне проекта удалите ресурс `AccessBinding`:

  ```bash
  kubectl delete accessbinding <имя_привязки> -n <namespace>
  ```

{% endlist %}

## Что дальше {#what-is-next}

* [Создайте пользователя](../operations/iam/create-user.md)
* [Создайте группу пользователей](../operations/iam/create-group.md)
* [Подключите SAML-федерацию](../operations/iam/connect-saml-federation.md)