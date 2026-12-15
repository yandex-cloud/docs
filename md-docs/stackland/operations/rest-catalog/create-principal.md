[Документация Yandex Cloud](../../../index.md) > [Yandex Cloud Stackland](../../index.md) > [Пошаговые инструкции](../index.md) > Базы данных и аналитика > Iceberg REST Catalog > Назначить права на каталог

# Назначить права на каталог

Чтобы предоставить доступ к [Iceberg REST Catalog](../../concepts/components/rest-catalog.md), назначьте роль существующему пользователю, группе или сервисному аккаунту. Отдельную учетную запись каталога создавать не требуется.

Если пользователь или группа еще не созданы, воспользуйтесь инструкцией [Создать пользователя](../iam/create-user.md) или [Создать группу](../iam/create-group.md). Сервисный аккаунт Kubernetes можно создать командой `kubectl create serviceaccount <имя_сервисного_аккаунта> -n <пространство_имен>`.

## Через CLI {#cli}

1. Создайте файл `stacklandrestcatalogaccessbinding.yaml` с конфигурацией ресурса `StacklandRestCatalogAccessBinding`. Выберите один вариант манифеста в зависимости от нужной области доступа:

    {% list tabs %}
    
    - Каталог
    
        ```yaml
        apiVersion: stacklandrestcatalog.stackland.yandex.cloud/v1alpha1
        kind: StacklandRestCatalogAccessBinding
        metadata:
          name: analytics-reader
        spec:
          catalogRef: analytics
          subject:
            kind: User
            name: analytics-user
          catalog:
            role: reader
        ```
    
    - Пространство имен
    
        ```yaml
        apiVersion: stacklandrestcatalog.stackland.yandex.cloud/v1alpha1
        kind: StacklandRestCatalogAccessBinding
        metadata:
          name: analytics-reader
        spec:
          catalogRef: analytics
          subject:
            kind: User
            name: analytics-user
          namespace:
            namespacePath: [sales, reports]
            role: reader
        ```
    
    - Таблица
    
        ```yaml
        apiVersion: stacklandrestcatalog.stackland.yandex.cloud/v1alpha1
        kind: StacklandRestCatalogAccessBinding
        metadata:
          name: analytics-reader
        spec:
          catalogRef: analytics
          subject:
            kind: User
            name: analytics-user
          table:
            namespacePath: [sales, reports]
            name: orders
            role: reader
        ```
    
    - Представление
    
        ```yaml
        apiVersion: stacklandrestcatalog.stackland.yandex.cloud/v1alpha1
        kind: StacklandRestCatalogAccessBinding
        metadata:
          name: analytics-reader
        spec:
          catalogRef: analytics
          subject:
            kind: User
            name: analytics-user
          view:
            namespacePath: [sales, reports]
            name: recent_orders
            role: reader
        ```
    
    {% endlist %}

    Во всех примерах пользователю `analytics-user` назначается роль `reader` на выбранный объект каталога `analytics`. Замените имя пользователя и данные объекта на нужные. Пространство имен Iceberg в примерах состоит из двух сегментов: `sales` и `reports`.

    Параметры:

    * `spec.catalogRef` — имя ресурса `StacklandRestCatalog` в том же пространстве имен, где создается назначение прав.
    * `spec.subject.kind` — тип получателя роли: `User`, `Group` или `ServiceAccount`.
    * `spec.subject.name` — имя пользователя, группы или сервисного аккаунта. Для `User` вместо имени можно указать идентификатор в `spec.subject.id`.
    * `spec.subject.namespace` — пространство имен сервисного аккаунта. Обязательно при `kind: ServiceAccount`.
    * `role` в блоке `spec.catalog`, `spec.namespace`, `spec.table` или `spec.view` — роль на выбранный объект: `auditor`, `viewer`, `reader`, `writer`, `editor` или `admin`.

    Для назначения роли на отдельное пространство имен Iceberg, таблицу или представление вместо `spec.catalog` задайте соответствующую [область действия](../../concepts/components/rest-catalog.md#roles). В одном ресурсе можно указать только одну область и одну роль.

1. Примените манифест:

    ```bash
    kubectl apply -f stacklandrestcatalogaccessbinding.yaml -n <пространство_имен>
    ```

1. Проверьте состояние назначения прав:

    ```bash
    kubectl get stacklandrestcatalogaccessbinding analytics-reader -n <пространство_имен>
    ```

    Дождитесь состояния `Ready` в столбце `Phase`. Если нужное пространство имен Iceberg, таблица или представление еще не созданы, назначение остается в состоянии `PendingResources`. Если не удается определить получателя роли, назначение остается в состоянии `Pending`.

Чтобы назначить еще одну роль или предоставить доступ другому получателю, создайте отдельный ресурс `StacklandRestCatalogAccessBinding`.

Если объект, на который уже назначены права, удалили и создали заново с тем же именем, [отзовите старое назначение](delete-principal.md) и создайте новое. Существующее назначение привязано к идентификатору прежнего объекта и не предоставляет права на новый.

## Через консоль управления {#console}

Через консоль управления можно назначить роль пользователю или группе. Для сервисного аккаунта используйте [CLI](#cli).

1. Откройте проект и выберите пространство имен каталога.
1. В левом меню выберите **REST Catalog** → **Каталоги**.
1. Откройте каталог и перейдите на вкладку **Доступ**.
1. Нажмите **Выдать доступ**.
1. Заполните поля:

    * **Имя** — имя назначения прав, уникальное в пространстве имен.
    * **Субъект** — пользователь или группа, которым нужно предоставить доступ.
    * **Цель** — **Каталог**, **Пространство имен**, **Таблица** или **Представление**.
    * **Пространство имен каталога** — путь к пространству имен Iceberg. Обязателен для всех целей, кроме каталога. Введите непустые сегменты через `/`, например `sales/reports`. Точки внутри сегментов не допускаются.
    * **Имя таблицы** или **Имя представления** — имя объекта для соответствующей цели.
    * **Уровень доступа** — роль `auditor`, `viewer`, `reader`, `writer`, `editor` или `admin`.

1. Нажмите **Выдать доступ**. Новое назначение появится на вкладке **Доступ**.

Одно назначение предоставляет одну роль на один объект. Для другой роли или другого объекта создайте отдельное назначение.

## Изменить назначение прав {#edit}

В существующем назначении можно изменить роль или область доступа. Чтобы выбрать другой каталог, пользователя или группу, [отзовите назначение](delete-principal.md) и создайте новое.

### Через CLI {#edit-cli}

1. Откройте ресурс для редактирования:

    ```bash
    kubectl edit stacklandrestcatalogaccessbinding <имя_назначения> -n <пространство_имен>
    ```

1. Измените роль или блок области доступа. В `spec` должен остаться ровно один блок: `catalog`, `namespace`, `table` или `view`.
1. Сохраните изменения и дождитесь состояния `Ready`.

### Через консоль управления {#edit-console}

1. На вкладке **Доступ** каталога откройте нужное назначение и нажмите **Редактировать**.
1. Измените **Цель**, путь к пространству имен Iceberg, имя объекта или **Уровень доступа**. Поля **Имя** и **Субъект** доступны только для чтения.
1. Нажмите **Сохранить** и дождитесь применения изменений.