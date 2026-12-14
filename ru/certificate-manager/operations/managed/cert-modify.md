---
title: Как изменить управляемый сертификат в {{ certificate-manager-full-name }}
description: Измените имя, описание, метки и защиту от удаления управляемого сертификата в {{ certificate-manager-name }}.
alternate:
  - href: ru/certificate-manager/operations/managed/cert-modify.md
    type: text/markdown
    title: Markdown version
---

# Изменить управляемый сертификат

Вы можете изменить имя, описание, метки и защиту от удаления [управляемого сертификата](../../concepts/managed-certificate.md) от Let's Encrypt или НУЦ Минцифры. Чтобы изменить параметры:

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором находится сертификат.
  1. [Перейдите]({{ link-console-main }}/link/certificate-manager) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_certificate-manager }}**.
  1. В строке с нужным сертификатом нажмите ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![pencil](../../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.certificate-manager.overview.action_edit-meta }}**.
  1. Измените имя, описание или метки сертификата. При необходимости включите или выключите опцию **Защита от удаления**.
  1. Нажмите **{{ ui-key.yacloud.common.save }}**.

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды для изменения сертификата:

     ```bash
     yc certificate-manager certificate update --help
     ```

  1. Измените параметры сертификата:

     ```bash
     yc certificate-manager certificate update \
       --id <идентификатор_сертификата> \
       --new-name <новое_имя> \
       --description "<описание>" \
       --labels environment=production \
       --deletion-protection
     ```

     Где:

     * `--id` — идентификатор сертификата. Вместо него можно указать имя сертификата в параметре `--name`.
     * `--new-name` — новое имя сертификата. Необязательный параметр.
     * `--description` — новое описание сертификата. Необязательный параметр.
     * `--labels` — метки сертификата в формате `ключ=значение`. Необязательный параметр.
     * `--deletion-protection` — включить защиту от удаления. Необязательный параметр. Чтобы выключить защиту, используйте `--no-deletion-protection`.

     Укажите только те параметры, которые нужно изменить.

- {{ TF }} {#tf}

  {% include [terraform-definition](../../../_tutorials/_tutorials_includes/terraform-definition.md) %}

  {% include [terraform-install](../../../_includes/terraform-install.md) %}

  Пример ниже относится к сертификату Let's Encrypt, созданному с помощью {{ TF }}.

  1. Откройте файл конфигурации {{ TF }} и измените имя или описание сертификата:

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

  Проверить изменение сертификата и его настроек можно в [консоли управления]({{ link-console-main }}) или с помощью команды [CLI](../../../cli/):

  ```bash
  yc certificate-manager certificate get <имя_сертификата>
  ```

- API {#api}

    Воспользуйтесь методом REST API [update](../../api-ref/Certificate/update.md) для ресурса [Certificate](../../api-ref/Certificate/index.md) или вызовом gRPC API [CertificateService/Update](../../api-ref/grpc/Certificate/update.md).

    Передайте идентификатор сертификата и новые значения параметров. В поле `updateMask` для REST API или `update_mask` для gRPC API укажите изменяемые поля. Например, для изменения имени и описания укажите `name,description`.

{% endlist %}
