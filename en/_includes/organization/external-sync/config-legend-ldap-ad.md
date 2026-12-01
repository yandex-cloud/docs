### ldap {#config-ldap}

[LDAPS](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/enable-ldap-over-ssl-3rd-certification-authority)/[LDAP](https://learn.microsoft.com/en-us/windows/win32/api/_ldap/) protocol settings for {{ microsoft-idp.ad-short }} authentication:

{% note warning %}

You can connect to a domain controller over `LDAPS` or `LDAP`. `LDAPS` is the recommended and safe option. Use `LDAP` only for setup and testing.

{% endnote %}

* `host`: Domain or IP address of the {{ microsoft-idp.ad-short }} domain controller. Specify the schema and port number depending on the protocol you use:

    * For `LDAPS`: `ldaps://` is the schema and `636` is the port number.
    * For `LDAP`: `ldap://` is the schema and `389` is the port number.
* `certificate_path`: Path to the file with the CA root certificate used to sign the domain controller's certificate. This is an optional setting.

    Specify this option if you are using the `LDAPS` protocol, and the root certificate is not in the system trusted certificate store.

    If the `working_directory` parameter specifies the path to the working directory, you can simply specify the certificate file name instead of its full path.
* `insecure_skip_verify`: Controls whether to ignore public key certificate validation errors when connecting to a domain controller. This is an optional setting. The possible values are as follows:

    * `false`: Certificate validation errors will not be ignored. This is a default value.
    * `true`: The synchronization agent will ignore certificate validation errors. This may prove effective for synchronization setup and testing. Not recommended for general use.

#### Agent authentication by username and password {#config-ldap-password}

* `username`: [DN](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/ldap/distinguished-names) of the {{ microsoft-idp.ad-short }} domain user with data replication permissions [assigned](../../../organization/concepts/sync-external/ad-sync.md#dc-setup).
* `password`: {{ microsoft-idp.ad-short }} domain user password.

#### Agent authentication as a gMSA account {#config-ldap-gmsa}

* `use_windows_identity: true` is a parameter that requires the synchronization agent to authenticate on the {{ microsoft-idp.ad-short }} side on behalf of the [gMSA account](*gmsa_account).

    {% include [runas-gmsa-account-notice](runas-gmsa-account-notice.md) %}

#### Agent authentication via Kerberos {#config-ldap-kerberos}

* `use_kerberos`: This parameter indicates the need to use the Kerberos protocol for user authentication on the {{ microsoft-idp.ad-short }} side.