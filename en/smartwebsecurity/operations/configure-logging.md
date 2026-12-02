---
title: Configuring logging in {{ sws-full-name }}
description: Follow this guide to configure logging in {{ sws-full-name }}.
alternate:
  - href: en/smartwebsecurity/operations/configure-logging.md
    type: text/markdown
    title: Markdown version
---

# Configuring logging via {{ sws-name }}

This method provides detailed logs of request checks by security rules, WAF, and ARL. In the profile, you can select the rule types and verdicts to be logged. [Logging via {{ alb-name }}](configure-logging-alb.md) saves the load balancer's HTTP requests along with the result of the {{ sws-name }} check.

{% include [logging-services](../../_includes/smartwebsecurity/logging-services.md) %}

### Enable logging {#enable-logging}

Logging can be enabled when creating a [security profile](profile-create.md) or [proxy server](proxy-create.md), as well as when editing them.

{% note info %}

To configure logging in a security profile, you need the [smart-web-security.editor](../security/index.md#smart-web-security-editor) role on the [folder](../../resource-manager/concepts/resources-hierarchy.md#folder) containing the profile. To view logs in {{ monium-name }}, you need a [role with log read permissions](../../monium/security/index.md#roles-list).

{% endnote %}

{% list tabs group=instructions %}

- Security profile ({{ monium-name }}) {#monium}

  1. In the [management console]({{ link-console-main }}), select the folder containing the {{ sws-name }} profile.
  1. [Navigate]({{ link-console-main }}/link/smartwebsecurity) to **{{ ui-key.yacloud.iam.folder.dashboard.label_smartwebsecurity }}**.
  1. In the left-hand panel, select ![image](../../_assets/smartwebsecurity/profiles.svg) **{{ ui-key.yacloud.smart-web-security.title_profiles }}**.
  1. In the row with the profile you need, click ![ellipsis](../../_assets/console-icons/ellipsis.svg) and select ![pencil](../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.common.edit }}**.
  1. Enable **{{ ui-key.yacloud.smart-web-security.SecurityProfileForm.LoggingSection.loggingEnable_6eK2x }}**.
  1. In the **{{ ui-key.yacloud.smart-web-security.SecurityProfileForm.LoggingSection.outputTitle_tw1oT }}** field, select **{{ monium-name }}**.
  1. Configure the log filters:

     {% include [security-profile-logging-options](../../_includes/smartwebsecurity/security-profile-logging-options.md) %}

  1. Click **{{ ui-key.yacloud.common.save }}**.

- Proxy server ({{ cloud-logging-name }}) {#logging}

  1. In the [management console]({{ link-console-main }}), select the folder containing the proxy server.
  1. [Navigate]({{ link-console-main }}/link/smartwebsecurity) to **{{ ui-key.yacloud.iam.folder.dashboard.label_smartwebsecurity }}**.
  1. In the left-hand panel, select ![image](../../_assets/smartwebsecurity/domain-protection-icon.svg) **{{ ui-key.yacloud.smart-web-security.label_domain-protection }}**.
  1. In the row of the proxy server in question, click ![ellipsis](../../_assets/console-icons/ellipsis.svg) and select ![pencil](../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.common.edit }}**.
  1. Enable **{{ ui-key.yacloud.smart-web-security.ProxyServerForm.swith-enable-logging_e42nT }}**.
  1. Select the {{ cloud-logging-name }} [log group](../../logging/migration-to-monium.md) to write logs to or [create a new one](../../logging/migration-to-monium.md).
  1. Optionally, to reduce the volume of logs, create a discard rule:

      1. Under **{{ ui-key.yacloud.smart-web-security.ProxyServerForm.add-rule_fnmLk }}**, click **{{ ui-key.yacloud.smart-web-security.ProxyServerForm.discard-rules-title_xn6cP }}**.
      1. Select **HTTP codes** or **HTTP code classes** for which you want to reduce log entries.
      1. Specify the **share of logs to discard**, ranging from `0%` (all logs are recorded) to `100%` (no logs are recorded).

      For other HTTP codes, add separate rules.

  1. Click **{{ ui-key.yacloud.common.save }}**.

- {{ at-name }} {#at}

  Configure the logging of {{ sws-name }} events to an {{ objstorage-name }} [bucket](../../storage/concepts/bucket.md). Before creating a trail, [prepare a bucket and service account](../../audit-trails/operations/create-trail.md#before-you-begin).

  1. In the [management console]({{ link-console-main }}), select the folder containing the {{ sws-name }} profile.
  1. [Navigate]({{ link-console-main }}/link/audit-trails) to **{{ ui-key.yacloud.iam.folder.dashboard.label_audit-trails }}**.
  1. Click **{{ ui-key.yacloud.audit-trails.button_create-trail }}**.
  1. In the **{{ ui-key.yacloud.audit-trails.label_log-receiver }}** field, select **{{ ui-key.yacloud.audit-trails.label_objectStorage }}**.
  1. In the **{{ ui-key.yacloud.audit-trails.label_bucket }}** field, select the prepared bucket.
  1. Disable **{{ ui-key.yacloud.audit-trails.label_control-plane-collection-new }}**.
  1. Under **{{ ui-key.yacloud.audit-trails.label_data-plane-collection-new }}**, clear the list and select **{{ ui-key.yacloud.audit-trails.label_smartwebsecurity }}**.
  1. Under **{{ ui-key.yacloud.audit-trails.label_service-account }}**, select the prepared account with the [storage.uploader](../../storage/security/index.md#storage-uploader) role for the bucket and the [audit-trails.viewer](../../audit-trails/security/index.md#at-viewer) role for the folder containing the security profile.
  1. Under **{{ ui-key.yacloud.audit-trails.section_general-info }}**, enter a name for the trail, e.g., `trail-sws`.
  1. Click **{{ ui-key.yacloud.common.create }}**.

  The system will log all data events from {{ sws-name }} in the current folder, ignoring management events.

  For other ways to enable event logging, see [this article](../../audit-trails/operations/create-trail.md).

  To make {{ sws-full-name }} deliver its events to {{ at-name }}:

  1. In the [management console]({{ link-console-main }}), select the folder containing the {{ sws-name }} profile.
  1. [Navigate]({{ link-console-main }}/link/smartwebsecurity) to **{{ ui-key.yacloud.iam.folder.dashboard.label_smartwebsecurity }}**.
  1. In the left-hand panel, select ![image](../../_assets/smartwebsecurity/profiles.svg) **{{ ui-key.yacloud.smart-web-security.title_profiles }}**.
  1. In the row with the security profile you need, click ![ellipsis](../../_assets/console-icons/ellipsis.svg) and select ![pencil](../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.common.edit }}**.
  1. Enable **{{ ui-key.yacloud.smart-web-security.SecurityProfileForm.LoggingSection.loggingEnable_6eK2x }}**.
  1. In the **{{ ui-key.yacloud.smart-web-security.SecurityProfileForm.LoggingSection.outputTitle_tw1oT }}** field, select **{{ at-name }}**.
  1. Configure the log filters:

     {% include [security-profile-logging-options](../../_includes/smartwebsecurity/security-profile-logging-options.md) %}

  1. Click **{{ ui-key.yacloud.common.save }}**.

  This allows configuring event delivery only from specific security profiles or only for specific rules and verdicts.

{% endlist %}

### Viewing logs {#view-logs}

{% list tabs group=instructions %}

- {{ sws-name }} UI {#console}

  For a security profile:

  {% include [log-requests](../../_includes/smartwebsecurity/log-requests.md) %}

  For a proxy server:

  The [logging.viewer](../../logging/migration-to-monium.md) role for the log group is required.

  1. In the [management console]({{ link-console-main }}), select the folder containing the proxy server.
  1. [Navigate]({{ link-console-main }}/link/smartwebsecurity) to **{{ ui-key.yacloud.iam.folder.dashboard.label_smartwebsecurity }}**.
  1. In the left-hand panel, select ![image](../../_assets/smartwebsecurity/domain-protection-icon.svg) **{{ ui-key.yacloud.smart-web-security.label_domain-protection }}**.
  1. Select the proxy server in question.
  1. Navigate to the **{{ ui-key.yacloud.common.logs }}** tab.

  The proxy server logs can also be [viewed in {{ cloud-logging-name }}](../../logging/migration-to-monium.md).

- {{ monium-name }} {#monium}

  1. On the [{{ monium-name }}]({{ link-monium }}) home page, select ![compass](../../_assets/console-icons/compass.svg) **{{ ui-key.yacloud_monitoring.aside-navigation.all-panel.menu.category.explore }}** → **{{ ui-key.yacloud_monitoring.aside-navigation.menu-item.logs.title }}** on the left.
  1. Specify the log search period.
  1. In the query string, specify `project = "folder__<folder_id>` for the folder containing the security profile. Select the cluster and service values for the {{ sws-name }} logs from the drop-down lists.
  1. To find the logs of a specific profile, add the `security_profile_id = "<profile_id>"` condition.

     The query can be composed from labels in the drop-down lists or entered in the [{{ monium-name }} query language](../../monium/logs/query.md). To enter the query, click ![code](../../_assets/console-icons/code.svg).

  1. Click **{{ ui-key.yacloud_monitoring.querystring.action.execute-query }}**. To view the contents of a record, expand it.

- {{ at-name }} {#at}

  To view the logs, you need the [storage.viewer](../../storage/security/index.md#storage-viewer) role for the bucket.

  1. In the [management console]({{ link-console-main }}), select the folder with the bucket.
  1. [Navigate]({{ link-console-main }}/link/storage) to **{{ ui-key.yacloud.iam.folder.dashboard.label_storage }}**.
  1. Select the bucket specified in the trail settings.
  1. On the **{{ ui-key.yacloud.storage.bucket.switch_files }}** tab, find the files for the date in question. [The file path](../../audit-trails/concepts/format-data-plane.md#log-file-name) contains the trail ID and recording date.
  1. [Download](../../storage/operations/objects/download.md) the required JSON file and open it in a text editor.

  Each file contains an array of events. To find a specific [{{ sws-name }} event](../at-ref.md#data-plane-events), search for the value of the `event_type` field in the following format: `yandex.cloud.audit.smartwebsecurity.<event_name>`.


{% endlist %}

## Examples of preset log filters {#filtration}

The examples below relate to security profile logs and are suitable for the {{ sws-name }} and {{ monium-name }} interfaces. Logs are delivered in JSON format, with one record corresponding to one client request processed by {{ sws-name }}.

Queries for log filtering are based on the relationship between [{{ sws-name }}](../concepts/profiles.md#profile-rules-schema) profiles and rules. You can view logs for active, running rules, or rules in **Logging only** (dry run) mode.

Add the required conditions from the examples below to the query selector, keeping the `project`, `cluster`, and `service` labels. The fields are described in [{#T}](../concepts/logging.md).

### Filters for active rules {#active-rule-filters}

* Show requests blocked by basic rules based on specific [conditions](../concepts/conditions.md), e.g., by IP list or region:

    ```text
    module_type = "RULE_CONDITION", meta.matched_rule_verdict = "DENY"
    ```

* Show requests that have triggered the [Smart Protection](../concepts/rules.md#smart-protection-rules) rules with a CAPTCHA challenge:

    ```text
    module_type = "SMART_PROTECTION", meta.matched_rule_verdict = "CAPTCHA"
    ```

* Show requests blocked based on the [WAF](../concepts/waf.md) profile, i.e., by the security profile WAF rules:

    ```text
    module_type = "WAF", meta.matched_rule_verdict = "DENY"
    ```

* Show requests blocked by the [ARL](../concepts/arl.md) profile rules:

    ```text
    meta.arl_verdict = "DENY"
    ```

* Show requests which triggered a specific ARL rule, `arl-rule-1`:

    ```text
    meta.arl_verdict = "DENY", meta.arl_applied_quota_name = "arl-rule-1"
    ```

### Filters for rules in logging mode {#dry-run-filters}

* Show requests that have triggered the [Smart Protection](../concepts/rules.md#smart-protection-rules) rules with a CAPTCHA challenge:

  ```text
  module_type = "SMART_PROTECTION", meta.dry_run_matched_rule_verdict = "CAPTCHA"
  ```

* Show requests that exceeded the specific ARL rule, `arl-rule-1`:

  ```text
  meta.arl_dry_run_exceeded_quota_names = "arl-rule-1"
  ```

You can similarly add other conditions to the filters and adjust them to fit your traffic flow.
