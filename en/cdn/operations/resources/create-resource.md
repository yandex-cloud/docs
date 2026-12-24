---
title: How to create a resource in {{ cdn-full-name }}
description: Follow this guide to create a resource.
alternate:
  - href: en/cdn/operations/resources/create-resource.md
    type: text/markdown
    title: Markdown version
---

# Creating a resource

To create a [resource](../../concepts/resource.md):

{% list tabs group=instructions %}

- Management console {#console}

  1. In the [management console]({{ link-console-main }}), select the [folder](../../../resource-manager/concepts/resources-hierarchy.md#folder) where you want to create a resource.
  1. [Navigate]({{ link-console-main }}/link/cdn) to **{{ ui-key.yacloud.iam.folder.dashboard.label_cdn }}**.
  1. Click **{{ ui-key.yacloud.cdn.button_resource-create }}**.
  1. Configure the basic CDN resource settings:

      {% note tip %}

      {% include [copy-configuration](../../../_includes/cdn/copy-configuration.md) %}

      {% endnote %}

      * Under **{{ ui-key.yacloud.cdn.label_resource-content }}**:
        * Turn the **{{ ui-key.yacloud.cdn.label_access }}** option on or off.
        * In the **{{ ui-key.yacloud.cdn.label_content-query-type }}** field, select `{{ ui-key.yacloud.cdn.value_query-type-one-origin }}` or `{{ ui-key.yacloud.cdn.value_query-type-group-origin }}`:
          * When requesting `{{ ui-key.yacloud.cdn.value_query-type-one-origin }}` content, select the **{{ ui-key.yacloud.cdn.label_source-type }}**: `{{ ui-key.yacloud.cdn.value_source-type-url }}`, `{{ ui-key.yacloud.cdn.label_bucket }}`, or `{{ ui-key.yacloud.cdn.label_balancer }}`, and specify the [origin](../../concepts/origins.md).
          * When requesting content `{{ ui-key.yacloud.cdn.value_query-type-group-origin }}`, select an [origin group](../../concepts/origins.md#groups) or create a new one:
            1. Click **{{ ui-key.yacloud.common.create }}**.
            1. Specify **{{ ui-key.yacloud.cdn.field_group-name }}**.
            1. Configure origins:
                * Specify the **{{ ui-key.yacloud.cdn.label_source-type }}**: `{{ ui-key.yacloud.cdn.value_source-type-url }}`, `{{ ui-key.yacloud.cdn.label_bucket }}`, or `{{ ui-key.yacloud.cdn.label_balancer }}`.

                  {% include [bucket-website-hosting-tip](../../../_includes/cdn/bucket-website-hosting-tip.md) %}

                * Specify an origin.
                * Select the **{{ ui-key.yacloud.cdn.field_origin-state }}**: `{{ ui-key.yacloud.cdn.value_active }}` or `{{ ui-key.yacloud.cdn.value_backup }}`.
            1. Add other origins if needed.
            1. Click **{{ ui-key.yacloud.common.create }}**. In the **{{ ui-key.yacloud.cdn.label_origins-group }}** field, you will see the name of the created origin group.

          For details, see [{#T}](../../concepts/origins.md).
        * In the **{{ ui-key.yacloud.cdn.label_protocol }}** field, select a protocol for the origins.
        * In the **{{ ui-key.yacloud.cdn.label_host-header }}** field, select `{{ ui-key.yacloud.cdn.label_cname }}`, `{{ ui-key.yacloud.cdn.value_host-header-resend }}`, or `{{ ui-key.yacloud.cdn.value_host-header-custom }}`. If you select the last option, fill in the **{{ ui-key.yacloud.cdn.label_custom-host-header }}** field.

          [Learn more about the `Host` header in CDN server requests to origins](../../concepts/servers-to-origins-host.md).

        * In the **{{ ui-key.yacloud.cdn.label_personal-domain }}** field, specify the primary domain name you will use in your website links to CDN-hosted content, e.g., `cdn.example.com`.

          You can add multiple **Domain names**. Names may include characters other than [ASCII](https://{{ lang }}.wikipedia.org/wiki/ASCII), e.g., Cyrillic or [Punycode](https://{{ lang }}.wikipedia.org/wiki/Punycode). The first name is considered the primary domain name.

          {% note alert %}

          You cannot change the primary domain name used for content distribution after creating a CDN resource.

          {% endnote %}

        * Optionally, add [labels](../../concepts/labels.md):
          1. Click **{{ ui-key.yacloud.component.label-set.button_add-label }}**.
          1. Enter a label in `key: value` format.
          1. Press **Enter**.

      * Under **{{ ui-key.yacloud.cdn.label_additional }}**:
        * In the **{{ ui-key.yacloud.cdn.label_certificate-type }}** field, select one of the options:
          * `{{ ui-key.yacloud.cdn.value_do-not-use }}`: Resource will only be available over HTTP.
          * `{{ ui-key.yacloud.cdn.value_certificate-custom }}`: Select a certificate. The resource will be available over HTTP and HTTPS.

          {% include [certificate-usage](../../../_includes/cdn/certificate-usage.md) %}

          [Learn more about configuring TLS certificates for HTTPS connections](../../concepts/clients-to-servers-tls.md).
        * Optionally, to enable [request redirection](../../concepts/http-rewrite.md) on a CDN resource, do the following:
          1. Enable **{{ ui-key.yacloud.cdn.field_rewrite-rule-redirect }}**.
          1. In the **{{ ui-key.yacloud.cdn.field_rewrite-rule-body }}** field, set a rule, e.g., `/(.*) /new-folder/$1`.

              {% include [rewrite-rule-description](../../../_includes/cdn/rewrite-rule-description.md) %}

          1. In the **{{ ui-key.yacloud.cdn.field_rewrite-rule-flag }}** field, specify the required [flag](../../concepts/http-rewrite.md#flag):

              {% include [rewrite-flag-list](../../../_includes/cdn/rewrite-flag-list.md) %}

      * Under **{{ ui-key.yacloud.cdn.label_resource-security }}**:

        * In the **{{ ui-key.yacloud.cdn.label_tls-profile }}** field, select the [TLS security profile](../../concepts/clients-to-servers-tls.md#tls-profiles).
        * In the **{{ ui-key.yacloud.cdn.label_redirect }}** field, select `{{ ui-key.yacloud.cdn.value_do-not-use }}` or `{{ ui-key.yacloud.cdn.value_redirect-http-to-https }}`.

          To redirect clients from HTTP to HTTPS, select a [TLS certificate](../../concepts/clients-to-servers-tls.md) for the resource domain name. If you do not have a certificate yet, create the resource without redirection. Once you get the certificate, [add it to the resource](configure-basics.md) and enable redirection.

        * Optionally, to restrict access to resource content with [secure tokens](../../concepts/secure-tokens.md), enable **{{ ui-key.yacloud.cdn.field_secure-key-enabled }}**:

          {% include [enable-secure-token](../../../_includes/cdn/enable-secure-token.md) %}

          [Learn more about access via a secure token](enable-secure-token.md).

        * {% include [enable-ip-policy](../../../_includes/cdn/enable-ip-policy.md) %}

        * Optionally, to configure a [country-based access policy](../../concepts/geo-acl.md):

          1. Enable **Country-based access**.
          1. In the **Access policy** field, select `Block specified countries` or `Allow specified countries only`.
          1. In the **Country list** field, enter two-letter uppercase [country codes](../../concepts/geo-acl.md#country-codes) separated by commas, e.g., `RU, KZ`.

          For details, see [{#T}](configure-geo-acl.md).

  1. Click **{{ ui-key.yacloud.common.continue }}**.
  1. Optionally, under **{{ ui-key.yacloud.cdn.label_resource-cache }}**, do the following:

      {% include [setup-later](../../../_includes/cdn/setup-later.md) %}

      * Under **{{ ui-key.yacloud.cdn.label_resource-cache-cdn-cache }}**:
        * Enable **{{ ui-key.yacloud.cdn.label_resource-cache-cdn-cache-enabled }}**.
        * Select a caching mode and set the cache lifetime.

          * For `{{ ui-key.yacloud.cdn.resources.label_resource-cache-cdn-cache-settings-type-origin-headers_bQ9is }}`, specify a fallback lifetime. It applies if the origin does not set a cache lifetime in the `Cache-Control` or `Expires` header.
          * For `{{ ui-key.yacloud.cdn.resources.label_resource-cache-cdn-cache-settings-type-cdn-settings_wWAT7 }}`, specify the default lifetime. It applies regardless of the origin’s caching headers. You can also set a separate lifetime for each HTTP status code.

      * Under **{{ ui-key.yacloud.cdn.label_resource-cache-browser-cache }}**:
        * Enable **{{ ui-key.yacloud.cdn.label_resource-cache-browser-cache-enabled }}**.
        * Select the cache lifetime from the list.
      * Under **{{ ui-key.yacloud.cdn.label_additional }}**:
        * Select the option to ignore Cookies.
        * In the **{{ ui-key.yacloud.cdn.resources.QueryParamsOptions.label_query-params-caching_4zewB }}** field, select a mode:
          * `{{ ui-key.yacloud.cdn.resources.QueryParamsOptions.option_do-not-cache_4J3Bg }}`: Ignore query parameters in the cache key.
          * `{{ ui-key.yacloud.cdn.resources.QueryParamsOptions.option_cache-all_4pexC }}`: Consider all query parameters.
          * `{{ ui-key.yacloud.cdn.resources.QueryParamsOptions.option_cache-all-except_vEGRW }}`: Consider all query parameters except those specified.
          * `{{ ui-key.yacloud.cdn.resources.QueryParamsOptions.option_cache-only_uJKZC }}`: Consider only specified query parameters.

          Specify query parameters for the `{{ ui-key.yacloud.cdn.resources.QueryParamsOptions.option_cache-all-except_vEGRW }}` and `{{ ui-key.yacloud.cdn.resources.QueryParamsOptions.option_cache-only_uJKZC }}` modes. To add a field, click **{{ ui-key.yacloud.cdn.resources.QueriesField.button_add-query-param_x8JXA }}**. You can specify a maximum of ten parameters. The name may be up to 30 characters long. Use Latin letters, digits, and the `_` character.
      * For CDN servers to compress content before sending it to clients, select **{{ ui-key.yacloud.cdn.label_resource-content-gzip-on }}**.

        The content will be sent in `gzip` format with the `Content-Encoding` HTTP header. From origins, only uncompressed content will be requested.

        [Learn more about file compression](enable-compression.md).

      * If you want files larger than 10 MB to be requested and cached in parts, each part no larger than 10 MB, select **{{ ui-key.yacloud.cdn.label_resource-content-slice }}**.

        For segmentation to work, content origins must support partial GET requests with the `Range` header.

        [Learn more about segmentation](enable-segmentation.md).

      [Learn more about caching](configure-caching.md).

  1. Click **{{ ui-key.yacloud.common.continue }}**.
  1. Under **{{ ui-key.yacloud.cdn.label_resource-http-headers }}**:

      {% include [setup-later](../../../_includes/cdn/setup-later.md) %}

      * Under **{{ ui-key.yacloud.cdn.label_resource-http-headers-request-headers }}**:
        * In the **{{ ui-key.yacloud.cdn.label_headers }}** field, click **{{ ui-key.yacloud.common.add }}**.
        * Enter names and values of the headers you need.
      * Under **{{ ui-key.yacloud.cdn.label_resource-http-headers-response-headers }}**:
        * In the **{{ ui-key.yacloud.cdn.label_headers }}** field, click **{{ ui-key.yacloud.common.add }}**.
        * Enter names and values of the headers you need.
        * To [hide origin headers](../../concepts/hiding-headers.md), in the **Hiding of origin headers** field, select `Hide all except listed`.
        * In the **Headers to keep** field, specify those you want to provide to clients, e.g., `Content-Type`.

        {% include [hiding-headers-warning](../../../_includes/cdn/hiding-headers-warning.md) %}

        [Learn more about configuring HTTP headers for requests and responses](configure-headers.md).

        [More on setting up the hiding of origin headers](hiding-headers.md)
      * Under **{{ ui-key.yacloud.cdn.label_resource-http-headers-cors }}**:
        * In the **{{ ui-key.yacloud.cdn.label_resource-http-headers-cors-access }}** field, specify whether to add this header to responses.
        * When adding a header, select the values of the `Origin` header that allow access to the content. To grant access only to specific origins, select `{{ ui-key.yacloud.cdn.label_resource-http-headers-cors-settings-http-origin-for-source-domains }}`, specify the origin domain names and click **{{ ui-key.yacloud.cdn.button_add-domain }}**.

        [Learn more about configuring CORS for responses to clients](configure-cors.md).

      * Under **{{ ui-key.yacloud.cdn.label_resource-http-headers-http-methods }}**, select **{{ ui-key.yacloud.cdn.label_resource-http-headers-allowed-methods }}** from the drop-down list.

        {% note info %}

        {% include [post-method](../../../_includes/cdn/http-post-method.md) %}

        {% endnote %}

        [Learn more about configuring HTTP methods](configure-http.md).

      * Optionally, under **{{ ui-key.yacloud.cdn.sections.StaticResponseSection.section_static-response_v3GRn }}**, set up the HTTP response.

          [Learn more about setting up an HTTP response](configure-response.md).

  1. Click **{{ ui-key.yacloud.cdn.button_wizard-create }}**.
  1. In the **{{ ui-key.yacloud.common.label_additionally }}** step, you can configure log export and origin shielding.

      {% include [setup-later](../../../_includes/cdn/setup-later.md) %}

      * Under **Log export settings**, enable log export.

        [Learn more about log export](configure-logs.md).
      * Under **Origin shielding settings**, enable shielding and select the location you need in the **{{ ui-key.yacloud.cdn.label_shielding-location }}** field.

        [Learn more about shielding](enable-shielding.md).
  1. Click **{{ ui-key.yacloud.common.continue }}**.

- CLI {#cli}

  {% include [include](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  1. View the description of the [CLI](../../../cli/) command to create a resource:

     ```bash
     yc cdn resource create --help
     ```

  1. Get a list of [origin groups](../../concepts/origins.md#groups) in the [folder](../../../resource-manager/concepts/resources-hierarchy.md#folder):

     ```bash
     yc cdn origin-group list --format yaml
     ```

     Result:

     ```text
     - id: "90209"
       folder_id: s0mefo1der7p********
       name: test-group-1
       use_next: true
       origins:
       - id: "561547"
         origin_group_id: "90209"
         source: www.example2.com
         enabled: true
         backup: true
       - id: "561546"
         origin_group_id: "90209"
         source: www.example1.com
         enabled: true
     - id: "90208"
       folder_id: b1g86q4m5ve********
       name: test-group
       use_next: true
       origins:
       - id: "561545"
         origin_group_id: "90208"
         source: www.a2.com
         enabled: true
         backup: true
       - id: "561544"
         origin_group_id: "90208"
         source: www.a1.com
         enabled: true
       ```

  1. Create a resource:

     ```bash
     yc cdn resource create <resource_domain_name> \
       --origin-group-id <origin_group_ID> \
       --origin-protocol <origin_protocol>
     ```

     * Instead of `--origin-group-id`, you can specify the [origin](../../concepts/origins.md) domain name using the `--origin-custom-source` flag.
     * The possible `--origin-protocol` values are `HTTP`, `HTTPS`, and `MATCH` (same as the client's).

     {% include [certificate-settings-cli](../../../_includes/cdn/certificate-settings-cli.md) %}

     To enable [request redirects](../../concepts/http-rewrite.md) on a CDN resource, use these parameters:

     * `--rewrite-body`: Rewrite rule, e.g., `--rewrite-body '/(.*) /new-folder/$1'`.

         {% include [rewrite-rule-description](../../../_includes/cdn/rewrite-rule-description.md) %}

     * `--rewrite-flag`: [Flag](../../concepts/http-rewrite.md#flag). The possible values are:

         {% include [rewrite-flag-list](../../../_includes/cdn/rewrite-flag-list.md) %}

     * To add [labels](../../concepts/labels.md), use the `--add-labels` parameter, e.g., `--add-labels key1=value1`.

     {% include [access-restrictions-cli](../../../_includes/cdn/access-restrictions-cli.md) %}

     For more information about the `yc cdn resource create` command, see the [CLI reference](../../../cli/cli-ref/cdn/cli-ref/resource/create.md).

     {% include [bucket-website-hosting-tip](../../../_includes/cdn/bucket-website-hosting-tip.md) %}

- {{ TF }} {#tf}

  {% include [terraform-definition](../../../_tutorials/_tutorials_includes/terraform-definition.md) %}

  {% include [terraform-install](../../../_includes/terraform-install.md) %}

  1. In the configuration file, describe the properties of the CDN resource to create:

     {% include [create-resource-tf](../../../_includes/cdn/create-resource-tf.md) %}

     {% include [bucket-website-hosting-tip](../../../_includes/cdn/bucket-website-hosting-tip.md) %}

  1. Create the resources:

     {% include [terraform-validate-plan-apply](../../../_tutorials/_tutorials_includes/terraform-validate-plan-apply.md) %}

     {{ TF }} will create all the required resources. You can check the new CDN resource using the [management console]({{ link-console-main }}) or this CLI command:

     ```bash
     yc cdn resource list
     ```

- API {#api}

    Use the [create](../../api-ref/Resource/create.md) REST API method for the [Resource](../../api-ref/Resource/index.md) resource or the [ResourceService/Create](../../api-ref/grpc/Resource/create.md) gRPC API call.

    To configure caching of query parameters, provide only one of the fields in the `options.queryParamsOptions` object and set `enabled: true` for it:

    * `ignoreQueryString`: If `value: true`, ignore query parameters in the cache key; if `value: false`, consider all query parameters.
    * `queryParamsWhitelist`: Consider only query parameters listed in `value`.
    * `queryParamsBlacklist`: Consider all query parameters except those listed in `value`.

    In the gRPC API, these fields correspond to `ignore_query_string`, `query_params_whitelist`, and `query_params_blacklist` in the `options.query_params_options` object.

    You can restrict access to the resource with [secure tokens](../../concepts/secure-tokens.md) and an [IP-based access policy](../../concepts/ip-address-acl.md).

{% endlist %}

{% include [create-resource-time](../../../_includes/cdn/create-resource-time.md) %}

{% include [get-and-create-cname](../../../_includes/cdn/get-and-create-cname.md) %}

{% include [after-creation-tip](../../../_includes/cdn/after-creation-tip.md) %}

{% include [note-dns-aname](../../../_includes/cdn/note-dns-aname.md) %}

## Examples {#examples}

{% list tabs group=instructions %}

- CLI {#cli}

  Create a resource with HTTP:

  ```bash
  yc cdn resource create testexample.com \
    --origin-group-id 90209 \
    --origin-protocol HTTP
  ```

  Result:

  ```text
  id: s0me1dkfjq********
  ...
  cname: testexample.com
  active: true
  ...
  origin_group_id: "90209"
  origin_group_name: test-group-1
  origin_protocol: HTTP
  ssl_certificate:
  type: DONT_USE
  status: READY
  ```

{% endlist %}

{% note tip %}

{% include [fault-tolerance-recommendations](../../../_includes/cdn/fault-tolerance-recommendations.md) %}

{% endnote %}
