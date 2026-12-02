---
title: How to create a proxy server in {{ sws-full-name }}
description: Follow this guide to create a proxy server to process incoming requests and protect domains in {{ sws-full-name }}.
alternate:
  - href: en/smartwebsecurity/operations/proxy-create.md
    type: text/markdown
    title: Markdown version
---

# Creating a proxy server

{% include [roles-for-creating-proxy-notice](../../_includes/smartwebsecurity/roles-for-creating-proxy-notice.md)%}

{% list tabs group=instructions %}

A [proxy server](../concepts/domain-protect.md#proxy) accepts requests from users to your website or web application and forwards them for validation.

You can add multiple proxy servers, for example, to separate the application's stable version from a version under development.

- Management console {#console}

  1. In the [management console]({{ link-console-main }}), select the [folder](../../resource-manager/concepts/resources-hierarchy.md#folder).
  1. [Navigate]({{ link-console-main }}/link/smartwebsecurity) to **{{ ui-key.yacloud.iam.folder.dashboard.label_smartwebsecurity }}**.
  1. In the left-hand panel, select ![domain-protection-icon](../../_assets/smartwebsecurity/domain-protection-icon.svg) **{{ ui-key.yacloud.smart-web-security.label_domain-protection }}**.
  1. Click **{{ ui-key.yacloud.smart-web-security.ProxyServers.createProxyServer_jatYQ }}**.
  1. Enter a name for the proxy server.
  1. Optionally, provide a description.
  1. Optionally, add [labels](../../resource-manager/concepts/labels.md).
  1. Optionally, to save detailed information about operations with requests:

      1. Enable **{{ ui-key.yacloud.smart-web-security.ProxyServerForm.swith-enable-logging_e42nT }}**.
      1. Select an existing log group or [create a new one](../../logging/migration-to-monium.md).
      1. Optionally, to reduce the stored log data volume, add log discard rules:

          1. Under **{{ ui-key.yacloud.smart-web-security.ProxyServerForm.discard-rules-title_xn6cP }}**, click **{{ ui-key.yacloud.smart-web-security.ProxyServerForm.add-rule_fnmLk }}**.
          1. Select **HTTP codes** or **HTTP code classes** for which you want to reduce log entries.
          1. Specify the **Dropped log ratio**: `0%` records all logs for the selected status codes, while `100%` drops all of them.

          If you need different drop ratios for different HTTP status codes, add separate rules.

  1. Click **{{ ui-key.yacloud.smart-web-security.ProxyServerFormCreate.createServer_sycVk }}**.

{% include [after-proxy-create](../../_includes/smartwebsecurity/after-proxy-create.md) %}

{% endlist %}

{% note info %}

The proxy server has an MTU limit of 1,450 bytes for all packets.

{% endnote %}

#### Useful links {#see-also}

[{#T}](domain-create.md)
