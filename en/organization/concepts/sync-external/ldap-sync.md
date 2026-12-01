---
title: Synchronizing users and groups with LDAP-compatible directory services
description: In this section, you will learn how user and group synchronization works between a user pool in {{ org-full-name }} and LDAP-compatible directories.
alternate:
  - href: en/organization/concepts/sync-external/ldap-sync.md
    type: text/markdown
    title: Markdown version
---

# Synchronizing users and groups with LDAP-compatible directory services


If your company uses an [LDAP](https://en.wikipedia.org/wiki/Lightweight_Directory_Access_Protocol)-compatible directory service for user management and you want to grant your users access to {{ yandex-cloud }}, you do not need to create accounts for them manually. Instead, you can [sync](../../operations/sync-external/sync-ldap.md) users and groups from your directory with {{ org-full-name }}.

User and group synchronization is performed by the [{{ ad-sync-agent }}](#sync-agent), which can be run on any [Linux](https://en.wikipedia.org/wiki/Linux) or [Windows](https://en.wikipedia.org/wiki/Microsoft_Windows) server.


## How synchronization works {sync-flow-chart}

{% include [sync-agent-ldap](../../../_mermaid/other/identity-hub/sync-agent-ldap.md) %}

On the server the synchronization agent is [running](../../operations/sync-external/sync-ldap.md) on, the following network ports must be open for incoming and outgoing traffic:

* To access the {{ yandex-cloud }} API:

    * `443 (TCP)`: For [HTTPS](https://en.wikipedia.org/wiki/HTTPS).

* To access the LDAP server:

    {% include [ldap-sync-ports](../../../_includes/organization/external-sync/ldap-sync-ports.md) %}

## Synchronization objects {#sync-objects}

The {{ ad-sync-agent }} agent synchronizes the following objects with an external LDAP directory:

* **Users**.
* **User attributes**.

    User attribute mapping table:

    #|
    || **Attribute name in the agent configuration** | **Attribute name in {{ org-full-name }}** |::{align="center"} **Attribute name in an external LDAP directory**&nbsp;^1^ | > | > ||
    || ^ | ^ |::{align="center"} `person`/`inetOrgPerson`/</br>`organizationalPerson` |::{align="center"} `posixAccount` |::{align="center"} `user`</br>([Samba](https://en.wikipedia.org/wiki/Samba_(software)) and [ALT Domain](https://www.basealt.ru/en)) ||
    || `FullName` | `full_name` | `displayName` | `cn` | `displayName` ||
    || `GivenName` | `given_name` | `givenName` | — | `givenName` ||
    || `FamilyName` | `family_name` | `sn` | — | `sn` ||
    || `Email` | `email` | `mail` | — | `mail` ||
    || `PhoneNumber` | `phone_number` | `telephoneNumber` | — | `telephoneNumber` ||
    || `Username` | `username` | `uid` | `uid` | `userPrincipalName` ||
    || `EmployeeId` | `employee_id` | `employeeNumber` | `uidNumber` | `employeeID` ||
    || `Department` | `department` | `departmentNumber` | — | `department` ||
    || `JobTitle` | `job_title` | `title` | — | `title` ||
    || `CompanyName` | `company_name` | `o` | — | `company` ||
    |#

    ^1^ The attribute names used in LDAP directories depend on the directory type and the `objectClass` in use.

    In the `user_attribute_mapping` [agent configuration](../../operations/sync-external/sync-ldap.md#config-sync-settings) setting, you can map user attribute names different from the default ones for external directories, or disable synchronization of individual attributes.

* **User groups**.
* **User group attributes**.

    User group attribute mapping table:

    #|
    || **Attribute name in the agent configuration** | **Attribute name in {{ org-full-name }}** |::{align="center"} **Attribute name in an external LDAP directory**&nbsp;^1^ | > | > ||
    || ^ | ^ |::{align="center"} `groupOfNames`/`groupOfUniqueNames` |::{align="center"} `posixGroup` |::{align="center"} `group`</br>([Samba](https://en.wikipedia.org/wiki/Samba_(software)) and [ALT Domain](https://www.basealt.ru/en)) ||
    || `Name` | `name` | `cn` | `cn` | `name` ||
    || `Description` | `description` | `description` | `description` | `description` ||
    |#

    ^1^ The attribute names used in LDAP directories depend on the directory type and the `objectClass` in use.

    In the `group_attribute_mapping` [agent configuration](../../operations/sync-external/sync-ldap.md#config-sync-settings) setting, you can map user group attribute names different from the default ones for external directories or disable synchronization of individual attributes.
* **User memberships in groups**.

    The membership attribute is determined based on the `objectClass` in use:

    Class | Attribute
    --- | ---
    `groupOfNames` | `member` (DN)
    `groupOfUniqueNames` | `uniqueMember` (DN)
    `posixGroup` | `memberUid` (user `uid`)
    `group` (Samba) | `member` (DN)

* **[User password hashes](https://en.wikipedia.org/wiki/Hash_function)**.

    As a rule, external directories store user passwords as hashes rather than plain text. {{ yandex-cloud }} collects the user password hash from an external directory and generates its own one based on it using the modern hack-proof [Argon2](https://en.wikipedia.org/wiki/Argon2) algorithm.

    {% note alert %}

    {{ yandex-cloud }} does not store user passwords as plain text in its databases.

    {% endnote %}

Verify the source attribute names you specify in the agent configuration when remapping them, and make sure they match the attribute names used in your LDAP directory. The LDAP server does not validate the values of the provided attributes specified in the `user_attribute_mapping.source` and `group_attribute_mapping.source` [configuration parameters](#agent-config) and accepts them as is.

## Password writeback to external directories {#password-writeback}

{% include [pw-writeback-preview-notice](../../../_includes/organization/external-sync/pw-writeback-preview-notice.md) %}

The sync agent can perform user _password writeback_. Password writeback updates a user's password in an external directory once edited in {{ org-full-name }} in the following cases:

* User who is configured to sync with an external directory [edited their password](../../../organization/operations/manage-account.md#edit-password) in {{ org-full-name }}.
* Organization administrator [reset the password](../../../organization/operations/user-pools/reset-user-password.md#reset) for a user configured to sync with an external directory.
* User who is configured to sync with an external directory set a new password in {{ org-full-name }} after that user's password was reset by an administrator.

Password writeback proceeds in the following order:

1. A user or administrator initiate a change in the user's password in {{ org-full-name }}.
1. The sync agent attempts to update this user's password in an external directory.

    An attempt to change the password in an external directory may fail: for example, if the new password does not meet the password requirements configured in the directory settings.
1. If the attempt to change the password in an external directory is successful, the user's password changes accordingly in {{ org-full-name }}.
1. If the attempt to change the password in an external directory fails, the user's password in {{ org-full-name }} also remains unchanged.

To enable password writeback, use `enable_password_writeback: true` and configure the `ldap.password_writeback` section in the [agent configuration](../../operations/sync-external/sync-ldap.md#agent-config).

{% include [ldap-sync-password-wb-second-account-warn](../../../_includes/organization/external-sync/ldap-sync-password-wb-second-account-warn.md) %}

## Setting up synchronization {#sync-setup}

To set up user and group synchronization between {{ org-full-name }} and an external directory, you need to complete some prerequisites on both your LDAP server and {{ yandex-cloud }}.

{% include [ad-sync-kerberos-components-installation-info](../../../_includes/organization/external-sync/ad-sync-kerberos-components-installation-info.md) %}

### LDAP server configuration {#dc-setup}

For the synchronization agent to work correctly on the LDAP server side, do the following:

{% include [ldap-sync-presetup-server](../../../_includes/organization/external-sync/ldap-sync-presetup-server.md) %}

### {{ yandex-cloud }} side setup {#yc-setup}

{% include [concept-common-yc-setup-part](../../../_includes/organization/external-sync/concept-common-yc-setup-part.md) %}

## Synchronization settings {#sync-agent}

{{ ad-sync-agent }} reads user and user group data in an external directory and syncs it with user and user group data in the {{ org-full-name }} [pool](../user-pools.md).

The synchronization agent installation script is available for the following operating systems:

* [Linux]({{ ad-sync-agent-linuxlink }})
* [Windows]({{ ad-sync-agent-windowslink }})

### LDAP server authentication {#agent-ldap-auth}

On the LDAP server side, the synchronization agent retrieves user and group data on behalf of the account [created](#dc-setup) during synchronization setup. When retrieving this data, the agent uses [LDAP](https://learn.microsoft.com/en-us/windows/win32/api/_ldap/) and sends requests to the LDAP server address specified in the agent [configuration](#agent-config).

On the LDAP server side, the agent can authenticate using a username and password or [Kerberos](https://en.wikipedia.org/wiki/Kerberos_(protocol)) v5.

### {{ yandex-cloud }}-side authentication {#agent-yc-auth}

{% include [concept-common-agent-yc-auth-part](../../../_includes/organization/external-sync/concept-common-agent-yc-auth-part.md) %}

### Synchronization process {#sync-process}

During the synchronization process, {{ ad-sync-agent }} can create, update, or delete users and user groups in {{ org-full-name }}. {{ org-full-name }} users and groups are synced with users and groups in an external directory at the interval specified in the `sync_settings.interval` parameter of the agent configuration.

When performing a synchronization, the agent reads the data of all users, groups, and their attributes in an external directory and updates or creates the same users and groups with the same attributes in the {{ org-full-name }} user pool.

During syncing, the user pool may be found to contain a user or user group with names identical to those of the user or user group that need to be synced, in which case, depending on [current settings](#agent-config), the agent will either overwrite the data from the external directory for the existing {{ org-full-name }} user or group or return an error message.

#### Dry run {#dry-run}

{% include [concept-common-concept-common-dry-run-part-part](../../../_includes/organization/external-sync/concept-common-dry-run-part.md) %}

For more information on how to dry run the agent, see [{#T}](../../operations/sync-external/sync-ldap.md#dry-run).

### Tracked changes {#tracked-changes}

During continuous synchronization, the agent tracks the following changes in an external directory and transfers them to {{ org-full-name }}:

{% include [concept-common-tracked-changes-part](../../../_includes/organization/external-sync/concept-common-tracked-changes-part.md) %}

{% include [ldap-sync-account-expires-solution](../../../_includes/organization/external-sync/ldap-sync-account-expires-solution.md) %}

### Synchronization logging {#logging}

{% include [concept-common-logging-part](../../../_includes/organization/external-sync/concept-common-logging-part.md) %}

{% include [ad-sync-log-levels](../../../_includes/organization/external-sync/ad-sync-log-levels.md) %}

### Checking access permissions for authentication data files {#auth-data-security}

When started, the synchronization agent can check access permissions assigned to files that are used by the agent and contain sensitive data:

* The [agent configuration](#agent-config) file may contain the password for the user account the agent uses for synchronization on the external directory side.
* The `keytab` file contains the encryption keys required to authenticate to the LDAP server via Kerberos.
* The service account [authorized key](../../../iam/concepts/authorization/key.md) file contains the key for access to {{ yandex-cloud }}.

{% include [concept-common-auth-data-security-part](../../../_includes/organization/external-sync/concept-common-auth-data-security-part.md) %}

### Agent configuration {#agent-config}

The synchronization agent's configuration is defined in a [YAML](https://yaml.org/) file and depends on the [authentication method](#agent-ldap-auth) on the external directory side.

For configuration examples, see the [sync setup guide](../../operations/sync-external/sync-ldap.md#setup-agent); for field descriptions, refer to [{#T}](../../operations/sync-external/sync-ldap.md#agent-config).

#### Useful links {#see-also}

* [{#T}](../../operations/sync-external/sync-ldap.md)
* [{#T}](./ad-sync.md)
