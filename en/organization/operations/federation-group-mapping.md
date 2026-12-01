---
title: Configuring a federated user group mapping
description: Configure mapping of identity provider groups with {{ org-full-name }} groups via {{ cloud-center }} or Terraform.
alternate:
  - href: en/organization/operations/federation-group-mapping.md
    type: text/markdown
    title: Markdown version
---

# Configuring a federated user group mapping

To configure user access to {{ yandex-cloud }} resources using [group mapping](../concepts/add-federation.md#group-mapping):

1. [Create user groups](./create-group.md) in {{ org-full-name }}.
1. [Configure their access permissions](./access-manage-group.md) to {{ yandex-cloud }} resources.
1. Create user groups in your [identity provider](../concepts/add-federation.md#federation-usage) and add users to them.

    {% note info %}

    You can use existing user groups.

    {% endnote %}

1. Set up user group mapping in the identity provider's SAML attribute settings. To learn how to do this, consult the identity provider's documentation or contact their support.

    Identity providers offer guides on how to set up group mapping:

   * [{{ keycloak }}](../tutorials/federations/group-mapping/keycloak.md).
   * [{{ microsoft-idp.adfs-full }}](../tutorials/federations/group-mapping/adfs.md).
   * [{{ microsoft-idp.entra-id-full }}](../tutorials/federations/group-mapping/entra-id.md).
   * [Google](https://support.google.com/a/answer/11143403?sjid=815248229840499495-EU).

1. Set up user group mapping in the federation settings:

    {% include [group-mapping-roles-necessary](../../_includes/organization/group-mapping-roles-necessary.md) %}

    {% list tabs group=instructions %}

    - {{ cloud-center }} UI {#cloud-center}

      1. Log in to [{{ org-full-name }}]({{ link-org-cloud-center }}) with an administrator or organization owner account.

      1. In the left-hand panel, select ![VectorSquare](../../_assets/console-icons/vector-square.svg) **{{ ui-key.yacloud_org.pages.federations }}**.

      1. Click the line with the required federation and go to the **{{ ui-key.yacloud_org.form.group-mapping.note.tab-idp }}** tab.

      1. If group mapping is not enabled yet, click **{{ ui-key.yacloud_org.form.group-mapping.action.enable-mapping }}**.

      1. Click **{{ ui-key.yacloud_org.form.group-mapping.add-group-mapping }}** and configure mapping:

          * **{{ ui-key.yacloud_org.form.group-mapping.field-external-group }}**: Enter the name of an identity provider group.
          * **{{ ui-key.yacloud_org.form.group-mapping.field-internal-group }}**: Select a {{ org-full-name }} group from the list.

      1. Click **{{ ui-key.yacloud_org.actions.add }}**.

      1. Repeat the previous two steps for all groups being mapped.

    - {{ TF }} {#tf}

      {% include [terraform-definition](../../_tutorials/_tutorials_includes/terraform-definition.md) %}

      {% include [terraform-install](../../_includes/terraform-install.md) %}

      1. In the {{ TF }} configuration file, describe the resources you want to create:

          ```hcl
          # Enabling federated user group mapping

          resource "yandex_organizationmanager_group_mapping" "my_group_map" {
           federation_id = "<federation_ID>"
           enabled       = true
          }

          # Configuring a federated user group mapping

          resource "yandex_organizationmanager_group_mapping_item" "group_mapping_item" {
            federation_id     = "<federation_ID>"
            internal_group_id = "<Cloud_Organization_group>"
            external_group_id = "<identity_provider_group>"

          depends_on = [yandex_organizationmanager_group_mapping.my_group_map]
          }

          resource "yandex_organizationmanager_group_mapping_item" "group_mapping_item-2" {
            federation_id     = "<federation_ID>"
            internal_group_id = "<Cloud_Organization_group>"
            external_group_id = "<identity_provider_group>"

          depends_on = [yandex_organizationmanager_group_mapping.my_group_map]
          }
          ```

          Where:
          * `federation_id`: Federation ID.
          * `internal_group_id`: {{ org-full-name }} group ID.
          * `external_group_id`: Name of an identity provider group.

          For more on the properties of the `yandex_organizationmanager_group_mapping_item` resource, see [this provider guide]({{ tf-provider-resources-link }}/organizationmanager_group_mapping_item).
      1. Create the resources:

          {% include [terraform-validate-plan-apply](../../_tutorials/_tutorials_includes/terraform-validate-plan-apply.md) %}

          {{ TF }} will create all the required resources. You can check resource availability in the [{{ cloud-center }} interface]({{ link-org-cloud-center }}).

    {% endlist %}
