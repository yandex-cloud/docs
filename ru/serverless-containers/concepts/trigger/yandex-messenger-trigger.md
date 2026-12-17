---
title: Триггер для Телемоста, который вызывает контейнер {{ serverless-containers-full-name }}
description: Узнайте, как работает триггер для Телемоста, который вызывает контейнер {{ serverless-containers-name }}.
alternate:
  - href: ru/serverless-containers/concepts/trigger/yandex-messenger-trigger.md
    type: text/markdown
    title: Markdown version
---

# Триггер для Телемоста, который вызывает контейнер {{ serverless-containers-name }}

[Триггер](../trigger/) для Телемоста вызывает [контейнер](../container.md) {{ serverless-containers-name }}, когда бот мессенджера получает новое обновление: сообщение, реакцию, вход пользователя в чат и другие события.

Для создания триггера необходим OAuth-токен бота. Триггеру для Телемоста необходим [сервисный аккаунт](../../../iam/concepts/users/service-accounts.md) для вызова контейнера.

О том, как создать триггер для Телемоста, читайте в инструкции [{#T}](../../operations/yandex-messenger-trigger-create.md).

## Роли, необходимые для корректной работы триггера для Телемоста {#roles}

* Для создания триггера вам необходимо разрешение на сервисный аккаунт, от имени которого триггер выполняет операцию. Это разрешение входит в роли [iam.serviceAccounts.user](../../../iam/concepts/access-control/roles.md#sa-user), [{{ roles-editor }}](../../../iam/concepts/access-control/roles.md#editor) и выше.
* Для работы триггера сервисному аккаунту необходима роль {{ roles-serverless-containers-invoker }} на каталог, в котором находится контейнер.

## Формат сообщения от триггера для Телемоста {#format}

Если шаблон преобразования не задан, триггер отправляет в контейнер объект в [формате Телемоста](https://yandex.ru/dev/messenger/doc/ru/api-requests/update-polling#responses).


#### Полезные ссылки {#see-also}

* [{#T}](../../../functions/concepts/trigger/yandex-messenger-trigger.md)
* [{#T}](../../../api-gateway/concepts/trigger/yandex-messenger-trigger.md)
