[Документация Yandex Cloud](../../../index.md) > [Yandex Serverless Containers](../../index.md) > [Концепции](../index.md) > [Триггер](index.md) > Триггер для мессенджера MAX

# Триггер для мессенджера MAX, который вызывает контейнер Serverless Containers

[Триггер](index.md) для мессенджера MAX вызывает [контейнер](../container.md) Serverless Containers, когда бот получает событие выбранного типа, например новое сообщение.

Для создания триггера необходим токен бота MAX. Триггеру для мессенджера MAX необходим [сервисный аккаунт](../../../iam/concepts/users/service-accounts.md) для вызова контейнера.

О том, как создать триггер для мессенджера MAX, читайте в инструкции [Создать триггер для мессенджера MAX, который вызывает контейнер Serverless Containers](../../operations/max-trigger-create.md).

## Роли, необходимые для корректной работы триггера для MAX {#roles}

* Для создания триггера вам необходимо разрешение на сервисный аккаунт, от имени которого триггер выполняет операцию. Это разрешение входит в роли [iam.serviceAccounts.user](../../../iam/concepts/access-control/roles.md#sa-user), [editor](../../../iam/concepts/access-control/roles.md#editor) и выше.
* Для работы триггера сервисному аккаунту необходима [роль](../../security/index.md#serverless-containers-containerinvoker) `serverless-containers.containerInvoker` на контейнер, который вызывает триггер.

## Формат сообщения от триггера для MAX {#format}

Если шаблон преобразования не задан, триггер отправляет в контейнер объект [Update](https://dev.max.ru/docs-api/objects/Update) из API MAX.


#### Полезные ссылки {#see-also}

* [Триггер для мессенджера MAX, который вызывает функцию Cloud Functions](../../../functions/concepts/trigger/max-trigger.md)
* [Триггер для мессенджера MAX, который отправляет сообщения в WebSocket-соединения](../../../api-gateway/concepts/trigger/max-trigger.md)