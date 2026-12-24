---
title: Configuring synchronization with {{ microsoft-idp.ad-full }} in {{ org-full-name }}
description: 'Configure synchronization of users and groups between {{ microsoft-idp.ad-short }} and {{ org-full-name }}: get your organization and domain controller ready, then configure and run the synchronization agent.'
alternate:
  - href: en/organization/operations/sync-external/sync-ad.md
    type: text/markdown
    title: Markdown version
---

# Syncing users and groups with {{ microsoft-idp.ad-full }}


If your company uses [{{ microsoft-idp.ad-full }}](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview) to manage users and you want to grant them access to {{ yandex-cloud }}, you do not need to create their accounts manually. Instead, you can [sync](../../concepts/sync-external/ad-sync.md) users and groups from your {{ microsoft-idp.ad-short }} directory with {{ org-full-name }}.

## Get {{ org-full-name }} ready for synchronization {#prepare-org}

1. Navigate to the [management console]({{ link-console-main }}) and log in to {{ yandex-cloud }} or create a new account.
1. On the **[{{ ui-key.yacloud.component.navigation-menu.label_billing }}]({{ link-console-billing }})** page, make sure you have a [billing account](../../../billing/concepts/billing-account.md) with the `ACTIVE` or `TRIAL_ACTIVE` [status](../../../billing/concepts/billing-account-statuses.md). If you do not have a billing account, [create one](../../../billing/quickstart/index.md) and [link](../../../billing/operations/pin-cloud.md) a [cloud](../../../resource-manager/concepts/resources-hierarchy.md#cloud) to it.
1. [Create](../user-pools/create-userpool.md) a user pool in {{ org-full-name }} and [associate](../user-pools/add-domain.md#userpool) with it a [domain](../../concepts/domains.md) identical to the one used in the {{ microsoft-idp.ad-short }} [domain controller](https://en.wikipedia.org/wiki/Domain_controller_(Windows)).

    Associating a custom domain with a [user pool](../../concepts/user-pools.md) is optional. You can choose to associate another domain or the default one instead. In this case, you will have to set up domain replacement in the `replacement_domain` setting when configuring the [synchronization agent](../../concepts/sync-external/ad-sync.md#sync-agent). For more information, see [Agent configuration parameters](#config-sync-settings).
1. [Create](../../../iam/operations/sa/create.md) a service account and [assign](../../../iam/operations/sa/assign-role-for-sa.md#binding-role-organization) to it the following roles for the [organization](../../concepts/organization.md) the user pool is in:

    {% include [ad-sync-sa-roles](../../../_includes/organization/external-sync/ad-sync-sa-roles.md) %}
1. Optionally, [create](../../../iam/operations/authentication/manage-authorized-keys.md#create-authorized-key) and save an [authorized key](../../../iam/concepts/authorization/key.md) for your [service account](../../../iam/concepts/users/service-accounts.md).

    {% include [ad-sync-iam-via-metadata-warning](../../../_includes/organization/external-sync/ad-sync-iam-via-metadata-warning.md) %}

## Prepare your {{ microsoft-idp.ad-short }} domain controller {#dc-setup}

For the synchronization agent to work correctly on the {{ microsoft-idp.ad-short }} side, do the following:

{% include [ad-sync-presetup-ad](../../../_includes/organization/external-sync/ad-sync-presetup-ad.md) %}

## Enable password writeback (optionally) {#enable-password-writeback}

If you are going to use [password writeback](../../concepts/sync-external/ad-sync.md#password-writeback) from {{ org-full-name }} to {{ microsoft-idp.ad-short }}, enable it for the user pool in {{ org-full-name }}.

{% include [pw-writeback-preview-notice](../../../_includes/organization/external-sync/pw-writeback-preview-notice.md) %}

{% include [cli-install](../../../_includes/cli-install.md) %}

{% include [default-catalogue](../../../_includes/default-catalogue.md) %}

1. See the description of the CLI command for creating synchronization settings:

    ```bash
    yc organization-manager idp synchronization-settings create --help
    ```

1. Create synchronization settings with enabled password writeback:

    ```bash
    yc organization-manager idp synchronization-settings create \
      --subject-container-id <user_pool_ID> \
      --filter "domain=<domain_in_Active_Directory>" \
      --enable-password-writeback
    ```

    Where:

    * `--subject-container-id`: ID of the [user pool](../../concepts/user-pools.md) to create the synchronization settings for.
    * `--filter`: {{ microsoft-idp.ad-short }} domain you need to synchronize. Specify the same domain as in the `sync_settings.filter.domain` setting in the agent configuration.
    * `--enable-password-writeback`: Enables password writeback for the user pool.

When [configuring the agent](#setup-agent), specify the `enable_password_writeback: true` settings in its configuration as well.

## Configure and start the synchronization agent {#setup-agent}

{% include [ext-sync-agent-setup-instr-intro](../../../_includes/organization/external-sync/ext-sync-agent-setup-instr-intro.md) %}

* To access the {{ yandex-cloud }} API:

    * `443`: For [HTTPS](https://en.wikipedia.org/wiki/HTTPS).

* To access the {{ microsoft-idp.ad-short }} domain controller:

    {% include [ad-sync-ports](../../../_includes/organization/external-sync/ad-sync-ports.md) %}

{% include [ad-sync-kerberos-components-installation-info](../../../_includes/organization/external-sync/ad-sync-kerberos-components-installation-info.md) %}

To start syncing users and groups:

{% list tabs group=operating_system %}

- Linux {#linux}

  In the Linux terminal:

  1. {% include [agent-linux-installation-part-1](../../../_includes/organization/external-sync/agent-linux-installation-part-1.md) %}
  1. {% include [agent-linux-installation-part-2](../../../_includes/organization/external-sync/agent-linux-installation-part-2.md) %}
  1. {% include [agent-linux-installation-part-3](../../../_includes/organization/external-sync/agent-linux-installation-part-3.md) %}
  1. {% include [agent-ad-installation-part-4](../../../_includes/organization/external-sync/agent-ad-installation-part-4.md) %}

      {% list tabs group=authentication_linux %}

      - With username and password {#password_linux}

        {% include [ad-sync-yaml-config](../../../_includes/organization/external-sync/ad-sync-yaml-config.md) %}

        For a description of the fields, see [Agent configuration parameters](#agent-config).

      - Via Kerberos {#kerberos_linux}

        {% include [ad-sync-yaml-config-kerberos](../../../_includes/organization/external-sync/ad-sync-yaml-config-kerberos.md) %}

        For a description of the fields, see [Agent configuration parameters](#agent-config).

      {% endlist %}

  1. Run the {{ ad-sync-agent }} to start syncing:

      ```bash
      sudo systemctl start yc-identityhub-sync-agent
      ```
  1. To make sure syncing is in progress, look up the agent's log file. Here is an example:

      ```bash
      sudo cat /etc/yc-identityhub-sync-agent/identity_hub.log
      ```

      {% include [check-sync-results-in-ui](../../../_includes/organization/external-sync/check-sync-results-in-ui.md) %}

  1. To stop syncing, stop the synchronization agent's process:

      ```bash
      sudo systemctl stop yc-identityhub-sync-agent
      ```

      This will stop user and group syncing.

- Windows {#windows}

  In the PowerShell terminal:

  1. {% include [agent-win-installation-part-1](../../../_includes/organization/external-sync/agent-win-installation-part-1.md) %}
  1. {% include [agent-win-installation-part-2](../../../_includes/organization/external-sync/agent-win-installation-part-2.md) %}
  1. {% include [agent-win-installation-part-3](../../../_includes/organization/external-sync/agent-win-installation-part-3.md) %}
  1. {% include [agent-ad-installation-part-4](../../../_includes/organization/external-sync/agent-ad-installation-part-4.md) %}

      {% list tabs group=authentication_windows %}

      - As a gMSA account {#gmsa-windows}

        {% include [ad-sync-yaml-config-gmsa](../../../_includes/organization/external-sync/ad-sync-yaml-config-gmsa.md) %}

        For a description of the fields, see [Agent configuration parameters](#agent-config).

      - With username and password {#password_windows}

        {% include [ad-sync-yaml-config](../../../_includes/organization/external-sync/ad-sync-yaml-config.md) %}

        For a description of the fields, see [Agent configuration parameters](#agent-config).

      - Via Kerberos {#kerberos_windows}

        {% include [ad-sync-yaml-config-kerberos](../../../_includes/organization/external-sync/ad-sync-yaml-config-kerberos.md) %}

        For a description of the fields, see [Agent configuration parameters](#agent-config).

      {% endlist %}

  1. Start the synchronization agent's service:

      ```powershell
      Start-Service yc-identityhub-sync-agent
      ```

      {% include [runas-gmsa-account-notice](../../../_includes/organization/external-sync/runas-gmsa-account-notice.md) %}

  1. To make sure syncing is in progress, look up the agent's log file. For example:

      ```bash
      cat C:\ProgramData\YcIdentityHubSyncAgent\identity_hub.log
      ```

      {% include [check-sync-results-in-ui](../../../_includes/organization/external-sync/check-sync-results-in-ui.md) %}

  1. To stop the syncing process, stop the service you created:

      ```powershell
      Stop-Service yc-identityhub-sync-agent
      ```

      This will stop user and group syncing.

{% endlist %}

## Test the agent configuration changes {#dry-run}

You can test {{ ad-sync-agent }} through the dry-run mode. Use this mode to try out the changes you make to the agent's configuration before applying them.

{% include [dry-run-instruction](../../../_includes/organization/external-sync/dry-run-instruction.md) %}

{% note info %}

{% include [ad-sync-account-expires-solution](../../../_includes/organization/external-sync/ad-sync-account-expires-solution.md) %}

{% endnote %}

## Agent configuration parameters {#agent-config}

In the `config.yaml` file, specify the connection and synchronization settings.

For a {{ microsoft-idp.ad-short }} connection, select the `drsr` and `ldap` settings matching your authentication method:

* With username and password: Specify domain user credentials.
* Via Kerberos: Fill out the `kerberos` section as well.
* As a gMSA account: Use the `use_windows_identity: true` setting for `drsr` or `ldap`. This feature is only available in Windows.

The settings are grouped by purpose:

* Connecting to {{ yandex-cloud }}:

    * [userpool_id](#config-userpool-id)
    * [cloud_credentials_file_path](#config-cloud-credentials-file-path)
    * [use_metadata_service](#config-use-metadata-service)

* Agent files:

    * [working_directory](#config-working-directory)
    * [check_config_permissions](#config-check-config-permissions)

* {{ microsoft-idp.ad-short }} connection:

    * [drsr](#config-drsr)
    * [ldap](#config-ldap)
    * [kerberos](#config-kerberos)

* Synchronization:

    * [sync_settings](#config-sync-settings)
    * [enable_password_writeback](#config-enable-password-writeback)
    * [dry_run](#config-dry-run)

* Logs:

    * [logger](#config-logger)

{% include [config-legend-userpool-id](../../../_includes/organization/external-sync/config-legend-userpool-id.md) %}

{% include [config-legend-working-directory](../../../_includes/organization/external-sync/config-legend-working-directory.md) %}

{% include [config-legend-check-config-permissions](../../../_includes/organization/external-sync/config-legend-check-config-permissions.md) %}

{% include [config-legend-cred-file-path](../../../_includes/organization/external-sync/config-legend-cred-file-path.md) %}

{% include [config-legend-use-metadata-service](../../../_includes/organization/external-sync/config-legend-use-metadata-service.md) %}

{% include [config-legend-enable-pw-wb-ad](../../../_includes/organization/external-sync/config-legend-enable-pw-wb-ad.md) %}

{% include [config-legend-dry-run](../../../_includes/organization/external-sync/config-legend-dry-run.md) %}

{% include [config-legend-drsr](../../../_includes/organization/external-sync/config-legend-drsr.md) %}

{% include [config-legend-ldap-ad](../../../_includes/organization/external-sync/config-legend-ldap-ad.md) %}

{% include [config-legend-kerberos-ad](../../../_includes/organization/external-sync/config-legend-kerberos-ad.md) %}

{% include [config-legend-logger](../../../_includes/organization/external-sync/config-legend-logger.md) %}

{% include [config-legend-sync-settings-ad](../../../_includes/organization/external-sync/config-legend-sync-settings-ad.md) %}

#### Useful links {#see-also}

* [{#T}](../../concepts/sync-external/index.md)
* [{#T}](../../concepts/sync-external/ad-sync.md)
* [{#T}](./sync-ldap.md)

[*gmsa_account]: {% include notitle [get-folder-id](../../../_popups/identity-hub/gmsa.md) %}
