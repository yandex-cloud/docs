---
title: Syncing users and groups with {{ microsoft-idp.ad-full }}
description: Learn how user and group synchronization works between a {{ org-full-name }} pool and {{ microsoft-idp.ad-full }}.
alternate:
  - href: en/organization/concepts/sync-external/ad-sync.md
    type: text/markdown
    title: Markdown version
---

# Syncing users and groups with {{ microsoft-idp.ad-full }}


If your company uses [{{ microsoft-idp.ad-full }}](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview) to manage users and you want to grant them access to {{ yandex-cloud }}, you do not need to create their accounts manually. Instead, you can [sync](../../operations/sync-external/sync-ad.md) users and groups from your {{ microsoft-idp.ad-short }} directory with {{ org-full-name }}.

User and group synchronization is performed by the [{{ ad-sync-agent }}](#sync-agent), which can be run on any [Linux](https://en.wikipedia.org/wiki/Linux) or [Windows](https://en.wikipedia.org/wiki/Microsoft_Windows) server.


## How synchronization works {sync-flow-chart}

{% include [sync-agent](../../../_mermaid/other/identity-hub/sync-agent.md) %}

On the server the synchronization agent is [running](../../operations/sync-external/sync-ad.md) on, the following network ports must be open for incoming and outgoing traffic:

* To access the {{ yandex-cloud }} API:

    * `443 (TCP)`: For [HTTPS](https://en.wikipedia.org/wiki/HTTPS).

* To access the {{ microsoft-idp.ad-short }} domain controller:

    {% include [ad-sync-ports](../../../_includes/organization/external-sync/ad-sync-ports.md) %}

## Synchronization objects {#sync-objects}

The {{ ad-sync-agent }} syncs the following objects with the {{ microsoft-idp.ad-short }} directory:

* **Users**.
* **User attributes**.

    User attribute mapping table:

    Attribute name </br>in agent configuration | Attribute name in {{ microsoft-idp.ad-short }} </br>(default) | Attribute name </br>in {{ org-full-name }}
    --- | --- | ---
    `FullName` | `displayName` | `full_name`
    `GivenName` | `givenName` | `given_name`
    `FamilyName` | `sn` | `family_name`
    `Email` | `mail` | `email`
    `PhoneNumber` | `telephoneNumber` | `phone_number`
    `Username` | `userPrincipalName` | `username`
    `EmployeeId` | `employeeID` | `employee_id`
    `Department` | `department` | `department`
    `JobTitle` | `title` | `job_title`
    `CompanyName` | `company` | `company_name`
    N/A | `ObjectGUID` | `external_id`

    In the `user_attribute_mapping` agent configuration setting, you can map user attribute names different from the {{ microsoft-idp.ad-short }} default ones or disable synchronization of individual attributes.
* **User groups**.
* **User group attributes**.

    User group attribute mapping table:

    Attribute name </br>in agent configuration | Attribute name in {{ microsoft-idp.ad-short }} </br>(default) | Attribute name </br>in {{ org-full-name }}
    --- | --- | ---
    `Name` | `name` | `name`
    `Description` | `description` | `description`
    N/A | `ObjectGUID` | `external_id`

    In the `group_attribute_mapping` agent configuration setting, you can map user group attribute names different from the {{ microsoft-idp.ad-short }} default ones or disable synchronization of individual attributes.
* **User memberships in groups**.
* **[User password hashes](https://en.wikipedia.org/wiki/Hash_function)**.

    {{ microsoft-idp.ad-short }} stores user passwords as hashes, not plain text. {{ yandex-cloud }} collects the user password hash from the {{ microsoft-idp.ad-short }} directory and generates its own one based on it using the modern hack-proof [Argon2](https://en.wikipedia.org/wiki/Argon2) algorithm.

    {% note alert %}

    {{ yandex-cloud }} does not store user passwords as plain text in its databases.

    {% endnote %}

## Password writeback in {{ microsoft-idp.ad-short }} {#password-writeback}

{% include [pw-writeback-preview-notice](../../../_includes/organization/external-sync/pw-writeback-preview-notice.md) %}

The sync agent can perform user _password writeback_ in {{ microsoft-idp.ad-short }}. Password writeback updates a user's password in {{ microsoft-idp.ad-short }} once edited in {{ org-full-name }} in the following cases:

* User who is configured to sync with {{ microsoft-idp.ad-short }} [edited their password](../../../organization/operations/manage-account.md#edit-password) in {{ org-full-name }}.
* Organization administrator [reset the password](../../../organization/operations/user-pools/reset-user-password.md#reset) for a user configured to sync with {{ microsoft-idp.ad-short }}.
* User who is configured to sync with {{ microsoft-idp.ad-short }} set a new password in {{ org-full-name }} after that user's password was reset by an administrator.

Password writeback proceeds in the following order:

1. A user or administrator initiate a change in the user's password in {{ org-full-name }}.
1. The sync agent attempts to update this user's password in {{ microsoft-idp.ad-short }}.

    An attempt to change the password in {{ microsoft-idp.ad-short }} may fail. For example, the new password may violate the requirements set in {{ microsoft-idp.ad-short }} security policies.
1. If the attempt to change the password in {{ microsoft-idp.ad-short }} is successful, the user's password changes accordingly in {{ org-full-name }}.
1. If the attempt to change the password in {{ microsoft-idp.ad-short }} fails, the user's password in {{ org-full-name }} also remains unchanged.

For password writeback to work, the {{ microsoft-idp.ad-short }} account on whose behalf the agent performs synchronization must also have the `Change Password`, `Reset Password`, and `Write pwdLastSet` permissions. Grant these permissions for the entire domain or for those organization units (OUs) that match the `sync_settings.filter` filters selected in the agent configuration.

To enable password writeback, [define the synchronization settings](../../operations/sync-external/sync-ad.md#enable-password-writeback) and set `enable_password_writeback: true` in the agent configuration.

## Setting up synchronization {#sync-setup}

To implement {{ org-full-name }} user and group synchronization with {{ microsoft-idp.ad-short }}, you need to do the presetting both on the [domain controller](https://en.wikipedia.org/wiki/Domain_controller_(Windows)) side with {{ microsoft-idp.ad-short }} services deployed and on the {{ yandex-cloud }} side.

{% include [ad-sync-kerberos-components-installation-info](../../../_includes/organization/external-sync/ad-sync-kerberos-components-installation-info.md) %}

### {{ microsoft-idp.ad-short }} domain controller side setup {#dc-setup}

For the synchronization agent to work correctly on the {{ microsoft-idp.ad-short }} side, do the following:

{% include [ad-sync-presetup-ad](../../../_includes/organization/external-sync/ad-sync-presetup-ad.md) %}

### {{ yandex-cloud }} side setup {#yc-setup}

{% include [concept-common-yc-setup-part](../../../_includes/organization/external-sync/concept-common-yc-setup-part.md) %}

## Synchronization agent {#sync-agent}

{{ ad-sync-agent }} reads user and user group data in the [selected](#agent-config). Organization Units (OU) in the {{ microsoft-idp.ad-short }} folder and syncs it with user and user group data in the {{ org-full-name }} [pool](../user-pools.md).

The synchronization agent installation script is available for the following operating systems:

* [Linux]({{ ad-sync-agent-linuxlink }})
* [Windows]({{ ad-sync-agent-windowslink }})

### {{ microsoft-idp.ad-short }}-side authentication {#agent-ad-auth}

On the {{ microsoft-idp.ad-short }} side, the synchronization agent gets user and group data as an account [created](#dc-setup) in the {{ microsoft-idp.ad-short }} domain. To get this data, the agent uses [LDAP](https://learn.microsoft.com/en-us/windows/win32/api/_ldap/) and [DRSR](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-drsr/). The requests go to the {{ microsoft-idp.ad-short }} domain controller address specified in the agent [configuration](#agent-config).

Regardless of the operating system of the server hosting the synchronization agent, the agent can be authenticated on the {{ microsoft-idp.ad-short }} side with the domain user's name and password or via [Kerberos](https://en.wikipedia.org/wiki/Kerberos_(protocol)) version 5.

In addition, if the agent runs on a Windows server, you can configure agent authentication on the {{ microsoft-idp.ad-short }} side using a [gMSA account](*gmsa_account).

{% note tip %}

A gMSA account is the preferred authentication method for {{ microsoft-idp.ad-short }} because it does not require saving the password in the agent's configuration file or Kerberos keys on the server.

{% endnote %}

### {{ yandex-cloud }}-side authentication {#agent-yc-auth}

{% include [concept-common-agent-yc-auth-part](../../../_includes/organization/external-sync/concept-common-agent-yc-auth-part.md) %}

### Synchronization process {#sync-process}

During the synchronization process, {{ ad-sync-agent }} can create, update, or delete users and user groups in {{ org-full-name }}. {{ org-full-name }} users and groups are synced with {{ microsoft-idp.ad-short }} users and groups in two stages: [primary synchronization](#full-sync) and [incremental synchronization](#incremental-sync).

During syncing, the user pool may be found to contain a user or user group with names identical to those of the user or user group that need to be synced. In which case, depending on [current settings](#agent-config), the agent will either overwrite the data from {{ microsoft-idp.ad-short }} for the existing {{ org-full-name }} user or group or return an error message.

#### Full (primary) synchronization {#full-sync}

When performing a full synchronization, the agent reads the data of all users, groups, and their attributes in the [selected](#agent-config) organization units in the {{ microsoft-idp.ad-short }} directory and creates the same users and groups with the same attributes in the {{ org-full-name }} user pool.

{% include [concept-common-full-sync-part](../../../_includes/organization/external-sync/concept-common-full-sync-part.md) %}

#### Incremental synchronization {#incremental-sync}

The running agent performs incremental synchronization continuously with the following frequency:

* _Syncing user passwords and states_: The agent tracks the lock/unlock status of users in the {{ microsoft-idp.ad-short }} domain and user password changes and transfers these updates to {{ org-full-name }} every few seconds. You cannot change the frequency for this synchronization type.
* _Syncing other values_: The agent tracks other changes in properties, attributes, and parameters of users and groups at an interval [specified](#agent-config) in the agent's configuration file.

#### Dry run {#dry-run}

{% include [concept-common-concept-common-dry-run-part-part](../../../_includes/organization/external-sync/concept-common-dry-run-part.md) %}

For more information on how to dry run the agent, see [{#T}](../../operations/sync-external/sync-ad.md#dry-run).

### Tracked changes {#tracked-changes}

During continuous synchronization, the agent tracks the following changes in {{ microsoft-idp.ad-short }} and transfers them to {{ org-full-name }}:

{% include [concept-common-tracked-changes-part](../../../_includes/organization/external-sync/concept-common-tracked-changes-part.md) %}

{% include [ad-sync-account-expires-solution](../../../_includes/organization/external-sync/ad-sync-account-expires-solution.md) %}

### Synchronization logging {#logging}

{% include [concept-common-logging-part](../../../_includes/organization/external-sync/concept-common-logging-part.md) %}

{% include [ad-sync-log-levels](../../../_includes/organization/external-sync/ad-sync-log-levels.md) %}

### Checking access permissions for authentication data files {#auth-data-security}

When started, the synchronization agent can check access permissions assigned to files that are used by the agent and contain sensitive data:

* The [agent configuration](#agent-config) file may contain the password for the user account the agent uses for {{ microsoft-idp.ad-short }}-side synchronization.
* The `keytab` file contains the encryption keys required to authenticate to {{ microsoft-idp.ad-short }} via Kerberos.
* The service account [authorized key](../../../iam/concepts/authorization/key.md) file contains the key for access to {{ yandex-cloud }}.

{% include [concept-common-auth-data-security-part](../../../_includes/organization/external-sync/concept-common-auth-data-security-part.md) %}

### Agent configuration {#agent-config}

The synchronization agent's configuration is defined in a [YAML](https://yaml.org/) file and depends on the [authentication method](#agent-ad-auth) on the {{ microsoft-idp.ad-short }} side.

For configuration examples, see the [sync setup guide](../../operations/sync-external/sync-ad.md#setup-agent), and for field descriptions, refer to [{#T}](../../operations/sync-external/sync-ad.md#agent-config).

#### Useful links {#see-also}

* [{#T}](../../operations/sync-external/sync-ad.md)
* [{#T}](./ldap-sync.md)

[*gmsa_account]: {% include notitle [get-folder-id](../../../_popups/identity-hub/gmsa.md) %}
