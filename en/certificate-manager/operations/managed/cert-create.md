---
title: How to add a Let's Encrypt® certificate in {{ certificate-manager-full-name }}
description: Follow this guide to add a Let's Encrypt® certificate and view its issuance status.
alternate:
  - href: en/certificate-manager/operations/managed/cert-create.md
    type: text/markdown
    title: Markdown version
---

# Adding a Let's Encrypt® certificate

You can only use a [certificate](../../concepts/managed-certificate.md) from {{ certificate-manager-name }} in the [specific](../../concepts/services.md) {{ yandex-cloud }} services.

## Adding a new certificate {#add-certificate}

{% list tabs group=instructions %}

- Management console {#console}

  1. In the [management console]({{ link-console-main }}), select the [folder](../../../resource-manager/concepts/resources-hierarchy.md#folder) to add your certificate to.
  1. [Navigate]({{ link-console-main }}/link/certificate-manager) to **{{ ui-key.yacloud.iam.folder.dashboard.label_certificate-manager }}**.
  1. Click **{{ ui-key.yacloud.certificate-manager.button_empty-action }}**.
  1. In the menu that opens, select **{{ ui-key.yacloud.certificate-manager.managedCertificate_7sBNF }}**.
  1. In the window that opens, enter a name for your certificate in the **{{ ui-key.yacloud.certificate-manager.metadata.field_name }}** field.
  1. Optionally, in the **Description** field, describe the certificate.
  1. In the **{{ ui-key.yacloud.certificate-manager.request.field_domains }}** field, list the domains to issue a certificate for.

     Domain names may contain a mask, e.g., `*.example.com`. If so, select `DNS` as domain ownership verification type. For more, see [Domain ownership verification](../../concepts/challenges.md#dns).
  
  1. Select the [type of domain ownership verification](../../concepts/challenges.md): `{{ ui-key.yacloud.certificate-manager.request.challenge-type_label_dns }}` or `{{ ui-key.yacloud.certificate-manager.request.challenge-type_label_http }}`.
  1. Click **{{ ui-key.yacloud.certificate-manager.request.button_request }}**.

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  1. View the command description:

     ```bash
     yc certificate-manager certificate request --help
     ```

  1. Run this command:

     ```bash
     yc certificate-manager certificate request \
       --name mymanagedcert \
       --domains example.com
     ```

     Where:
     
     * `--name`: Certificate name.
     * `--domains`: Domains that need a certificate.

     Result:

     ```text
     id: fpq6gvvm6piu********
     folder_id: b1g7gvsi89m3********
     created_at: "2020-09-15T08:49:11.533771Z"
     ...
     - example.com
     status: VALIDATING
     updated_at: "2020-09-15T08:49:11.533771Z"
     ```

- {{ TF }} {#tf}

  {% include [terraform-install](../../../_includes/terraform-install.md) %}

  1. In the {{ TF }} configuration file, describe the resource you want to create:

     ```hcl
     resource "yandex_cm_certificate" "le-certificate" {
       name    = "<certificate_name>"
       domains = ["<domain>"]

       managed {
         challenge_type = "<check_type>"
       }
     }
     ```

     Where:
     
     * `domains`: List of domains you need to create a certificate for.
     * `challenge_type`: [Type of domain ownership verification](../../concepts/challenges.md) the domain owner has to [pass](cert-validate.md). Its possible values are:
       
       * `DNS_CNAME`: Create a [DNS record](../../../dns/concepts/resource-record.md) in [CNAME](../../../dns/concepts/resource-record.md#cname) format with the specified value. We recommend this method for automatic certificate renewal.
       * `DNS_TXT`: Create a DNS record in [TXT](../../../dns/concepts/resource-record.md#txt) format with the specified value.
       * `HTTP`: Place the specified value in the specified URL.

     For more on the properties of the `yandex_cm_certificate` resource, see [this provider guide]({{ tf-provider-resources-link }}/cm_certificate).
  
  1. Create the resources:

     {% include [terraform-validate-plan-apply](../../../_tutorials/_tutorials_includes/terraform-validate-plan-apply.md) %}

  This will create a certificate in the specified [folder](../../../resource-manager/concepts/resources-hierarchy.md#folder). You can check the new certificate and its settings using the [management console]({{ link-console-main }}) or this [CLI](../../../cli/) command:

  ```bash
  yc certificate-manager certificate get <certificate_name>
  ```

- API {#api}

  To add a certificate, use the [requestNew](../../api-ref/Certificate/requestNew.md) REST API method for the [Certificate](../../api-ref/Certificate/) resource or the [CertificateService/RequestNew](../../api-ref/grpc/Certificate/requestNew.md) gRPC API call.

{% endlist %}

A new certificate with the `Validating` status will appear in the certificate list. This status means that a request for issuing a Let's Encrypt® certificate has been created. For the request to be processed, [pass ownership verification](cert-validate.md) .

{% note info %}

{% include [checking-domain-rights-cname](../../../_includes/certificate-manager/checking-domain-rights-cname.md) %}

{% endnote %}

## Viewing the certificate issue status {#view-statuses}

You can view the certificate issue status and possible issue errors in the [management console]({{ link-console-main }}):

1. [Navigate]({{ link-console-main }}/link/certificate-manager) to **{{ ui-key.yacloud.iam.folder.dashboard.label_certificate-manager }}**.
1. Select the certificate from the list.
   
   You can find the certificate's current issue status next to the **{{ ui-key.yacloud.certificate-manager.overview.general_label_validation }}** field.

1. To view the status description and outcome, click ![receipt](../../../_assets/console-icons/receipt.svg) **{{ ui-key.yacloud.certificate-manager.overview.button_validation_show-logs }}**.

   For more information about the certificate issue stages, see [Let's Encrypt certificate](../../concepts/managed-certificate.md#issue-statuses).

#### Useful links {#see-also}

* [{#T}](cert-get-content.md)
* [{#T}](cert-validate.md)
* [{#T}](cert-update.md)
