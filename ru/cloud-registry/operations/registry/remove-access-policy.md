---
title: Как удалить политику доступа к реестру {{ cloud-registry-full-name }}
description: Следуя данной инструкции, вы сможете удалить политику доступа к реестру.
alternate:
  - href: ru/cloud-registry/operations/registry/remove-access-policy.md
    type: text/markdown
    title: Markdown version
---

# Удалить политику доступа к реестру

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите [каталог](../../../resource-manager/concepts/resources-hierarchy.md#folder), в котором находится реестр.
  1. [Перейдите]({{ link-console-main }}/link/cloud-registry) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_cloud-registry }}**.
  1. Выберите реестр.
  1. Перейдите на вкладку **{{ ui-key.yacloud.cloud-registry.title_ip-permissions }}**.
  1. Нажмите кнопку **{{ ui-key.yacloud.cloud-registry.registries.button_update-ip-permissions-full }}**.
  1. В строке с политикой доступа, которую вы хотите удалить, нажмите ![trash-bin](../../../_assets/console-icons/trash-bin.svg).
  1. Нажмите кнопку **{{ ui-key.yacloud.common.save }}**.

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  1. Удалите политику доступа к реестру:

     ```bash
     yc cloud-registry registry remove-ip-permissions <имя_или_идентификатор_реестра> \
       --pull <IP-адрес> \
       --push <IP-адрес>
     ```

     Где:
     * `--pull` — флаг, разрешающий скачивание [артефактов](../../concepts/artifacts/index.md) из реестра.
     * `--push` — флаг, разрешающий загрузку артефактов в реестр.

     Результат:

     ```text
     done (1s)
     ```

     Чтобы удалить все настроенные политики доступа к реестру и сразу задать новые, используйте команду `yc cloud-registry registry set-ip-permissions`.

- {{ TF }} {#tf}

  {% include [terraform-install](../../../_includes/terraform-install.md) %}

  1. Откройте конфигурационный файл и удалите IP-адрес из списков `pull` и (или) `push` ресурса `yandex_cloudregistry_registry_ip_permission`, либо удалите ресурс целиком, если политика доступа больше не нужна:

     ```hcl
     resource "yandex_cloudregistry_registry_ip_permission" "my_ip_permission" {
       registry_id = "<идентификатор_реестра>"
       pull        = ["<IP-адрес>"]
       push        = ["<IP-адрес>"]
     }
     ```

     Где:
     * `pull` — IP-адреса, с которых разрешено скачивание [артефактов](../../concepts/artifacts/index.md) из реестра. Необязательный параметр.
     * `push` — IP-адреса, с которых разрешена загрузка артефактов в реестр. Необязательный параметр.

     Более подробная информация о параметрах ресурса `yandex_cloudregistry_registry_ip_permission` в [документации провайдера]({{ tf-provider-resources-link }}/cloudregistry_registry_ip_permission).
  1. {% include [terraform-validate-plan-apply](../../../_tutorials/_tutorials_includes/terraform-validate-plan-apply.md) %}

  Проверить изменение политики доступа можно в [консоли управления]({{ link-console-main }}) или с помощью команды [CLI](../../../cli/):

  ```bash
  yc cloud-registry registry list-ip-permissions <имя_или_идентификатор_реестра>
  ```

- API {#api}

  Чтобы удалить политику доступа к реестру, воспользуйтесь методом REST API [updateIpPermissions](../../api-ref/Registry/updateIpPermissions.md) для ресурса [Registry](../../api-ref/Registry/index.md) или вызовом gRPC API [RegistryService/UpdateIpPermissions](../../api-ref/grpc/Registry/updateIpPermissions.md).

{% endlist %}
