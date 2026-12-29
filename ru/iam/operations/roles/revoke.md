---
alternate:
  - href: ru/iam/operations/roles/revoke.md
    type: text/markdown
    title: Markdown version
---
# Отзыв роли на ресурс

{% note info %}

{% include [access-control-vs-roles-notice](../../../_includes/iam/access-control-vs-roles-notice.md) %}

{% endnote %}

Если вы хотите запретить [субъекту](../../concepts/access-control/index.md#subject) доступ к ресурсу, отзовите у него соответствующие роли на этот ресурс и на ресурсы, от которых наследуются права доступа. Подробнее читайте в разделе [{#T}](../../concepts/access-control/index.md).


## Отозвать роль {#revoke-one-role}

{% list tabs group=instructions %}

- Консоль управления {#console}

    * Чтобы отозвать роль в каталоге и его дочерних ресурсах:

        {% include [update-access-binding-user-console-folder](../../../_includes/resource-manager/update-access-binding-user-console-folder.md) %}

    * Чтобы отозвать роль в облаке:

        {% include [update-access-binding-user-console-cloud](../../../_includes/resource-manager/update-access-binding-user-console-cloud.md) %}

    * Чтобы отозвать сразу все роли в каталоге или облаке:

        1. В [консоли управления]({{ link-console-main }}) на панели сверху нажмите ![image](../../../_assets/console-icons/layout-side-content-left.svg) или ![image](../../../_assets/console-icons/chevron-down.svg) и выберите каталог или облако.
        1. Перейдите на вкладку ![persons-lock](../../../_assets/console-icons/persons-lock.svg) **{{ ui-key.yacloud.common.resource-acl.label_access-bindings }}**.
        1. Выберите пользователя в списке и нажмите значок ![image](../../../_assets/console-icons/ellipsis.svg) напротив имени пользователя.
        1. Если вы хотите отозвать все роли пользователя в облаке — нажмите кнопку **{{ ui-key.yacloud_components.acl.action.revoke-access }}** и подтвердите отзыв.

- CLI {#cli}

    {% include [cli-install](../../../_includes/cli-install.md) %}

    Чтобы отозвать роль у субъекта, удалите права доступа для соответствующего ресурса:

    1. {% include [list-access-bindings-via-cli](../../../_includes/iam/list-access-bindings-via-cli.md) %}
    1. Чтобы удалить права доступа, выполните команду:

        ```bash
        yc <имя_сервиса> <категория_ресурса> remove-access-binding \
            --id <идентификатор_ресурса> \
            --role <идентификатор_роли> \
            --subject <тип_субъекта>:<идентификатор_субъекта>
        ```

        Где:
        * `--id` — идентификатор ресурса, с которого отзывается роль.
        * `--role` — идентификатор роли, которую надо отозвать, например `resource-manager.clouds.owner`.
        * `--subject` — обозначение [субъекта](../../concepts/access-control/index.md#subject), у которого отзывается роль.

            {% cut "Обозначения субъектов" %}

            {% include [subjects-designations-cli](../../../_includes/iam/subjects-designations-cli.md) %}

            {% endcut %}

- {{ TF }} {#tf}

    {% include [terraform-install](../../../_includes/terraform-install.md) %}

    1. Чтобы отозвать роль у субъекта на ресурс, найдите в конфигурационном файле описание ресурса:

        ```
        resource "yandex_resourcemanager_cloud_iam_binding" "admin" {
            cloud_id    = "<идентификатор_облака>"
            role        = "<роль>"
            members     = ["<тип_субъекта_1>:<идентификатор_субъекта_1>",
                           "<тип_субъекта_2>:<идентификатор_субъекта_2>",
                           ...,
                           "<тип_субъекта_n>:<идентификатор_субъекта_n>"]
        }
        ```

    1. Удалите запись с информацией о субъекте, у которого нужно отозвать права, из перечня [субъектов](../../concepts/access-control/index.md#subject) `members`.

        {% cut "Обозначения субъектов" %}

        {% include [subjects-designations-terraform](../../../_includes/iam/subjects-designations-terraform.md) %}

        {% endcut %}

       Подробнее о параметрах ресурса `yandex_resourcemanager_cloud_iam_binding` читайте в [документации провайдера]({{ tf-provider-resources-link }}/resourcemanager_cloud_iam_binding).

    1. Проверьте корректность конфигурационных файлов.

        1. В командной строке перейдите в папку, где вы создали конфигурационный файл.
        1. Выполните проверку с помощью команды:

          ```
          terraform plan
          ```

       Если конфигурация описана верно, в терминале отобразится список создаваемых ресурсов и их параметров. Если в конфигурации есть ошибки, {{ TF }} на них укажет.

    1. Разверните облачные ресурсы.

        1. Если в конфигурации нет ошибок, выполните команду:

           ```
           terraform apply
           ```

        1. Подтвердите создание ресурсов: введите в терминал слово `yes` и нажмите **Enter**.

        После этого в указанном каталоге будут созданы все требуемые ресурсы. Проверить создание ресурса можно в [консоли управления]({{ link-console-main }}) или с помощью команды [CLI](../../../cli/quickstart.md):

        ```
        yc resource-manager cloud list-access-bindings <имя_или_идентификатор_облака>
        ```

- API {#api}

    Чтобы отозвать роль у субъекта на ресурс, удалите соответствующие права доступа:

    1. {% include [include](../../../_includes/iam/list-access-bindings-via-api.md) %}
    1. Сформируйте тело запроса, например в файле `body.json`. В теле запроса укажите, какие назначенные права доступа необходимо удалить. Например, отзовите у пользователя `ajei8n54hmfh********` роль `editor`:

        **body.json:**
        ```json
        {
            "accessBindingDeltas": [{
                "action": "REMOVE",
                "accessBinding": {
                    "roleId": "editor",
                    "subject": {
                        "id": "ajei8n54hmfh********",
                        "type": "userAccount"
                        }
                    }
                }
            ]
        }
        ```

        Где:

        * `roleId` — назначаемая роль.
        * `subject` — [субъект](../../concepts/access-control/index.md#subject), которому назначается роль.

            {% cut "Обозначения субъектов" %}

            {% include [subjects-designations-api](../../../_includes/iam/subjects-designations-api.md) %}

            {% endcut %}

    1. Отзовите роль, удалив назначенные права доступа:

        {% include [grant-role-folder-via-curl](../../../_includes/iam/grant-role-folder-via-curl.md) %}

{% endlist %}
