---
title: Как удалить управляемый сертификат в {{ certificate-manager-full-name }}
description: Удалите управляемый сертификат из {{ certificate-manager-name }} через консоль управления, CLI, Terraform или API.
alternate:
  - href: ru/certificate-manager/operations/managed/cert-delete.md
    type: text/markdown
    title: Markdown version
---

# Удалить управляемый сертификат

Если для сертификата включена защита от удаления, сначала [выключите ее](cert-modify.md).

Чтобы удалить [управляемый сертификат](../../concepts/managed-certificate.md):

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите [каталог](../../../resource-manager/concepts/resources-hierarchy.md#folder), в который был добавлен сертификат.
  1. [Перейдите]({{ link-console-main }}/link/certificate-manager) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_certificate-manager }}**.
  1. В строке с нужным сертификатом нажмите значок ![image](../../../_assets/console-icons/ellipsis.svg) и выберите ![trash](../../../_assets/console-icons/trash-bin.svg) **{{ ui-key.yacloud.common.delete }}**.
  1. В открывшемся окне нажмите кнопку **{{ ui-key.yacloud.common.delete }}**.

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды для удаления сертификата:

     ```bash
     yc certificate-manager certificate delete --help
     ```

  1. Удалите сертификат:

     ```bash
     yc certificate-manager certificate delete \
       --id <идентификатор_сертификата>
     ```

     Где `--id` — идентификатор сертификата. Вместо него можно указать имя сертификата в параметре `--name`.

- {{ TF }} {#tf}

  {% include [terraform-definition](../../../_tutorials/_tutorials_includes/terraform-definition.md) %}

  {% include [terraform-install](../../../_includes/terraform-install.md) %}

  Пример ниже относится к сертификату Let's Encrypt, созданному с помощью {{ TF }}.

  1. Откройте файл конфигурации {{ TF }} и удалите фрагмент с описанием сертификата:

     {% cut "Пример описания сертификата" %}

     ```hcl
     ...
     resource "yandex_cm_certificate" "le-certificate" {
       name        = "managed-certificate-for-dns"
       description = "this is a certificate for tls"
       domains     = ["my-domain.ru"]

       managed {
         challenge_type = "DNS_CNAME"
       }
     }
     ...
     ```

     {% endcut %}

  1. Примените изменения:

     {% include [terraform-validate-plan-apply](../../../_tutorials/_tutorials_includes/terraform-validate-plan-apply.md) %}

  Проверить удаление сертификата можно в [консоли управления]({{ link-console-main }}) или с помощью команды [CLI](../../../cli/):

  ```bash
  yc certificate-manager certificate list
  ```

- API {#api}

    Воспользуйтесь методом REST API [delete](../../api-ref/Certificate/delete.md) для ресурса [Certificate](../../api-ref/Certificate/index.md) или вызовом gRPC API [CertificateService/Delete](../../api-ref/grpc/Certificate/delete.md).

    Передайте идентификатор сертификата в поле `certificateId` для REST API или `certificate_id` для gRPC API.

{% endlist %}
