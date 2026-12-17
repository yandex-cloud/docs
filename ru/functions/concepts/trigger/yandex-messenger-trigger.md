---
title: Триггер для Телемоста, который вызывает функцию {{ sf-full-name }}
description: Узнайте, как работает триггер для Телемоста, который вызывает функцию {{ sf-name }}.
alternate:
  - href: ru/functions/concepts/trigger/yandex-messenger-trigger.md
    type: text/markdown
    title: Markdown version
---

# Триггер для Телемоста, который вызывает функцию

[Триггер](../trigger/) для Телемоста вызывает функцию {{ sf-name }}, когда бот мессенджера получает новое обновление: сообщение, реакцию, вход пользователя в чат и другие события.

Для создания триггера необходим OAuth-токен бота Телемоста. Триггеру для Телемоста необходим [сервисный аккаунт](../../../iam/concepts/users/service-accounts.md) для вызова функции.

О том, как создать триггер для Телемоста, читайте в инструкции [{#T}](../../operations/trigger/yandex-messenger-trigger-create.md).

## Роли, необходимые для корректной работы триггера для Телемоста {#roles}

* Для создания триггера вам необходимо разрешение на сервисный аккаунт, от имени которого триггер выполняет операцию. Это разрешение входит в роли [iam.serviceAccounts.user](../../../iam/concepts/access-control/roles.md#sa-user), [{{ roles-editor }}](../../../iam/concepts/access-control/roles.md#editor) и выше.
* Для работы триггера сервисному аккаунту необходима роль `{{ roles-functions-invoker }}` на функцию, которую вызывает триггер.

## Формат сообщения от триггера для Телемоста {#format}

Если шаблон преобразования не задан, триггер отправляет в функцию объект в [формате Телемоста](https://yandex.ru/dev/messenger/doc/ru/api-requests/update-polling#responses).


#### Полезные ссылки {#see-also}

* [{#T}](../../../serverless-containers/concepts/trigger/yandex-messenger-trigger.md)
* [{#T}](../../../api-gateway/concepts/trigger/yandex-messenger-trigger.md)
