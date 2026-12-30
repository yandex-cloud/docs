---
title: Как посмотреть и снять блокировку входа локального пользователя в {{ org-full-name }}
description: Следуя данной инструкции, вы сможете посмотреть и снять блокировку входа локального пользователя в {{ org-full-name }} после неудачных попыток ввода пароля.
alternate:
  - href: ru/organization/operations/user-pools/user-block.md
    type: text/markdown
    title: Markdown version
---

# Посмотреть и снять блокировку входа локального пользователя

[Парольная политика](../../concepts/password-policy.md#protection) пула пользователей может блокировать вход локального пользователя в организацию после нескольких неудачных попыток ввода пароля. Такая блокировка временная: она автоматически снимается по истечении срока, заданного в политике.

Вы можете посмотреть активную блокировку пользователя и снять ее досрочно. Снятие блокировки также сбрасывает счетчик неудачных попыток ввода пароля.


{% list tabs group=instructions %}

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды CLI для просмотра блокировки входа пользователя:

      ```bash
      yc organization-manager idp user get-block --help
      ```

  1. {% include [cli-list-userpools](../../../_includes/organization/cli-list-userpools.md) %}
  1. {% include [cli-userpool-list-users](../../../_includes/organization/cli-userpool-list-users.md) %}
  1. Посмотрите активную блокировку входа пользователя:

      ```bash
      yc organization-manager idp user get-block <идентификатор_пользователя>
      ```

      Где `<идентификатор_пользователя>` — идентификатор пользователя, блокировку которого нужно проверить.

  1. Чтобы снять блокировку досрочно, выполните команду:

      ```bash
      yc organization-manager idp user remove-block <идентификатор_пользователя>
      ```

      Команда снимает активную блокировку и сбрасывает счетчик неудачных попыток ввода пароля.

- API {#api}

    Чтобы посмотреть активную блокировку входа пользователя, воспользуйтесь методом REST API [getUserBlock](../../idp/api-ref/User/getUserBlock.md) для ресурса [User](../../idp/api-ref/User/index.md) или вызовом gRPC API [UserService/GetUserBlock](../../idp/api-ref/grpc/User/getUserBlock.md). Идентификатор пользователя передайте в параметре пути `userId` (в gRPC API — в поле `user_id`). В ответе возвращается срок действия блокировки в поле `userBlock.expiresAt` (`user_block.expires_at` в gRPC API). Если активной блокировки нет, поле `userBlock` не возвращается.

    Чтобы снять блокировку, воспользуйтесь методом REST API [removeUserBlock](../../idp/api-ref/User/removeUserBlock.md) для ресурса [User](../../idp/api-ref/User/index.md) или вызовом gRPC API [UserService/RemoveUserBlock](../../idp/api-ref/grpc/User/removeUserBlock.md). Идентификатор пользователя передайте в параметре пути `userId` (в gRPC API — в поле `user_id`).

{% endlist %}

#### Полезные ссылки {#see-also}

* [{#T}](../../concepts/password-policy.md)
* [{#T}](./deactivate-user.md)
* [{#T}](./reset-user-password.md)
* [{#T}](./edit-user.md)
