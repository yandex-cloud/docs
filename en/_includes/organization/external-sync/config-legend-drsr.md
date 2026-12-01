### drsr {#config-drsr}

Select settings for the authentication method in place.

#### With username and password {#config-drsr-password}

[DRSR](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-drsr/) protocol settings for {{ microsoft-idp.ad-short }} authentication of a [user](../../../organization/concepts/sync-external/ad-sync.md#dc-setup) with permissions to replicate folder data:

* `host`: Domain or IP address of the {{ microsoft-idp.ad-short }} domain controller.
* `username`: `sAMAccountName` of the {{ microsoft-idp.ad-short }} domain user with data replication permissions [assigned](../../../organization/concepts/sync-external/ad-sync.md#dc-setup).
* `password`: {{ microsoft-idp.ad-short }} domain user password.

#### As a gMSA account {#config-drsr-gmsa}

[DRSR](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-drsr/) protocol settings for {{ microsoft-idp.ad-short }} authentication of a [gMSA account](*gmsa_account) with [permissions](../../../organization/concepts/sync-external/ad-sync.md#dc-setup) to replicate folder data:

* `host`: Domain or IP address of the {{ microsoft-idp.ad-short }} domain controller.
* `use_windows_identity: true`: Enforces authentication in {{ microsoft-idp.ad-short }} using a gMSA account for the synchronization agent.

    {% include [runas-gmsa-account-notice](runas-gmsa-account-notice.md) %}

#### Via Kerberos {#config-drsr-kerberos}

[DRSR](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-drsr/) protocol settings for {{ microsoft-idp.ad-short }} authentication using Kerberos.