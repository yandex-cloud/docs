{% list tabs group=instructions %}

- {{ cloud-center }} UI {#cloud-center}

  1. Log in to [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. In the left-hand panel, select ![shapes-4](../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}** and select the desired app.
  1. Navigate to the **{{ ui-key.yacloud_org.organization.apps.AppPageLayout.attributes_to71e }}** tab.
  1. To add a user group attribute, in the top-right corner of the page, click ![circles-3-plus](../../_assets/console-icons/circles-3-plus.svg) **{{ ui-key.yacloud_org.organization.apps.AppAttributesPage.action_add_group_attribute_cGM1b }}** and do the following in the window that opens:

      1. In the **{{ ui-key.yacloud_org.organization.apps.GroupAttributeFormDialog.field_attribute_name_rPYTn }}** field, set a name for the user group attribute. The attribute name must be unique within your application.
      1. In the **{{ ui-key.yacloud_org.organization.apps.GroupAttributeFormDialog.field_group_attribute_value_oxrpu }}** field, select one of these values:

          {% include [saml-app-group-assertion](./saml-app-group-assertion.md) %}

      1. Click **{{ ui-key.yacloud.common.add }}**.
  1. To add more user group attributes, in the top-right corner of the page, click ![plus](../../_assets/console-icons/plus.svg) **{{ ui-key.yacloud_org.organization.apps.AppPageLayout.action_add_attribute }}** and do the following in the window that opens:

      1. In the **{{ ui-key.yacloud_org.organization.apps.GroupAttributeFormDialog.field_attribute_name_rPYTn }}** field, set an attribute name unique within your app.
      1. In the **{{ ui-key.yacloud_org.organization.apps.AttributeFormDialogNew.field_attribute_value_dgUAv }}** field, select one of these values:

          {% include [saml-app-assertion-list](./saml-app-assertion-list.md) %}

      1. Optionally, click **{{ ui-key.yacloud_org.organization.apps.AttributeTransformationsSection.action_add_transformation_bc8Cd }}** to add an [attribute transformation](*transform). Select one of the transformation types:

         * `{{ ui-key.yacloud_org.organization.apps.AttributeTransformationsSection.type_extract_after_q4x8n }}`: Returns the part of the value which follows the specified substring. Specify the substring in the **{{ ui-key.yacloud_org.organization.apps.AttributeTransformationsSection.field_substring_siBpY }}** field. For example, `user@site.com` + `@` → `site.com`.
         * `{{ ui-key.yacloud_org.organization.apps.AttributeTransformationsSection.type_extract_before_ju2PE }}`: Returns the part of the value which precedes the specified substring. Specify the substring in the **{{ ui-key.yacloud_org.organization.apps.AttributeTransformationsSection.field_substring_siBpY }}** field. For example, `user@example.com` + `@` → `user`.
         * `{{ ui-key.yacloud_org.organization.apps.AttributeTransformationsSection.type_to_lowercase_vRG6c }}`: Converts all attribute value characters to lowercase.
         * `{{ ui-key.yacloud_org.organization.apps.AttributeTransformationsSection.type_to_uppercase_uF6Br }}`: Converts all attribute value characters to uppercase.
         * `{{ ui-key.yacloud_org.organization.apps.AttributeTransformationsSection.type_trim_3SF6q }}`: Deletes spaces in the beginning and end of the attribute value.
         * `{{ ui-key.yacloud_org.organization.apps.AttributeTransformationsSection.type_if_empty_e5unh }}`: Replaces the current attribute value if it is empty. You can select a replacement value from the list of attribute values or provide your own one. For example, you can use `email` if `username` is empty.
         * `{{ ui-key.yacloud_org.organization.apps.AttributeTransformationsSection.type_constant_tvJWi }}`: Replaces the current value with a specified constant. Provide the constant in the **{{ ui-key.yacloud_org.organization.apps.AttributeTransformationsSection.field_if_empty_value_1K7py }}** field. For example, `<attribute_value>` → `User`.
         * `{{ ui-key.yacloud_org.organization.apps.AttributeTransformationsSection.type_replace_kQ2vN }}`: Replaces the specified substring in the attribute value with another string. Specify the substring in the **{{ ui-key.yacloud_org.organization.apps.AttributeTransformationsSection.field_replace_pattern_hM0Yc }}** field; the replacement string in the **{{ ui-key.yacloud_org.organization.apps.AttributeTransformationsSection.field_replace_replacement_pFtQ8 }}** field. For example, `user@example.com` + `example.com` + `company.com` → `user@company.com`.

      1. Click **{{ ui-key.yacloud.common.add }}**.
  1. To modify an existing attribute, click its row and do the following in the window that opens:
  
      1. Edit the attribute name and/or value.

          {% include [saml-app-nameid-assertion](./saml-app-nameid-assertion.md) %}
      
      1. Click **{{ ui-key.yacloud.common.update }}**.
  1. To delete an existing user or group attribute, click ![ellipsis](../../_assets/console-icons/ellipsis.svg) in its row and select ![trash-bin](../../_assets/console-icons/trash-bin.svg) **{{ ui-key.yacloud.common.delete }}**, then confirm the deletion.

      {% note info %}

      You can delete any attributes except the required `NameID` attribute.

      {% endnote %}

- CLI {#cli}

  {% include [cli-install](../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../_includes/default-catalogue.md) %}

  1. View the description of the CLI command for adding an attribute:

     ```bash
     yc organization-manager idp application saml attribute create --help
     ```

  1. To add a user attribute, run this command:

     ```bash
     yc organization-manager idp application saml attribute create \
       --application-id <app_ID> \
       --name <attribute_name> \
       --value <attribute_value>
     ```

     Where:

     * `--application-id`: SAML application ID.
     * `--name`: Attribute name unique to your application.
     * `--value`: Attribute value. Its possible values are:

       {% include [saml-app-assertion-list](./saml-app-assertion-list.md) %}

  1. To add a user group attribute, run this command:

     ```bash
     yc organization-manager idp application saml attribute create \
       --application-id <app_ID> \
       --name <group_attribute_name> \
       --value <group_attribute_value>
     ```

     Where:

     * `--name`: User group attribute name. The attribute name must be unique within your application.
     * `--value`: Group attribute value. Its possible values are:

       {% include [saml-app-group-assertion](./saml-app-group-assertion.md) %}

  1. To specify the group value (group name, ID, or external ID) the service provider will get, run the following command:

     ```bash
     yc organization-manager idp application saml application update \
       --id <app_ID> \
       --group-distribution-type <group_distribution_type> \
       --group-attribute-name <group_attribute_name> \
       --group-attribute-value <group_value_type>
     ```

     Where:

     * `--id`: SAML application ID. This is a required setting.
     * `--group-distribution-type`: Groups to provide. Its possible values are:
       * `all-groups`: Service provider will get all groups the user belongs to.

           The maximum number of groups is 1,000. If the user belongs to more groups than this, only the first thousand will go to the service provider.

       * `assigned-groups`: Of all the user's groups, the service provider will only get the ones explicitly specified in the **{{ ui-key.yacloud_org.organization.apps.AppPageLayout.assignments_kKzJS }}** tab of the SAML application.
       * `none`: Service provider will not get any of the groups the user belongs to.
     * `--group-attribute-name`: User group attribute name. The attribute name must be unique within your application.
     * `--group-attribute-value`: Group value type. Its possible values are:
       * `name`: Group name. It is used by default.
       * `id`: Group ID.
       * `external-id`: Group's external ID.

  1. To update the attribute, run this command:

     ```bash
     yc organization-manager idp application saml attribute update \
       --id <attribute_ID> \
       --name <new_attribute_name> \
       --value <new_attribute_value>
     ```

  1. To delete the attribute, run this command:

     ```bash
     yc organization-manager idp application saml attribute delete <attribute_ID>
     ```

- {{ TF }} {#tf}

  {% include [terraform-install](../../_includes/terraform-install.md) %}

  1. Describe the following SAML application attributes in the configuration file:

     ```hcl
     resource "yandex_organizationmanager_idp_application_saml_application" "saml_app" {
       organization_id = "<organization_ID>"
       name            = "<application_name>"

       attribute_mapping = {
         name_id  = {
           format = "EMAIL"
         }

         attributes = [{
           name  = "email"
           value = "SubjectClaims.email"
         }, {
           name  = "firstName"
           value = "SubjectClaims.given_name"
         }, {
           name  = "lastName"
           value = "SubjectClaims.family_name"
         }]
       }

       group_claims_settings = {
         group_attribute_name    = "<group_attribute_name>"
         group_attribute_value   = "NAME"
         group_distribution_type = "ALL_GROUPS"
       }
     }
     ```

     Where:

     * `organization_id`: [ID of the organization](../../organization/operations/organization-get-id.md) you want to create your SAML application in. This is a required setting.
     * `name`: SAML application name. This is a required setting.
     * `attributes`: List of attributes {{ org-full-name }} will be delivering to the service provider. Each attribute contains:
       * `name`: Attribute name unique to your application.
       * `value`: Attribute value. Its possible values are:

         {% include [saml-app-assertion-list](./saml-app-assertion-list.md) %}

     * `group_claims_settings`: User group attribute parameters:
       * `group_attribute_name`: User group attribute name. The attribute name must be unique within your application.
       * `group_attribute_value`: Type of the group value the service provider will get. Its possible values are:
         * `NAME`: Group name. It is used by default.
         * `ID`: Group ID.
         * `EXTERNAL_ID`: Group's external ID.
       * `group_distribution_type`: Groups to provide. Its possible values are:
         * `ALL_GROUPS`: Service provider will get all [groups](../../organization/concepts/groups.md) the user belongs to.

             The maximum number of groups this field can include is 1,000. If the user belongs to more groups than this, only the first thousand will go to the service provider.

         * `ASSIGNED_GROUPS`: Of all the user's groups, the service provider will only get the ones explicitly specified in the **{{ ui-key.yacloud_org.organization.apps.AppPageLayout.assignments_kKzJS }}** tab of the SAML application.
         * `NONE`: Service provider will not get any of the groups the user belongs to.

     For more on the properties of the `yandex_organizationmanager_idp_application_saml_application` resource, see [this provider guide]({{ tf-provider-resources-link }}/organizationmanager_idp_application_saml_application).

  1. Apply the changes:

     {% include [terraform-validate-plan-apply](../../_tutorials/_tutorials_includes/terraform-validate-plan-apply.md) %}

     You can check the changes you have made to the resources and their settings in the [{{ cloud-center }} interface]({{ link-org-cloud-center }}).

- API {#api}

  Use the [Application.Update](../../organization/idp/application/saml/api-ref/Application/update.md) REST API method for the [Application](../../organization/idp/application/saml/api-ref/Application/index.md) resource or the [ApplicationService/Update](../../organization/idp/application/saml/api-ref/grpc/Application/update.md) gRPC API call.

{% endlist %}

Make sure the attributes you added are also added to the SAML app's integration settings and can be processed correctly on the service provider's side.

[*transform]: Transformations change the attribute value before sending it in a SAML response, e.g., convert text to lowercase, delete spaces, or extract a part of the string. Transformations apply one by one, from top to bottom.
