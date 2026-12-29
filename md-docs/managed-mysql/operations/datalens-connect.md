[Документация Yandex Cloud](../../index.md) > [Yandex Managed Service for MySQL®](../index.md) > [Пошаговые инструкции](index.md) > Логи и мониторинг > Подключение из DataLens

# Подключение к кластеру MySQL® из DataLens


[Yandex DataLens](../../datalens/concepts/index.md) — это сервис для [бизнес-аналитики](../../glossary/business-analytics.md). Сервис позволяет загружать и обрабатывать данные, визуализировать их для анализа и проверки гипотез. Он может помочь вам при принятии маркетинговых решений для вашего продукта.

Чтобы использовать существующий кластер в качестве источника данных для Yandex DataLens:
1. [Активируйте DataLens](#activate-datalens).
1. [Разрешите доступ из DataLens к кластеру](#allow-access).
1. [Создайте подключение к кластеру в DataLens](#create-connector).

## Активировать DataLens {#activate-datalens}

{% note alert "Ограничение" %}

В облаке можно создать только один экземпляр DataLens.

{% endnote %}

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления](https://console.yandex.cloud) перейдите на страницу каталога.
    1. Перейдите в сервис **DataLens**.
    1. Нажмите кнопку **Активировать DataLens**.

{% endlist %}

Экземпляр DataLens будет активирован в выбранном каталоге.

## Разрешить доступ из DataLens к кластеру {#allow-access}

Чтобы DataLens мог подключаться к кластеру и работать с данными в нем, включите опцию **Доступ из DataLens** при [создании кластера](cluster-create.md) или [изменении его настроек](update.md#change-additional-settings).

## Создать подключение к кластеру {#create-connector}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. Убедитесь, что сервис DataLens [активирован](#activate-datalens) в нужном каталоге и доступ к кластеру из него [разрешен](#allow-access).
  1. [Перейдите](https://console.yandex.cloud/link/managed-mysql) в сервис **Managed Service for&nbsp;MySQL**.
  1. Нажмите на имя нужного кластера и выберите вкладку **DataLens**.
  1. Нажмите кнопку **Создать подключение**.

     {% cut "У меня нет кнопки «Создать подключение»" %}

     Если вместо кнопки **Создать подключение** вы видите сообщение «DataLens ещё не активирован», значит вы либо ещё не активировали DataLens, либо подключили его в другом каталоге. Чтобы подключить кластер к экземпляру DataLens из другого каталога, воспользуйтесь [инструкцией](../../datalens/operations/connection/create-mysql.md) в документации DataLens.

     {% endcut %}

  1. Задайте [настройки подключения](#connector-settings).
  1. В правом верхнем углу выберите область видимости подключения из выпадающего списка:
     * Доступно только мне.
     * Доступно для компании.
  1. Проверьте, что настройки заданы корректно, нажав кнопку **Проверить подключение**.
  1. После успешной проверки нажмите кнопку **Создать подключение**.
  1. Задайте имя подключения.
  1. Нажмите кнопку **Создать**.

{% endlist %}

После создания подключения вы сможете:
* [Изменить](#update-connector) или [удалить](#delete-connector) это подключение.
* [Создавать датасеты](../../datalens/dataset/index.md) с данными кластера, используя это подключение.
* Визуализировать датасеты с помощью [чартов](../../datalens/concepts/chart/index.md) и [дашбордов](../../datalens/concepts/dashboard.md).

## Просмотреть список подключений кластера {#connectors-list}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. [Перейдите](https://console.yandex.cloud/link/managed-mysql) в сервис **Managed Service for&nbsp;MySQL**.
  1. Нажмите на имя нужного кластера и выберите вкладку **DataLens**.

{% endlist %}

## Изменить подключение к кластеру {#update-connector}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. [Перейдите](https://console.yandex.cloud/link/managed-mysql) в сервис **Managed Service for&nbsp;MySQL**.
  1. Нажмите на имя нужного кластера и перейдите на вкладку **DataLens**.
  1. Выберите подключение из списка.
  1. Измените [настройки](#connector-settings) и область видимости подключения.
  1. Проверьте, что настройки заданы корректно, нажав кнопку **Проверить подключение**.
  1. После успешной проверки подключения нажмите кнопку **Сохранить**.

{% endlist %}

## Удалить подключение к кластеру {#delete-connector}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. [Перейдите](https://console.yandex.cloud/link/managed-mysql) в сервис **Managed Service for&nbsp;MySQL**.
  1. Нажмите на имя нужного кластера и перейдите на вкладку **DataLens**.
  1. Выберите подключение из списка.
  1. Нажмите на значок ![image](../../_assets/console-icons/ellipsis.svg) вверху страницы и выберите **Удалить**.
  1. В открывшемся окне нажмите кнопку **Удалить**.

{% endlist %}

## Настройки подключения {#connector-settings}

{% list tabs group=instructions %}

- Консоль управления {#console}

  Если кластер и DataLens находятся в одном каталоге:
  1. Откройте вкладку **Выбрать в каталоге**.
  1. Выберите кластер и его хост из выпадающих списков, либо [создайте новый кластер](cluster-create.md) в каталоге с DataLens, нажав на кнопку **Создать новый**.
  1. Выберите базу данных и пользователя из выпадающих списков.
  1. Введите пароль пользователя. Смотрите также [Создание подключения к MySQL® в Yandex DataLens](../../datalens/operations/connection/create-mysql.md) и [Настроить доступ](../../datalens/dataset/create-dataset.md#access) в документации DataLens.

  Если кластер и DataLens находятся в разных каталогах:
  1. Перейдите на вкладку **Указать вручную**.
  1. Используйте настройки из [инструкции](../../datalens/operations/connection/create-mysql.md) в документации DataLens.

{% endlist %}