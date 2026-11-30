---
title: Creating a data source in {{ dspm-name }}
description: Follow this guide to create data sources from {{ objstorage-full-name }} buckets and disks in {{ yandex-360 }} using the {{ sd-full-name }} {{ dspm-name }} module.
alternate:
  - href: en/security-deck/operations/dspm/create-data-source.md
    type: text/markdown
    title: Markdown version
---

# Preparing data for scanning in {{ dspm-name }}

To start a [continuous update scan](create-scan.md#cloud-sd-v2), create a [scope](#cloud-sd-v2) in Interface v2.0.

Before [creating](create-scan.md#cloud-sd-v1) a regular scan in {{ dspm-name }}, prepare a [data source](#cloud-sd-v1) in Interface v1.0. You can also do this when creating a scan.


## Getting started {#before-begin}

{% include [dspm-before-begin-section](../../../_includes/security-deck/dspm-before-begin-section.md) %}


## Creating a scan scope or data source {#change-scaning}

{% list tabs group=instructions %}

- Interface v2.0 {#cloud-sd-v2}

  Enabling {{ dspm-full-name }} automatically starts [data analysis](discovery-mode.md) in {{ objstorage-full-name }} [buckets](../../../storage/concepts/bucket.md). After data analysis detects potentially dangerous resources, you can create a scan scope for them:
  
  {% include [create-scan-area](../../../_includes/security-deck/dspm-create-scan-area.md) %}

- Interface v1.0 {#cloud-sd-v1}

  {% include [note-interface-v1](../../../_includes/security-deck/note-interface-v1.md) %}

  A [data source](../../concepts/dspm.md#data-source) contains information about the storages to scan and additional settings. The available storages are {{ objstorage-full-name }} [buckets](../../../storage/concepts/bucket.md) and [disks]({{ link-yandex }}/support/yandex-360/business/disk/web/{{ lang }}/index.html) in {{ yandex-360 }}. You cannot use both [{{ objstorage-name }}](../../../storage/) and [{{ yandex-360 }}]({{ link-yandex }}/support/yandex-360/business/admin/{{ lang }}/) storage in the same data source.

  To create a data source for {{ objstorage-name }} and {{ yandex-360 }}:
  
  1. Go to [{{ sd-full-name }}]({{ link-sd-main }}).
  1. In the left-hand panel, select ![Database-Magnifier](../../../_assets/console-icons/database-magnifier.svg) **{{ ui-key.yacloud_org.security-center.label_dspm }}**.
  1. On the **{{ ui-key.yacloud_org.security-center.dspm.label_dspm }}** page, select `{{ ui-key.yacloud_org.security.dspm.DspmPageLayout.title_prefix_iWUEX }}{{ ui-key.yacloud_org.security.dspm.DspmPageLayout.title_dspm_xm8pa }}` and navigate to the **{{ ui-key.yacloud_org.security-center.dspm.title_data-sources }}** tab.
  1. In the top-right corner, click **{{ ui-key.yacloud_org.dspm.data-sources.label_create-source }}** ![chevron-down](../../../_assets/console-icons/chevron-down.svg) and select ![storage-logo](../../../_assets/storage/storage-logo.svg) **{{ ui-key.yacloud_org.security.dspm.dataSourceTypes.object_storage_meF3x }}** or ![storage-logo](../../../_assets/security-deck/yandex360-logo.svg) **{{ ui-key.yacloud_org.security.dspm.dataSourceTypes.yandex_360_1TUsr }}**.
 
      {% list tabs %}

      - {{ ui-key.yacloud_org.security.dspm.dataSourceTypes.object_storage_meF3x }}

        Add the resources you want to scan to the data source:
           * To add individual buckets, click ![circle-plus](../../../_assets/console-icons/circle-plus.svg) **{{ ui-key.yacloud_org.dspm.scan-resource-group.button_select_bucket }}** and select one or more buckets from available folders.

              You can filter buckets by access settings (`{{ ui-key.yacloud.storage.buckets.value_private-bucket }}` or `{{ ui-key.yacloud.storage.buckets.value_public-bucket }}`) and by bucket name as needed.

           * To add [clouds](../../../resource-manager/concepts/resources-hierarchy.md#cloud) or [folders](../../../resource-manager/concepts/resources-hierarchy.md#folder) to your data source, click ![circle-plus](../../../_assets/console-icons/circle-plus.svg) **{{ ui-key.yacloud_org.dspm.scan-resource-group.button_select_cloud_catalog }}** and select all or some of the available clouds and/or folders.

             After you select clouds and folders under **{{ ui-key.yacloud_org.dspm.scan-resource-group.label_include_in_scan }}**, select the buckets to scan:

             * **{{ ui-key.yacloud_org.dspm.scan-resource-group.title_all_buckets }}**
               The data source will include all buckets in the selected clouds and folders. In which case the scan will cover not only the buckets existing at the time you create the data source but also those you add to these clouds and folders by the time you run the scan in the future.
             * **{{ ui-key.yacloud_org.dspm.scan-resource-group.public_buckets }}**
               The data source will include buckets with [public access](../../../storage/operations/buckets/bucket-availability.md) configured. Only these buckets will be scanned for personal data. Disable public access for these buckets to automatically remove them from the scan.

      - {{ ui-key.yacloud_org.security.dspm.dataSourceTypes.yandex_360_1TUsr }}

        1. Click **{{ ui-key.yacloud_org.security.dspm.Yandex360DataSourceForm.action_configure-connection_v6Gjm }}** and configure integration with the {{ yandex-360 }} organization:
            1. Specify the [Organization 360]({{ link-yandex }}/support/yandex-360/business/admin/{{ lang }}/org-admin) ID.

                You can look up the ID in your [company profile](https://admin.yandex.com/company-profile) in the organization administrator account.

            1. Enter the [OAuth token]({{ ya-oauth-url }}/authorize?response_type=token&client_id=c0e37287a72a43658011f68ef6e70def).
            1. Optionally, to provide access to custom resources, e.g., to scan custom disks, [create]({{ link-yandex }}/support/yandex-360/business/admin/{{ lang }}/security-service-applications) a service application and specify the following properties:
                * **{{ ui-key.yacloud_org.security.dspm.Yandex360DataSourceForm.field_client_id_iVUvK }}**
                * **{{ ui-key.yacloud_org.security.dspm.Yandex360DataSourceForm.field_client_secret_pcFGg }}**

                {% note info %}

                This feature is not available for the {{ yandex-360 }} Minimum [plan](https://yandex.ru/support/yandex-360/business/purchase/{{ lang }}/plans/payment-plans-ru).

                {% endnote %}

            1. Click **{{ ui-key.yacloud.common.save }}**.

        1. Add the resources you want to scan to the data source:
            * To add shared disks to your organization, click **{{ ui-key.yacloud_org.security.dspm.Yandex360DataSourceForm.action_add_resources_2qrRH }}** under **{{ ui-key.yacloud_org.security.dspm.Yandex360DataSourceForm.section_organization_resources_title_5u8qX }}**. Click ![circle-plus](../../../_assets/console-icons/circle-plus.svg) **{{ ui-key.yacloud_org.security.dspm.Yandex360DataSourceForm.button_add_disk_nUBSX }}** and select objects from the folders you have access to.
            * To add custom disks to the data source, click **{{ ui-key.yacloud_org.security.dspm.Yandex360DataSourceForm.action_add_resources_2qrRH }}** under **{{ ui-key.yacloud_org.security.dspm.Yandex360DataSourceForm.section_user_resources_title_aN75p }}**. Click ![circle-plus](../../../_assets/console-icons/circle-plus.svg) **{{ ui-key.yacloud_org.security.dspm.Yandex360DataSourceForm.button_add_disk_nUBSX }}** and select objects from the folders you have access to.
            * To add all available disks to the data source, click **{{ ui-key.yacloud_org.security.dspm.Yandex360DataSourceForm.label_all_disks_5KEY9 }}** under **{{ ui-key.yacloud_org.security.dspm.Yandex360DataSourceForm.section_organization_resources_title_5u8qX }}** or **{{ ui-key.yacloud_org.security.dspm.Yandex360DataSourceForm.section_user_resources_title_aN75p }}**. The scan will include not only the disks existing in the selected organization when the data source is created, but also disks added later (by the time of the scan).
        1. Under **{{ ui-key.yacloud_org.security.dspm.Yandex360DataSourceForm.label_public_access }}**, select one of the following values:

            * `{{ ui-key.yacloud_org.security.dspm.Yandex360DataSourceForm.public_access_all_files }}`: Scan all files regardless of their access level.
            * `{{ ui-key.yacloud_org.security.dspm.Yandex360DataSourceForm.public_access_public_files }}`: Scan [shared-access]({{ link-yandex }}/support/yandex-360/business/disk/web/{{ lang }}/share/personal-and-public-access#vidy-dostupa) files only. Such files are accessible to anyone with the link, including users outside the organization. Files restricted to the organization or specific users are not included in the scan.

      {% endlist %}

  1. Under **{{ ui-key.yacloud_org.dspm.scan-resource-group.label_include_files }}**, specify one or more scan scopes:

      {% include [datasource-filetypes](../../../_includes/security-deck/datasource-filetypes.md) %}

  1. If you want to add resources with different scan scope selection settings to the same data source, click **{{ ui-key.yacloud_org.dspm.data-sources.action_add_resources }}** and repeat steps `6` and `7` in the section that appears.

      You can add any number of resource groups to a single data source for scanning.

  1. {% include [source-info](../../../_includes/security-deck/source-info.md) %}
  1. Click **{{ ui-key.yacloud_org.dspm.data-sources.action_create-source }}**.

  As a result, the new source will appear in the list of data sources. Now you can select this data source when [creating a scan](create-scan.md).

{% endlist %}

#### Useful links {#see-also}

* [{#T}](./create-scan.md)
* [{#T}](../../concepts/dspm.md)
* [{#T}](../../security/index.md)