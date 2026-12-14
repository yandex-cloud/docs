---
title: Как добавить управляемый сертификат в {{ certificate-manager-full-name }}
description: Добавьте управляемый сертификат от Let's Encrypt или НУЦ Минцифры в {{ certificate-manager-name }} и посмотрите статус его выпуска.
alternate:
  - href: ru/certificate-manager/operations/managed/cert-create.md
    type: text/markdown
    title: Markdown version
---

# Добавить управляемый сертификат

[Управляемый сертификат](../../concepts/managed-certificate.md) можно запросить у Let's Encrypt или НУЦ Минцифры. Запрос — это заявка на выпуск сертификата для указанных доменов. Провайдер выпустит сертификат после подтверждения прав на эти домены.

Для начала работы понадобятся зарегистрированный домен или его поддомен и доступ к DNS-записям либо веб-серверу домена. Если домена нет, заранее зарегистрируйте его у стороннего регистратора: в {{ yandex-cloud }} домены не регистрируются.


## Добавить новый сертификат {#add-certificate}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите [каталог](../../../resource-manager/concepts/resources-hierarchy.md#folder), в который будет добавлен сертификат.
  1. [Перейдите]({{ link-console-main }}/link/certificate-manager) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_certificate-manager }}**.
  1. Нажмите **{{ ui-key.yacloud.certificate-manager.button_empty-action }}** и выберите **Управляемый сертификат**.
  1. Введите имя сертификата, например `example-com-cert`.
  1. В поле **Провайдер** выберите **Let's Encrypt** или **НУЦ Минцифры**.
  1. В поле **{{ ui-key.yacloud.certificate-manager.request.field_domains }}** введите список доменов, для которых нужно выпустить сертификат.

     Для Let's Encrypt можно указать несколько доменов, каждый с новой строки. Имена могут содержать маску, например `*.example.com`, если выбран тип проверки `DNS`. Для НУЦ Минцифры укажите только один домен без маски на поддомены.

  1. Выберите [тип проверки прав на домен](../../concepts/challenges.md): `{{ ui-key.yacloud.certificate-manager.request.challenge-type_label_dns }}` или `{{ ui-key.yacloud.certificate-manager.request.challenge-type_label_http }}`.

     При проверке через `DNS` потребуется запись `TXT` или `CNAME` для Let's Encrypt, только `TXT` — для НУЦ Минцифры. При проверке через `HTTP` потребуется файл на веб-сервере, доступный из интернета. Данные для проверки появятся после создания запроса.

  1. Нажмите кнопку **{{ ui-key.yacloud.certificate-manager.request.button_request }}**.

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  Для НУЦ Минцифры используйте консоль управления или API.

  1. Посмотрите описание команды:

     ```bash
     yc certificate-manager certificate request --help
     ```

  1. Запросите сертификат Let's Encrypt, указав свой домен:

     ```bash
     yc certificate-manager certificate request \
       --name example-com-cert \
       --domains example.com \
       --challenge dns
     ```

     Где:

     * `--name` — имя сертификата. Необязательный параметр.
     * `--domains` — домен или список доменов через запятую. Обязательный параметр.
     * `--challenge` — тип проверки прав на домен: `dns` или `http`. Необязательный параметр. В примере выбрана проверка через DNS.

- {{ TF }} {#tf}

  {% include [terraform-install](../../../_includes/terraform-install.md) %}

  Этот пример запрашивает сертификат Let's Encrypt. Для выпуска сертификата НУЦ Минцифры используйте консоль управления или API.

  1. Опишите в конфигурационном файле {{ TF }} параметры ресурса, который необходимо создать:

     ```hcl
     resource "yandex_cm_certificate" "le-certificate" {
       name    = "<имя_сертификата>"
       domains = ["<домен>"]

       managed {
         challenge_type = "<тип_проверки>"
       }
     }
     ```

     Где:

     * `name` — имя сертификата. Обязательный параметр.
     * `domains` — список доменов, для которых нужно выпустить сертификат. Обязательный параметр для управляемого сертификата.
     * `managed` — параметры управляемого сертификата. В блоке укажите обязательный параметр `challenge_type` — [способ проверки прав на домен](../../concepts/challenges.md). Возможные значения:

       * `DNS_CNAME` — проверка через [CNAME-запись](../../../dns/concepts/resource-record.md#cname). Позволяет автоматически подтверждать права при обновлении сертификата.
       * `DNS_TXT` — проверка через [TXT-запись](../../../dns/concepts/resource-record.md#txt).
       * `HTTP` — проверка файла на веб-сервере домена.

     Подробнее о параметрах ресурса `yandex_cm_certificate` в [документации провайдера]({{ tf-provider-resources-link }}/cm_certificate).

  1. Создайте ресурсы:

     {% include [terraform-validate-plan-apply](../../../_tutorials/_tutorials_includes/terraform-validate-plan-apply.md) %}

- API {#api}

    Воспользуйтесь методом REST API [requestNew](../../api-ref/Certificate/requestNew.md) для ресурса [Certificate](../../api-ref/Certificate/index.md) или вызовом gRPC API [CertificateService/RequestNew](../../api-ref/grpc/Certificate/requestNew.md).

    В поле `provider` укажите `LETS_ENCRYPT` или `RUSSIAN_TRUSTED_CA`. Например, чтобы запросить сертификат НУЦ Минцифры, передайте тело запроса REST API:

    ```json
    {
      "folderId": "<идентификатор_каталога>",
      "name": "my-nuc-cert",
      "domains": ["<домен>"],
      "challengeType": "DNS",
      "provider": "RUSSIAN_TRUSTED_CA"
    }
    ```

    Где:

    * `folderId` — идентификатор каталога, в котором будет создан сертификат.
    * `name` — имя сертификата.
    * `domains` — массив доменов. Для НУЦ Минцифры укажите один домен без маски на поддомены.
    * `challengeType` — тип проверки прав на домен: `DNS` или `HTTP`. Для Let's Encrypt проверка через `DNS` поддерживает записи `TXT` и `CNAME`, для НУЦ Минцифры — только `TXT`.
    * `provider` — провайдер сертификата: `LETS_ENCRYPT` для Let's Encrypt или `RUSSIAN_TRUSTED_CA` для НУЦ Минцифры.

    В gRPC API идентификатор каталога и тип проверки передаются в полях `folder_id` и `challenge_type`.

{% endlist %}

После создания запроса сертификат появится в списке со статусом `Validating`. Для завершения выпуска [подтвердите права на каждый домен](cert-validate.md) и дождитесь статуса `Issued`.

{% note info %}

{% include [checking-domain-rights-cname](../../../_includes/certificate-manager/checking-domain-rights-cname.md) %}

{% endnote %}


## Посмотреть статус выпуска сертификата {#view-statuses}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. [Перейдите]({{ link-console-main }}/link/certificate-manager) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_certificate-manager }}**.
  1. Выберите сертификат в списке и откройте вкладку **Обзор**. В поле **Провайдер** указан выбранный при создании удостоверяющий центр.

     Напротив поля **{{ ui-key.yacloud.certificate-manager.overview.general_label_validation }}** будет указан текущий этап выпуска сертификата.

  1. Чтобы посмотреть описание этапа и его результаты, нажмите ![receipt](../../../_assets/console-icons/receipt.svg) **{{ ui-key.yacloud.certificate-manager.overview.button_validation_show-logs }}**.

     Подробнее об этапах выпуска сертификата в разделе [Управляемые сертификаты](../../concepts/managed-certificate.md#issue-statuses).

{% endlist %}

Если на этапе проверки прав на домены отображается `Error`, прочитайте сообщение и проверьте DNS-запись или файл на веб-сервере. Используйте актуальные данные из блока **{{ ui-key.yacloud.certificate-manager.overview.section_challenges }}** на странице сертификата.


#### Полезные ссылки {#see-also}

* [{#T}](cert-get-content.md)
* [{#T}](cert-validate.md)
* [{#T}](cert-update.md)
