[Документация Yandex Cloud](../../../index.md) > [Yandex Cloud Registry](../../index.md) > [Пошаговые инструкции](../index.md) > Управление реестром > Политика жизненного цикла

# Создание политики жизненного цикла

{% list tabs group=instructions %}

- CLI {#cli}

    Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../../cli/quickstart.md#install).

    По умолчанию используется каталог, указанный при [создании](../../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
    
    Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

    1. Подготовьте [правила политики жизненного цикла](../../concepts/lifecycle-policy.md#rule-types) и сохраните их в файл `rules.json`.

       Пример файла `rules.json`, который содержит правило мягкого удаления Docker-образов с тегами старше 30 дней (период ожидания — 10 дней):

       ```json
       [
         {
           "path_prefix": "/ubuntu",
           "delete": {
             "type": "SOFT_DELETE",
             "cooldown_period_days": 10,
             "older_than_days": 30
           },
           "docker_filters": {
             "tag_status": "TAGGED"
           }
         }
       ]
       ```

    1. Создайте политику жизненного цикла:

       ```bash
       yc cloud-registry registry lifecycle-policy create \
         --name <имя_политики> \
         --description <описание_политики> \
         --registry-id <идентификатор_реестра> \
         --state <состояние_политики> \
         --rules <путь_к_rules.json>
       ```

       Где:
       * `--name` — имя политики.
       * `--description` — описание политики. Необязательный параметр.
       * `--registry-id` — идентификатор реестра, для которого создается политика. На количество политик жизненного цикла для одного реестра действуют [квоты и лимиты](../../concepts/limits.md).
       * `--state` — состояние политики после создания: выключена (`DISABLED`) или включена (`ENABLED`).

          {% note info %}
        
          Чтобы избежать ошибок, рекомендуем создавать политику в состоянии `DISABLED` и включать ее после проверки правил.
        
          {% endnote %}

       * `--rules` — путь к файлу с правилами политики в формате JSON.

       Результат:

       ```text
       done (1s)
       id: e5oq6cd3fuue********
       name: my-lifecycle-policy
       description: Моя политика жизненного цикла
       rules:
         - path_prefix: /ubuntu
           delete:
             type: SOFT_DELETE
             cooldown_period_days: "10"
             older_than_days: "30"
           docker_filters:
             tag_status: TAGGED
       state: DISABLED
       registry_id: e5o6a2blpkb6********
       created_at: "2026-01-21T14:47:01.061840Z"
       modified_at: "2026-01-21T14:47:01.061840Z"
       created_by: bfb7vsfljr3j********
       modified_by: bfb7vsfljr3********
       ```

- Terraform {#tf}

    [Terraform](https://www.terraform.io/) позволяет быстро создать облачную инфраструктуру в Yandex Cloud и управлять ею с помощью файлов конфигураций. В файлах конфигураций хранится описание инфраструктуры на языке HCL (HashiCorp Configuration Language). При изменении файлов конфигураций Terraform автоматически определяет, какая часть вашей конфигурации уже развернута, что следует добавить или удалить.
    
    Terraform распространяется под лицензией [Business Source License](https://github.com/hashicorp/terraform/blob/main/LICENSE), а [провайдер Yandex Cloud для Terraform](https://github.com/yandex-cloud/terraform-provider-yandex) — под лицензией [MPL-2.0](https://www.mozilla.org/en-US/MPL/2.0/).
    
    Подробная информация о ресурсах провайдера в документации на сайте [Terraform](https://www.terraform.io/docs/providers/yandex/index.html) или в [зеркале](../../../terraform/index.md).

    Если у вас еще нет Terraform, [установите его и настройте провайдер Yandex Cloud](../../../tutorials/infrastructure-management/terraform-quickstart.md#install-terraform).
    
    
    Чтобы управлять инфраструктурой с помощью Terraform от имени сервисного аккаунта или пользовательских аккаунтов: аккаунта на Яндексе, федеративного аккаунта и локального пользователя, [аутентифицируйтесь](../../../terraform/authentication.md) соответствующим способом.

    1. Опишите в конфигурационном файле параметры политики жизненного цикла:

       ```hcl
       resource "yandex_cloudregistry_lifecycle_policy" "my-lifecycle-policy" {
         name        = "<имя_политики>"
         description = "<описание_политики>"
         registry_id = "<идентификатор_реестра>"
         state       = "<состояние_политики>"

         rules = [
           {
             path_prefix = "<префикс_пути>"

             delete = {
               type                 = "SOFT_DELETE"
               cooldown_period_days = 10
               older_than_days      = 30
             }

             docker_filters = {
               tag_status = "TAGGED"
             }
           }
         ]
       }
       ```

       Где:
       * `name` — имя политики. Необязательный параметр.
       * `description` — описание политики. Необязательный параметр.
       * `registry_id` — идентификатор реестра, для которого создается политика. На количество политик жизненного цикла для одного реестра действуют [квоты и лимиты](../../concepts/limits.md).
       * `state` — состояние политики после создания: выключена (`DISABLED`) или включена (`ENABLED`).

         {% note info %}

         Чтобы избежать ошибок, рекомендуем создавать политику в состоянии `DISABLED` и включать ее после проверки правил.

         {% endnote %}

       * `rules` — список [правил политики жизненного цикла](../../concepts/lifecycle-policy.md#rule-types). Можно указать несколько объектов в списке.

       Более подробная информация о параметрах ресурса `yandex_cloudregistry_lifecycle_policy` в [документации провайдера](../../../terraform/resources/cloudregistry_lifecycle_policy.md).
    1. Создайте политику жизненного цикла:

       1. В терминале перейдите в директорию с конфигурационным файлом.
       1. Проверьте корректность конфигурации с помощью команды:
       
          ```bash
          terraform validate
          ```
       
          Если конфигурация является корректной, появится сообщение:
       
          ```bash
          Success! The configuration is valid.
          ```
       
       1. Выполните команду:
       
          ```bash
          terraform plan
          ```
       
          В терминале будет выведен список планируемых изменений: ресурсы и/или выходные переменные. На этом этапе изменения не будут внесены. Если в конфигурации есть ошибки, Terraform на них укажет.
       1. Примените изменения конфигурации:
       
          ```bash
          terraform apply
          ```
       
       1. Подтвердите изменения: введите в терминале слово `yes` и нажмите **Enter**.

- API {#api}

    Чтобы создать политику жизненного цикла, воспользуйтесь методом REST API [Create](../../api-ref/LifecyclePolicy/create.md) для ресурса [LifecyclePolicy](../../api-ref/LifecyclePolicy/index.md) или вызовом gRPC API [LifecyclePolicyService/Create](../../api-ref/grpc/LifecyclePolicy/create.md).

{% endlist %}

#### Полезные ссылки {#see-also}

* [Настройка политик жизненного цикла](../../tutorials/lifecycle-policy-examples.md)
* [Политика жизненного цикла в Yandex Cloud Registry](../../concepts/lifecycle-policy.md)