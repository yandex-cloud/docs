---
title: Managing regular scan results in {{ dspm-name }}
description: Follow this guide to learn about the operations you can perform with scan results in {{ sd-full-name }}'s {{ dspm-name }} module.
alternate:
  - href: en/security-deck/operations/dspm/work-with-results.md
    type: text/markdown
    title: Markdown version
---

# Managing regular scan results in {{ dspm-name }}

{% include [note-interface-v1](../../../_includes/security-deck/note-interface-v1.md) %}

Once a [regular scan](../../concepts/dspm.md#scanning) is complete, you can perform the following operations with its results using Interface v1.0:

* [View](#view)
* [Download](#download)
* [Export](#export)
* [View errors](#errors)
* [Delete](#delete)

{% note tip %}

If you initiated bucket scanning via the {{ objstorage-full-name }} interface, you can also use it to [view and manage](../../../storage/operations/buckets/sensitive-data-search.md#view) the scanning results.

{% endnote %}


## Viewing scan results {#view}

{% list tabs group=instructions %}

- Interface v1.0 {#cloud-sd-v1}

  1. Go to [{{ sd-full-name }}]({{ link-sd-main }}).
  1. On the **{{ ui-key.yacloud_org.security-center.dspm.label_dspm }}** page, select `{{ ui-key.yacloud_org.security.dspm.DspmPageLayout.title_prefix_iWUEX }}{{ ui-key.yacloud_org.security.dspm.DspmPageLayout.title_dspm_xm8pa }}` and navigate to the **{{ ui-key.yacloud_org.security-center.dspm.title_scans }}** tab.
  1. Select a scan.
  1. Sensitive data found during the scan, if any, will be displayed on the **{{ ui-key.yacloud_org.security-center.dspm.scan_results-title }}** tab. The information about each detected object is presented in the following columns:

     * `{{ ui-key.yacloud_org.dspm.scan.label_data-type }}`: Search category of the data, e.g., `FULL-NAME-RU-ML`: Full name.
     * `{{ ui-key.yacloud_org.dspm.scan.label_found-occurrence }}`: Sensitive data found.
     * `{{ ui-key.yacloud_org.dspm.scan.scan-issue_data-source }}`: Data source name.
     * `{{ ui-key.yacloud_org.dspm.scan.results_resource-name }}`: Name of the resource the data was found in.
     * `{{ ui-key.yacloud_org.dspm.scan.scan-issue_object-path }}`: Path to the file the data was found in.

     You can also view information about detected sensitive data by selecting ![alerts](../../../_assets/security-deck/alerts.svg) **{{ ui-key.yacloud_org.security-center.label_alerts }}** in the left-hand panel.

{% endlist %}

## Downloading scan results {#download}

{% include [download-scan-intro](../../../_includes/security-deck/download-scan-intro.md) %}

{% list tabs group=instructions %}

- Interface v1.0 {#cloud-sd-v1}

  1. Go to [{{ sd-full-name }}]({{ link-sd-main }}).
  1. On the **{{ ui-key.yacloud_org.security-center.dspm.label_dspm }}** module page, select `{{ ui-key.yacloud_org.security.dspm.DspmPageLayout.title_prefix_iWUEX }}{{ ui-key.yacloud_org.security.dspm.DspmPageLayout.title_dspm_xm8pa }}` and navigate to the **{{ ui-key.yacloud_org.security-center.dspm.title_scans }}** tab.
  1. To the right of the scan, click ![image](../../../_assets/console-icons/ellipsis.svg) and select ![image](../../../_assets/console-icons/arrow-shape-down-to-line.svg) **{{ ui-key.yacloud_org.dspm.scan.action_download-results }}**.

     Alternatively, go to the scan page, click **{{ ui-key.yacloud_org.common.more }}** ![image](../../../_assets/console-icons/chevron-down.svg), and select ![image](../../../_assets/console-icons/arrow-shape-down-to-line.svg) **{{ ui-key.yacloud_org.dspm.scan.action_download-results }}**.

  1. In the **{{ ui-key.yacloud_components.security.dspm.header_scan_result_sensitive_data }}** field, specify how to display names, contact information, and other personal data.
  1. Click **{{ ui-key.yacloud_components.security.dspm.action_button_apply }}**.

{% endlist %}

## Exporting scan results {#export}

{% include [export-scan-intro](../../../_includes/security-deck/export-scan-intro.md) %}

{% list tabs group=instructions %}

- Interface v1.0 {#cloud-sd-v1}

  1. Go to [{{ sd-full-name }}]({{ link-sd-main }}).
  1. On the **{{ ui-key.yacloud_org.security-center.dspm.label_dspm }}** module page, select `{{ ui-key.yacloud_org.security.dspm.DspmPageLayout.title_prefix_iWUEX }}{{ ui-key.yacloud_org.security.dspm.DspmPageLayout.title_dspm_xm8pa }}` and navigate to the **{{ ui-key.yacloud_org.security-center.dspm.title_scans }}** tab.
  1. To the right of the scan, click ![image](../../../_assets/console-icons/ellipsis.svg) and select ![image](../../../_assets/console-icons/folder-arrow-up-in.svg) **{{ ui-key.yacloud_org.dspm.scan.action_export-results }}**.

     Alternatively, go to the scan page, click **{{ ui-key.yacloud_org.common.more }}** ![image](../../../_assets/console-icons/chevron-down.svg), and select ![image](../../../_assets/console-icons/folder-arrow-up-in.svg) **{{ ui-key.yacloud_org.dspm.scan.action_export-results }}**.

  1. In the window that opens, set the export settings:
  
     * In the **{{ ui-key.yacloud_components.security.dspm.label_field_bucket }}** field, select the bucket to save the results to.
     * In the **Path to bucket** field, set the [prefix](../../../storage/concepts/object.md#folder) of the object to save the results to.
     * In the **{{ ui-key.yacloud_components.security.dspm.field_file_name }}** field, specify the name of the file to save the results to. The file will automatically get the `.csv` extension.
     * In the **{{ ui-key.yacloud_components.security.dspm.field_service_account }}** field, select the service account with the `storage.uploader` [role](../../../iam/concepts/access-control/roles.md) for the selected bucket and `kms.keys.encrypter` for the [encryption key](../../../kms/concepts/key.md), if the bucket is [encrypted](../../../storage/concepts/encryption.md).
     * Click **{{ ui-key.yacloud_components.security.dspm.action_export_with_validation }}** to export the results with parameter validation.

       If the selected service account does not have enough permissions for the operation, the information about this will be displayed on the **{{ ui-key.yacloud_components.security.dspm.tab_issues_title }}** tab.

       Expand the section with information about missing roles, select the service account, and click ![list-check](../../../_assets/console-icons/list-check.svg) **{{ ui-key.yacloud_org.security.dspm.ScanForm.table_action_assign_roles_bw4am }}** to grant the lacking permissions to this service account. Then click **{{ ui-key.yacloud_components.security.dspm.action_export_with_validation }}** again.

     Alternatively, you can export the results without parameter validation by clicking the **{{ ui-key.yacloud_components.security.dspm.action_button_export_without_validation }}**. If the selected service account does not have enough permissions for the operation, you will see an error.

{% endlist %}

## Viewing scan errors {#errors}

{% list tabs group=instructions %}

- Interface v1.0 {#cloud-sd-v1}

  1. Go to [{{ sd-full-name }}]({{ link-sd-main }}).
  1. On the **{{ ui-key.yacloud_org.security-center.dspm.label_dspm }}** module page, select `{{ ui-key.yacloud_org.security.dspm.DspmPageLayout.title_prefix_iWUEX }}{{ ui-key.yacloud_org.security.dspm.DspmPageLayout.title_dspm_xm8pa }}` and navigate to the **{{ ui-key.yacloud_org.security-center.dspm.title_scans }}** tab.
  1. Select the scan and navigate to the **{{ ui-key.yacloud_org.security-center.dspm.scan-issues-title }}** tab.

     You can also view information about scan errors by selecting ![alerts](../../../_assets/security-deck/alerts.svg) **{{ ui-key.yacloud_org.security-center.label_alerts }}** in the left-hand panel.

  For more information about scanning errors, see [{#T}](../../diagnostics/dspm-diagnostics.md).

{% endlist %}

{% include [errors-scan-outro](../../../_includes/security-deck/errors-scan-outro.md) %}

## Deleting scan results {#delete}

{% list tabs group=instructions %}

- Interface v1.0 {#cloud-sd-v1}

  1. Go to [{{ sd-full-name }}]({{ link-sd-main }}).
  1. On the **{{ ui-key.yacloud_org.security-center.dspm.label_dspm }}** module page, select `{{ ui-key.yacloud_org.security.dspm.DspmPageLayout.title_prefix_iWUEX }}{{ ui-key.yacloud_org.security.dspm.DspmPageLayout.title_dspm_xm8pa }}` and navigate to the **{{ ui-key.yacloud_org.security-center.dspm.title_scans }}** tab.
  1. To the right of the scan, click ![image](../../../_assets/console-icons/ellipsis.svg) and select ![image](../../../_assets/console-icons/trash-bin.svg) **{{ ui-key.yacloud.common.delete }}**.

     Alternatively, go to the scan page, click **{{ ui-key.yacloud_org.common.more }}** ![image](../../../_assets/console-icons/chevron-down.svg), and select ![image](../../../_assets/console-icons/trash-bin.svg) **{{ ui-key.yacloud.common.delete }}**.

  1. In the window that opens, confirm the deletion.

{% endlist %}