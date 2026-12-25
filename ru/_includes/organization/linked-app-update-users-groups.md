{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![shapes-4](../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}** и выберите нужное приложение-ссылку.

      {% include [find-app-console-filter-tip](./find-app-console-filter-tip.md) %}

  1. Перейдите на вкладку **{{ ui-key.yacloud_org.organization.apps.AppPageLayout.assignments_kKzJS }}**.
  1. Чтобы добавить в приложение пользователя или группу пользователей:

      1. Нажмите кнопку ![person-plus](../../_assets/console-icons/person-plus.svg) **{{ ui-key.yacloud_org.organization.apps.AppAssignmentsPage.action_add-assignments }}**.
      1. В открывшемся окне выберите нужного пользователя или группу пользователей.
      1. Нажмите кнопку **{{ ui-key.yacloud.common.add }}**.
  1. Чтобы удалить пользователя или группу пользователей из приложения:

      1. В списке пользователей и групп в строке с нужным пользователем или группой нажмите значок ![ellipsis](../../_assets/console-icons/ellipsis.svg) и выберите ![trash-bin](../../_assets/console-icons/trash-bin.svg) **{{ ui-key.yacloud_org.organization.apps.AssignmentsTable.action_remove }}**.
      1. Подтвердите действие.

- CLI {#cli}

  {% include [cli-install](../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../_includes/default-catalogue.md) %}

  Используйте CLI [версии 1.58.0](../../cli/release-notes.md#v-1-58-0) или выше.

  1. Посмотрите описание команды для добавления пользователя или группы:

     ```bash
     yc organization-manager idp application linked application add-assignments --help
     ```

  1. Чтобы добавить пользователя или группу, выполните команду:

     ```bash
     yc organization-manager idp application linked application add-assignments \
       --id <идентификатор_приложения> \
       --subject-id <идентификатор_пользователя_или_группы>
     ```

     В параметре `--id` укажите [идентификатор приложения-ссылки](../../organization/operations/applications/linked-get.md), в параметре `--subject-id` — идентификатор пользователя или группы. Чтобы удалить пользователя или группу из приложения, замените `add-assignments` на `remove-assignments`.

  1. Проверьте список пользователей и групп приложения:

     ```bash
     yc organization-manager idp application linked application list-assignments \
       <идентификатор_приложения>
     ```

- API {#api}

    Чтобы получить список пользователей и групп приложения, воспользуйтесь методом REST API [listAssignments](../../organization/idp/application/linked/api-ref/Application/listAssignments.md) для ресурса [Application](../../organization/idp/application/linked/api-ref/Application/index.md) или вызовом gRPC API [ApplicationService/ListAssignments](../../organization/idp/application/linked/api-ref/grpc/Application/listAssignments.md).

    Чтобы изменить список, воспользуйтесь методом REST API [updateAssignments](../../organization/idp/application/linked/api-ref/Application/updateAssignments.md) для ресурса [Application](../../organization/idp/application/linked/api-ref/Application/index.md) или вызовом gRPC API [ApplicationService/UpdateAssignments](../../organization/idp/application/linked/api-ref/grpc/Application/updateAssignments.md).

{% endlist %}
