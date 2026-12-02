---
title: Configuring logging in {{ sws-full-name }} via {{ alb-name }}
description: Follow this guide to configure logging in {{ sws-full-name }} via {{ alb-name }}.
alternate:
  - href: en/smartwebsecurity/operations/configure-logging-alb.md
    type: text/markdown
    title: Markdown version
---

# Configuring logging via {{ alb-name }}

This method records the HTTP requests processed by the L7 load balancer, including the {{ sws-name }} test result. For a detailed analysis of triggered rules and log selection by rule types and verdicts, use [logging via {{ sws-name }}](configure-logging.md).

{% include [logging-services](../../_includes/smartwebsecurity/logging-services.md) %}

### Enable logging {#enable-logging}

{% note info %}

To manage [logging](../concepts/logging.md) in the L7 load balancer, you need the following roles:

* [alb.editor](../../application-load-balancer/security/index.md#alb-editor) for the [folder](../../resource-manager/concepts/resources-hierarchy.md#folder) containing the security profile.
* [logging.writer](../../logging/migration-to-monium.md) for the [log group](../../logging/migration-to-monium.md) receiving the logs.

To view logs, you need the [logging.viewer](../../logging/migration-to-monium.md) role for the log group.

{% endnote %}

{% list tabs group=instructions %}

- {{ cloud-logging-name }} {#logging}

  1. In the [management console]({{ link-console-main }}), select the folder containing the load balancer.
  1. [Navigate]({{ link-console-main }}/link/application-load-balancer) to **{{ ui-key.yacloud.iam.folder.dashboard.label_application-load-balancer }}**.
  1. In the list, select the load balancer linked to the security profile.
  1. Click ![image](../../_assets/console-icons/ellipsis.svg) and select **{{ ui-key.yacloud.common.edit }}**.
  1. Under **{{ ui-key.yacloud.alb.section_logs-settings }}**:

      1. Enable **{{ ui-key.yacloud.alb.label_log-requests }}**.
      1. Select the {{ cloud-logging-name }} [log group](../../logging/migration-to-monium.md) to write the load balancer's logs to or [create a new one](../../logging/migration-to-monium.md).
      1. Optionally, to reduce the volume of logs, click **{{ ui-key.yacloud.alb.button_add-discard-rule }}** and set up a [discard rule](../../application-load-balancer/concepts/monitoring.md#discard-logs-rules).

  1. Click **{{ ui-key.yacloud.common.save }}**.

  For other ways to enable logging, see [{#T}](../../application-load-balancer/operations/application-load-balancer-manage-logs.md).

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

  For other ways to enable event logging, see [{#T}](../../audit-trails/operations/create-trail.md).

{% endlist %}

### Viewing logs {#view-logs}

{% list tabs group=instructions %}

- {{ cloud-logging-name }} {#logging}

  1. In the [management console]({{ link-console-main }}), select the folder containing the log group.
  1. [Navigate]({{ link-console-main }}/link/logging) to **{{ ui-key.yacloud.iam.folder.dashboard.label_logging }}**.
  1. Under **{{ ui-key.yacloud.logging.label_groups }}**, select the log group receiving your load balancer logs.
  1. Navigate to the **{{ ui-key.yacloud.common.logs }}** tab.
  1. Specify the log search period.
  1. Set a filter in the [filter expression language](../../logging/migration-to-monium.md) and press **Enter**. For example, to filter logs for a specific load balancer:

      ```text
      resource_type = "alb.loadBalancer" and resource_id = "<load_balancer_ID>"
      ```

  1. To view the contents of a record, expand it.

  You can also [view logs in the {{ alb-name }} UI](../../application-load-balancer/operations/application-load-balancer-get-logs.md).

  ## Examples of log filtering {#filtration}

  One record corresponds to one HTTP request to the L7 load balancer. The result of the {{ sws-name }} check is under `json_payload.smartwebsecurity`. For a description of fields, see the [{{ alb-name }} log reference](../../application-load-balancer/logs-ref.md).

  The conditions below can be combined with the load balancer filter using `and`.

  ### Filters for active rules {#active-rule-filters}

  To filter requests by check result, use the following conditions:

  * Requests blocked by basic rules:

      ```text
      json_payload.smartwebsecurity.matched_rule.rule_type = RULE_CONDITION and json_payload.smartwebsecurity.matched_rule.verdict = DENY
      ```

  * Requests routed by Smart Protection rules to the captcha:

      ```text
      json_payload.smartwebsecurity.matched_rule.rule_type = SMART_PROTECTION and json_payload.smartwebsecurity.matched_rule.verdict = CAPTCHA
      ```

  * Requests blocked by Cloud WAF:

      ```text
      json_payload.smartwebsecurity.matched_rule.rule_type = WAF and json_payload.smartwebsecurity.matched_rule.verdict = DENY
      ```

  * Requests blocked by Cloud ARL:

      ```text
      json_payload.smartwebsecurity.advanced_rate_limiter.verdict = DENY
      ```

  * Requests blocked by a specific ARL rule, e.g., `arl-rule-1`:

      ```text
      json_payload.smartwebsecurity.advanced_rate_limiter.verdict = DENY and json_payload.smartwebsecurity.advanced_rate_limiter.applied_quota_name = "arl-rule-1"
      ```

  ### Filters for rules in logging mode {#dry-run-filters}

  For rules in **Logging only** mode, use the following conditions:

  * Requests that Smart Protection rules would have routed to the captcha:

      ```text
      json_payload.smartwebsecurity.dry_run_matched_rule.rule_type = SMART_PROTECTION and json_payload.smartwebsecurity.dry_run_matched_rule.verdict = CAPTCHA
      ```

  * For ARL, check the `json_payload.smartwebsecurity.advanced_rate_limiter.dry_run_exceeded_quota_names` field, which is a list of rules whose limits have been exceeded. Find the name of the rule in question in the list.

  In **Logging only** mode, ARL rules do not block requests, so the `DENY` verdict will not help them. If the `dry_run_exceeded_quota_names` list is empty, the rule limits in this mode have not been exceeded.

- {{ at-name }} {#at}

  To view the logs, you need the [storage.viewer](../../storage/security/index.md#storage-viewer) role for the bucket.

  1. In the [management console]({{ link-console-main }}), select the folder with the bucket.
  1. [Navigate]({{ link-console-main }}/link/storage) to **{{ ui-key.yacloud.iam.folder.dashboard.label_storage }}**.
  1. Select the bucket specified in the trail settings.
  1. On the **{{ ui-key.yacloud.storage.bucket.switch_files }}** tab, find the files for the date in question. [The file path](../../audit-trails/concepts/format-data-plane.md#log-file-name) contains the trail ID and recording date.
  1. [Download](../../storage/operations/objects/download.md) the required JSON file and open it in a text editor.

  Each file contains an array of events. To find a specific [{{ sws-name }}](../at-ref.md#data-plane-events) event, search for the value of the `event_type` field in the following format: `yandex.cloud.audit.smartwebsecurity.<event_name>`.

{% endlist %}


