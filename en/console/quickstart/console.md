---
title: Getting started with {{ console-full-name }}
description: Follow this guide to set up the management console.
alternate:
  - href: en/console/quickstart/console.md
    type: text/markdown
    title: Markdown version
---

# Getting started with {{ console-full-name }}

{{ console-name }} is a UI you can use to manage your cloud, folder, and service resources, set up notifications, and contact support.

For using {{ yandex-cloud }} services, you need a [cloud](../../resource-manager/concepts/resources-hierarchy.md#cloud).

To get started with the management console:

1. Create a [Yandex ID]({{ link-yandex }}/support/passport/authorization/registration.html) account.

1. Log in to the [management console]({{ link-console-main }}):

   1. In the window that opens, in the **{{ ui-key.yacloud.page.welcome.field_organization }}** field, select the [organization](../../organization/concepts/organization.md) in which the cloud will be created, or create a new one.
   1. In the **{{ ui-key.yacloud.page.welcome.field_cloud-name }}** field, enter the cloud name, e.g., `cloud-<Yandex_ID>`.
      
      If you create an organization along with the cloud, their names will partially coincide, e.g., `organization-<Yandex_ID>` and `cloud-<Yandex_ID>`.

   1. Click **{{ ui-key.yacloud.containers.WelcomeApp.button_open-console_cdPPo }}**.

   When you first log in to the management console, the following are automatically created in the cloud: the `default` [folder](../../resource-manager/concepts/resources-hierarchy.md#folder), the `default` [network](../../vpc/concepts/network.md#network) with  subnets in several [availability zones](../../overview/concepts/geo-scope.md), and a `Default` [security group](../../vpc/concepts/security-groups.md#default-security-group).

1. To view the account info, click **Account** in the bottom-left corner.
1. [Create a billing account](../../billing/operations/create-new-account.md) and [link](../../billing/operations/pin-cloud.md) the `cloud-<Yandex_ID>` to it.


1. Create your first resource, e.g., a [Linux VM](../../compute/quickstart/quick-create-linux.md).


## Management console UI {#interface}

![console-main-page](../../_assets/console/console-main-page.png)

1. Navigating {{ yandex-cloud }} services and searching though cloud resources.
1. Main pages for your selected service.
1. Additional management console features and settings:

   * ![ai-assistant](../../_assets/console/ai-assistant.svg) [**AI assistant**](../operations/ai-assistant.md): Your smart assistant for managing {{ yandex-cloud }} resources. It is able and willing to help you with:
     
     * Get advice on working with cloud services and resources.
     * Analyze your folder infrastructure and get optimization tips.
     * Create and delete resources based on plain-text instructions.
     * Deploy infrastructure from a description.

   
   * ![Cloud Shell](../../_assets/console-icons/cloud-shell.svg) [**{{ cloud-shell-name }}**](cloud-shell.md): Your environment with the main tools you need to manage {{ yandex-cloud }} resources. It is available directly in your browser without any additional setup or authentication. With {{ cloud-shell-name }}, you can:

      * Run commands to manage all cloud resources using the [{{ yandex-cloud }} CLI](../../cli/quickstart.md) and [Yandex Cloud Toolbox](/marketplace/products/yc/toolbox).
      * Install the apps you need using `apt`.
      * Create and run job automation scripts in `Node.js`, `Python`, or `Go`.

      For more on {{ cloud-shell-name }}, see [{#T}](../operations/cloud-shell-options.md).


   * ![star](../../_assets/console-icons/star.svg) **Favorites**: Quick access to most-used resources.
   * ![bell](../../_assets/console-icons/bell.svg) **Notifications**: User notification center:
     
     * System notifications
     * Technical support replies
     * Operation statuses
     * Announcements
   
   * ![circle-question](../../_assets/console-icons/circle-question.svg) **Help center**: Get help with {{ yandex-cloud }} services:
     
     * Help docs
     * Release notes
     * Support
   
   * ![gear](../../_assets/console-icons/gear.svg) **Settings**: Customize your management console [settings](../operations/update.md).
   * **Account**: Authentication management: switch between user accounts and organizations.

1. Navigating through available clouds and folders.
   To view all available spaces, click ![side-content-left](../../_assets/console-icons/layout-side-content-left.svg) or ![chevron-down](../../_assets/console-icons/chevron-down.svg).
1. [{{ billing-name }}](../../billing/index.yaml) widget. Use it to view information about your billing account and costs, [top up your account](../../billing/operations/pay-the-bill.md) and [activate promo codes](../../billing/operations/activate-promocode.md).
To access the widget, you need a [role](../../billing/security/index.md#billing-accounts-viewer) with permissions to view the billing account data.
1. Viewing the latest news and event announcements.
1. Managing dashboard widget layout and visibility.
1. Main sections of your dashboard:

   * **{{ ui-key.yacloud.dashboard.label_quotas_gAtoT }}**: Organizational constraints you can change by contacting support.
   * **{{ ui-key.yacloud.dashboard.label_access_2bch9 }}**: Set up access permissions for your cloud and folder.
   * **{{ ui-key.yacloud.dashboard.label_notifications_uWDue }}**: Manage cloud user subscriptions for technical notifications from the services.
   * **{{ ui-key.yacloud.dashboard.DashboardPage.QuickActions.label_marketplace_1sDGx }}**: Navigation to [{{ marketplace-full-name }}]({{ link-cloud-marketplace }}).

1. Searching for the right service.
1. Resources available in the selected folder.

## What's next {#whats-next}

1. Check out the list of all [{{ yandex-cloud }} services](../../overview/concepts/services.md).

1. If you need to set up Single Sign-On (SSO) for corporate accounts, add a federation to [{{ org-full-name }}](../../organization/concepts/add-federation.md).

1. [Add](../../organization/operations/add-account.md) users to your [organization](../../overview/roles-and-resources.md) and [grant](../../iam/operations/roles/grant.md) them access to {{ yandex-cloud }} resources.
