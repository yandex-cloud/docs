---
title: Creating an OIDC application in {{ org-full-name }} for integration with Selectel
description: How to set up {{ org-full-name }} integration with Selectel to implement SSO for organization users through OpenID Connect.
---

# Creating an OIDC application in {{ org-full-name }} for integration with Selectel


To enable your [organization](../../../organization/concepts/organization.md) users to authenticate in Selectel through OpenID Connect (OIDC), create an [OIDC application](../../../organization/concepts/applications/oidc.md) in {{ org-full-name }} and set up Selectel integration.

{% include [oidc-app-admin-role](../../../_includes/organization/oidc-app-admin-role.md) %}

To enable single sign-on in Selectel:

1. [Create an app](#create-app).
1. [Set up the integration](#setup-integration).
1. [Test SSO](#validate).

## Create an app {#create-app}

{% list tabs group=instructions %}

- {{ cloud-center }} UI {#cloud-center}

  1. Log in to [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. In the left-hand panel, select ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}**.
  1. Click ![circles-3-plus](../../../_assets/console-icons/circles-3-plus.svg) **{{ ui-key.yacloud_org.action.applications.components.create-app }}** and do the following in the window that opens:
      1. Select the **{{ ui-key.yacloud_org.organization.apps.AppCreateForm.oauth-title_uUs4x }}** single sign-on method.
      1. {% include [org-oidc-app-select-web-type-step](../../../_tutorials/_tutorials_includes/org-oidc-app-select-web-type-step.md) %}
      1. In the **{{ ui-key.yacloud_org.organization.apps.AppCreateForm.field-name_1VbM1 }}** field, enter the application name: `selectel-oidc`.
      1. In the **{{ ui-key.yacloud_org.organization.apps.AppCreateForm.field-folder_rANM4 }}** field, select the folder where you want to create an OAuth client for your app.
      1. Optionally, in the **{{ ui-key.yacloud_org.organization.apps.AppCreateForm.field-description_kzkNB }}** field, enter a description for the new app.
      1. Click **{{ ui-key.yacloud_org.organization.apps.AppCreateForm.create-app-submit_myxPn }}**.

{% endlist %}

## Set up the integration {#setup-integration}

### Get the application’s credentials {#get-credentials}

{% list tabs group=instructions %}

- {{ cloud-center }} UI {#cloud-center}

  1. Open the OIDC app you created.
  1. Under **{{ ui-key.yacloud_org.organization.apps.AppPageLayout.overview_b5LJQ }}** on the **{{ ui-key.yacloud_org.application.overview.idp_section_title }}** tab, expand the **{{ ui-key.yacloud_org.application.overview.idp_section_closed_text }}** section and copy the **{{ ui-key.yacloud_org.application.overview.oauth_field_client_id }}** value.
  1. {% include [oidc-generate-secret](../../../_includes/organization/oidc-generate-secret.md) %}

{% endlist %}

### Create a federation in Selectel {#setup-sp}

{% note info %}

To create a federation in Selectel, you must be an [account owner](https://docs.selectel.ru/access-control/user-types/#account-owner) or have the [`iam.admin`](https://docs.selectel.ru/access-control/role-reference/#iam-admin) role.

{% endnote %}

To set up a federation:

1. Log in to the [Selectel control panel](https://my.selectel.ru/iam/federations).
1. In the top menu, select **IAM** and go to **Federations**.
1. Click **Add federation** and select **OpenID Connect (OIDC)**.
1. Under **Federation settings**:
    1. In the **Name** field, enter a name for the federation, such as `identity-hub-oidc`.
    1. Optionally, in the **Description** field, specify the federation description.
    1. Under **Session lifetime**, specify how long an authentication session will last or leave the default value (24 hours).
1. Under **IDP settings**, specify the integration settings:

    * **IdP Issuer**: `https://{{ auth-main-host }}`.
    * **Client ID**: **{{ ui-key.yacloud_org.application.overview.oauth_field_client_id }}** field value you copied at the previous step.
    * **Client Secret**: App secret you saved at the previous step.
    * **Auth URL**: `https://{{ auth-main-host }}/oauth/authorize`.
    * **Token URL**: `https://{{ auth-main-host }}/oauth/token`.
    * **JWKS URI**: `https://{{ auth-main-host }}/oauth/jwks/keys`.

1. Disable **Autocreate users**, if enabled.
1. Click **Create federation**.
1. On the federation page, copy its **ID**.

### Set up your application in {{ org-full-name }} {#setup-idp}

{% list tabs group=instructions %}

- {{ cloud-center }} UI {#cloud-center}

  1. Go back to [{{ org-full-name }}]({{ link-org-cloud-center }}), select **{{ ui-key.yacloud_org.pages.apps }}**, and open `selectel-oidc`.
  1. At the top right, click ![pencil](../../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.common.edit }}** and in the window that opens:
      1. In the **{{ ui-key.yacloud_org.application.overview.oauth_field_redirect_uri }}** field, enter this address:

          ```text
          https://api.selectel.ru/v1/auth/federations/oidc/<federation_ID>/callback
          ```

          Where `<federation_ID>` is the ID of the federation you created in Selectel at the previous step.
      1. Under **{{ ui-key.yacloud_org.application.overview.oauth_security_section_title }}** in **{{ ui-key.yacloud_org.application.overview.oauth_field_authentication_methods }}**, leave both secret transmission methods active: `{{ ui-key.yacloud_org.application.overview.oauth_field_auth_method_client_secret_basic }}` and `{{ ui-key.yacloud_org.application.overview.oauth_field_auth_method_client_secret_post }}`.
      1. Under **{{ ui-key.yacloud_org.application.overview.oauth_security_section_title }}**, disable **{{ ui-key.yacloud_org.organization.apps.AppEditPage.field-require-pkce_9rAab }}**.

          {% note alert %}

          For integration with Selectel, {{ org-full-name }} must not require the [PKCE](../../../organization/concepts/applications/oidc.md#pkce) security extension during data exchange.

          {% endnote %}

      1. Under **{{ ui-key.yacloud_org.organization.apps.OauthAppEditForm.field-scopes_hEuar }}**, select `openid`, `email`, and `profile`.
      1. Click **{{ ui-key.yacloud.common.save }}**.

{% endlist %}

### Add users {#add-users}

Add users to the {{ org-full-name }} OIDC app and the Selectel federation.

{% note info %}

To manage users and groups added to an OIDC application, you need to have the `organization-manager.oauthApplications.userAdmin` [role](../../../organization/security/index.md#organization-manager-oauthApplications-userAdmin) or higher.

{% endnote %}

#### Add users to the OIDC application {#add-users-idp}

{% include [auth-policy-applications-tip](../../../_includes/organization/auth-policy-applications-tip.md) %}

To add users:

{% list tabs group=instructions %}

- {{ cloud-center }} UI {#cloud-center}

  1. Open `selectel-oidc` in [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. Navigate to the **{{ ui-key.yacloud_org.organization.apps.AppPageLayout.assignments_kKzJS }}** tab.
  1. Click ![person-plus](../../../_assets/console-icons/person-plus.svg) **{{ ui-key.yacloud_org.organization.apps.AppAssignmentsPage.action_add-assignments }}**.
  1. In the window that opens, select the user or [user group](../../../organization/concepts/groups.md).
  1. Click **{{ ui-key.yacloud.common.add }}**.

{% endlist %}

#### Add users to Selectel {#add-users-sp}

To add a user to a Selectel federation:

1. Get the [user ID](../../../organization/operations/users-get.md) in {{ org-full-name }}.
1. Navigate to the [Selectel control panel](https://my.selectel.ru/iam/users), select **IAM** in the top menu and go to **Control panel users**.
1. Click **Add new control panel user**.
1. Under **User data**:
    1. In the **Login method** field, select **Federation (<federation_name>)**.
    1. Under **External ID**, specify the user ID you got at step 1.
    1. Under **Email**, specify the user email.
1. Under **Access settings**, select the access scope and assign the required [permissions](https://docs.selectel.ru/access-control/permissions/) to the user.
1. Click **Add user**.

## Test SSO {#validate}

To verify the integration, log in to Selectel as a user assigned to the OIDC application:

1. Open the [Selectel login page](https://my.selectel.ru/login/).
1. If already logged in to Selectel, sign out of your account.
1. Click **Sign in with SSO**.
1. Enter the ID of the Selectel federation you created and click **Sign in with SSO**.
1. On the {{ yandex-cloud }} authentication page, login to your user account. The user must be directly assigned to the OIDC application or belong to a group assigned to the application.
1. If Selectel prompts you for your full name on first login, enter it and click **Sign in with SSO**.
1. Make sure you are logged in to Selectel.
