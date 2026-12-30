---
title: Как предоставить доступ к приложению-ссылке в {{ org-full-name }}
description: Из этой статьи вы узнаете, как настроить доступ к приложению-ссылке в {{ org-full-name }}.
alternate:
  - href: ru/organization/operations/applications/linked-set-access-bindings.md
    type: text/markdown
    title: Markdown version
---

# Настроить доступ к приложению-ссылке в {{ org-full-name }}

{% include [note-preview-by-request](../../../_includes/note-preview-by-request.md) %}

Чтобы предоставить доступ к [приложению-ссылке](../../concepts/applications/linked.md), назначьте [роли](../../../iam/concepts/access-control/roles.md) субъектам. [Узнайте](../../security/index.md#roles-list), какие роли действуют в сервисе, чтобы назначить нужные.

Управлять доступом к приложениям-ссылкам может пользователь, которому назначена [роль](../../security/index.md#organization-manager-admin) `organization-manager.admin` или выше.

Чтобы настроить доступ к приложению-ссылке:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  {% include [app-set-access-bindings-ui](../../../_includes/organization/app-set-access-bindings-ui.md) %}

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  Используйте CLI [версии 1.58.0](../../../cli/release-notes.md#v-1-58-0) или выше.

  1. Посмотрите описание команды для назначения роли:

     ```bash
     yc organization-manager idp application linked application add-access-bindings --help
     ```

  1. [Узнайте идентификатор приложения-ссылки](./linked-get.md) и посмотрите, какие роли уже назначены на приложение:

     ```bash
     yc organization-manager idp application linked application list-access-bindings \
       <идентификатор_приложения>
     ```

  1. Выберите команду в зависимости от задачи.

     Чтобы назначить роль на приложение-ссылку, выполните команду:

     ```bash
     yc organization-manager idp application linked application add-access-bindings \
       --id <идентификатор_приложения> \
       --role <идентификатор_роли> \
       --subject <тип_субъекта>:<идентификатор_субъекта>
     ```

     Чтобы отозвать роль, укажите роль и субъекта из полученного списка:

     ```bash
     yc organization-manager idp application linked application remove-access-bindings \
       --id <идентификатор_приложения> \
       --role <идентификатор_роли> \
       --subject <тип_субъекта>:<идентификатор_субъекта>
     ```

     В обеих командах:

     * `--id` — [идентификатор приложения-ссылки](./linked-get.md).
     * `--role` — идентификатор [роли](../../security/index.md#roles-list).
     * `--subject` — тип и идентификатор субъекта, например `userAccount:<идентификатор_пользователя>`.

  1. Проверьте, что роль назначена или отозвана у нужного субъекта:

     ```bash
     yc organization-manager idp application linked application list-access-bindings \
       <идентификатор_приложения>
     ```

- API {#api}

    Чтобы посмотреть назначенные роли, воспользуйтесь методом REST API [listAccessBindings](../../idp/application/linked/api-ref/Application/listAccessBindings.md) для ресурса [Application](../../idp/application/linked/api-ref/Application/index.md) или вызовом gRPC API [ApplicationService/ListAccessBindings](../../idp/application/linked/api-ref/grpc/Application/listAccessBindings.md).

    Чтобы назначить или отозвать роль, воспользуйтесь методом REST API [updateAccessBindings](../../idp/application/linked/api-ref/Application/updateAccessBindings.md) для ресурса [Application](../../idp/application/linked/api-ref/Application/index.md) или вызовом gRPC API [ApplicationService/UpdateAccessBindings](../../idp/application/linked/api-ref/grpc/Application/updateAccessBindings.md).

{% endlist %}


#### Полезные ссылки {#see-also}

* [{#T}](../../concepts/applications/linked.md)
* [{#T}](./linked-create.md)
* [{#T}](./linked-update.md)
* [{#T}](./linked-get.md)
* [{#T}](./linked-deactivate-remove.md)
