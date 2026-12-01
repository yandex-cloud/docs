# Creating a SAML app in {{ org-full-name }} for integration with MTS Link


[MTS Link](https://mts-link.ru/) is a platform for online meetings, webinars, and learning. You can set up SAML-based single sing-on to MTS Link with {{ org-full-name }} as the identity provider (IdP) and MTS Link as the service provider (SP).

To enable your [organization’s](*organization) users to authenticate in MTS Link using {{ org-full-name }}:

1. [Getting started](#before-you-begin).
1. [Create a SAML application](#create-app).
1. [Configure the IdP in MTS Link](#setup-sp).
1. [Set up your application in {{ org-full-name }}](#setup-idp).
1. [Add users to the application](#add-users).
1. [Verify your domain and enable SSO in MTS Link](#enable-sso).
1. [Test single sign-on](#validate).

## Getting started {#before-you-begin}

To configure this integration, you will need:

* Organization in {{ org-full-name }}. If you do not have an organization yet, [create one](../../../organization/operations/enable-org.md).
* Account with access to the organization's SSO settings in MTS Link.
* Corporate email domain you can verify in MTS Link.
* Test user in {{ org-full-name }} with an email address under this domain. If you do not have a suitable user, [add one](../../../organization/operations/add-account.md). Check that the user's profile specifies an email address and their full name.

{% include [saml-app-admin-role](../../../_includes/organization/saml-app-admin-role.md) %}

## Create a SAML application {#create-app}

{% list tabs group=instructions %}

- {{ cloud-center }} UI {#cloud-center}

    1. Log in to [{{ org-full-name }}]({{ link-org-cloud-center }}) and select your organization.
    1. In the left-hand panel, select ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}**.
    1. Click ![circles-3-plus](../../../_assets/console-icons/circles-3-plus.svg) **{{ ui-key.yacloud_org.action.applications.components.create-app }}**.
    1. Select the **{{ ui-key.yacloud_org.organization.apps.AppCreateForm.saml-title_kyofk }}** single sign-on method.
    1. In the **{{ ui-key.yacloud_org.organization.apps.AppCreateForm.field-name_1VbM1 }}** field, enter the application name: `mts-link-saml`.
    1. Click **{{ ui-key.yacloud_org.organization.apps.AppCreateForm.create-app-submit_myxPn }}**.
    1. On the application page, navigate to the **{{ ui-key.yacloud_org.application.overview.oauth_idp_section_title }}** section and copy the following field values:

        * **{{ ui-key.yacloud_org.application.overview.saml_field_issuer }}**
        * **{{ ui-key.yacloud_org.application.overview.saml_field_login }}**
        * **{{ ui-key.yacloud_org.application.overview.saml_field_logout }}**

    1. Under **{{ ui-key.yacloud_org.application.overview.certificate_section_title }}**, click **{{ ui-key.yacloud_org.application.overview.certificate_action_download_cert }}**.

{% endlist %}

You will need the values and certificate file you saved to configure the IdP in MTS Link.

## Configure the IdP in MTS Link {#setup-sp}

1. Log in to MTS Link using an account with access to your organization's SSO settings.
1. Navigate to the **SSO settings** section in your MTS Link organization’s settings. If your organization is hosted on a dedicated subdomain, go to `https://<organization_subdomain>.mts-link.ru/business/sso-settings`. Otherwise, navigate to `https://my.mts-link.ru/business/sso-settings`.
1. Under **Protocol and IdP settings**, select the following values:

    * **Protocol**: **SAML**.
    * **SSO provider**: **Active Directory**. This option is used for setting up the integration with {{ org-full-name }}.

1. Fill in the fields using the values you saved when [creating the SAML application](#create-app):

    #|
    || **MTS Link field** | **Value from {{ org-full-name }}** ||
    || Identity Provider (IdP) Entity ID | {{ ui-key.yacloud_org.application.overview.saml_field_issuer }} ||
    || Sign-in page URL | {{ ui-key.yacloud_org.application.overview.saml_field_login }} ||
    || Sign-out page URL | {{ ui-key.yacloud_org.application.overview.saml_field_logout }} ||
    || Identity provider certificate | Full payload of the downloaded certificate file, including `-----BEGIN CERTIFICATE-----` and `-----END CERTIFICATE-----`.  ||
    |#

1. Save the settings. The **Enter this data into your SSO provider** section will show the MTS Link settings. Copy and save these values:

    * **Entity ID**
    * **URL ACS**
    * **URL SLS**

Make sure to copy the full values, including all URL parameters. You will need them in the next step.

## Set up your application in {{ org-full-name }} {#setup-idp}

### Specify the IdP settings {#setup-sp-settings}

{% list tabs group=instructions %}

- {{ cloud-center }} UI {#cloud-center}

    1. In [{{ org-full-name }}]({{ link-org-cloud-center }}), navigate to **{{ ui-key.yacloud_org.pages.apps }}** and select the `mts-link-saml` application.
    1. At the top right, click ![pencil](../../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.common.edit }}**.
    1. In the **{{ ui-key.yacloud_org.organization.apps.SamlAppEditForm.section-service-provider_83p1J }}** section, enter the values you copied from MTS Link:

        #|
        || **{{ org-full-name }} field** | **MTS Link value** ||
        || {{ ui-key.yacloud_org.organization.apps.SamlAppEditForm.field-sp-entity-id_snAsX }} | Entity ID ||
        || {{ ui-key.yacloud_org.organization.apps.SamlAppEditForm.field-acs-urls_eQcJr }} | URL ACS ||
        || {{ ui-key.yacloud_org.organization.apps.SamlAppEditForm.field-sp-logout-url_sLuRl }} | URL SLS ||
        |#

    1. In the **{{ ui-key.yacloud_org.organization.apps.SamlAppEditForm.field-signature-mode_ipXQ7 }}** field, select **{{ ui-key.yacloud_org.organization.apps.SamlAppEditForm.signature-mode-response-and-assertions_u2j6T }}**.

        {% note warning %}

        For integration with MTS Link, you must sign both the SAML response and its nested assertions. Make sure to use the **Assertions and Response** mode.

        {% endnote %}

    1. Leave the **{{ ui-key.yacloud_org.organization.apps.SamlAppEditForm.RequestSigningSection.field-request-signing }}** and **{{ ui-key.yacloud_org.organization.apps.SamlAppEditForm.EncryptResponseSection.field-encrypt-response }}** options disabled for this specific integration.
    1. Click **{{ ui-key.yacloud.common.save }}**.

{% endlist %}

### Configure user attributes {#setup-attributes}

MTS Link retrieves user data from [SAML attributes](../../../organization/concepts/applications/saml.md#saml-attributes). Configure them in your application:

{% list tabs group=instructions %}

- {{ cloud-center }} UI {#cloud-center}

    1. On the `mts-link-saml` application page, switch to the **{{ ui-key.yacloud_org.organization.apps.AppPageLayout.attributes_to71e }}** tab.
    1. Edit the attributes as follows:

        #|
        || **Attribute** | **Value** ||
        || `NameID` (required) | `SubjectClaims.preferred_username` ||
        || `fullname` | `SubjectClaims.name` ||
        || `emailAddress` | `SubjectClaims.email` ||
        || `firstName` | `SubjectClaims.given_name` ||
        || `secondName` | `SubjectClaims.family_name` ||
        |#

        To edit an existing attribute, click the attribute row, specify the name and value from the table, and click **{{ ui-key.yacloud.common.update }}**. Do not change the name of the required `NameID` attribute.

        To add a missing attribute, click **{{ ui-key.yacloud_org.organization.apps.AppPageLayout.action_add_attribute }}**, fill out the **{{ ui-key.yacloud_org.organization.apps.GroupAttributeFormDialog.field_attribute_name_rPYTn }}** and **{{ ui-key.yacloud_org.organization.apps.AttributeFormDialogNew.field_attribute_value_dgUAv }}** fields, and click **{{ ui-key.yacloud.common.add }}**.

{% endlist %}

Attribute names are case-sensitive. If the application already has the `emailaddress` attribute, rename it to `emailAddress`. Note that `secondName` must indicate the user's last name, not their middle name.

## Add users to the application {#add-users}

To allow users to log in to MTS Link, you must explicitly add them or their respective [groups](../../../organization/concepts/groups.md) to the SAML application.

{% include [saml-manage-users](../../../_includes/organization/saml-manage-users.md) %}

{% list tabs group=instructions %}

- {{ cloud-center }} UI {#cloud-center}

    1. On the `mts-link-saml` application page, navigate to the **{{ ui-key.yacloud_org.organization.apps.AppPageLayout.assignments_kKzJS }}** tab.
    1. Click ![person-plus](../../../_assets/console-icons/person-plus.svg) **{{ ui-key.yacloud_org.organization.apps.AppAssignmentsPage.action_add-assignments }}**.
    1. Select the users or groups. Add a test user for the testing step.
    1. Click **{{ ui-key.yacloud.common.add }}**.

{% endlist %}

## Verify your domain and enable SSO in MTS Link {#enable-sso}

1. Go back to the **SSO settings** section in MTS Link. On the page with the IdP settings, click **Next**.
1. In the **Specify email domain** section, enter your corporate user email domain and click **Add**.
1. Verify the domain by following the MTS Link instructions. Make sure the domain status has changed to **Verified**.
1. Enable the **Use SSO for account login** option.

    When an employee logs in via SSO for the very first time, MTS Link will automatically create their profile, add them to your organization, and assign them to your company's active service plan

1. Optionally, enable additional restrictions:

    * **Register users with verified domains of my organization only via SSO**: Ensures that users with these domains can only register via single sign-on.
    * **Use SSO to restrict access to courses and webinars for all organization accounts**: Enforces SSO access to all your organization’s courses and webinars.

    {% note tip %}

    Enable these optional restrictions only after [testing the SSO](#validate) with your test user so that configuration errors do not disrupt your team’s work.

    {% endnote %}

## Test single sign-on {#validate}

1. In your browser, go to the MTS Link login page at `https://my.mts-link.ru/` or to your organization's subdomain page. If already logged in to MTS Link, sign out of your account.
1. Enter the email address of the test user account with the verified domain.
1. Check that MTS Link redirects you to the {{ org-full-name }} authentication page.
1. Log in using the test user account you added to the SAML app.
1. Confirm that after authentication, you are redirected back to MTS Link and have access to an account within your organization. Check that the first name, last name, and email address are correct.

If SSO fails, double-check that:

* Your email domain is verified in MTS Link, and SSO is enabled.
* The user or the user’s group is added to the SAML app.
* Service provider and IdP settings were copied correctly, and the certificate matches the application.
* The **Assertions and Response** mode is used.
* All attribute names and values match the [table](#setup-attributes) values, and the user's profile specifies an email address.

#### Useful links {#see-also}

* [{#T}](../../../organization/concepts/applications/saml.md)
* [{#T}](../../../organization/operations/applications/saml-update.md)
* [Azure AD SSO setup guide on the MTS Link website](https://help.mts-link.ru/article/19520)

[*organization]: {% include [organization-definition](../../../_popups/identity-hub/organization-definition.md) %}
