### ldap {#config-ldap}

[LDAPS](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/enable-ldap-over-ssl-3rd-certification-authority)/[LDAP](https://learn.microsoft.com/en-us/windows/win32/api/_ldap/) settings for authentication on the LDAP server side:

{% note warning %}

You can connect to the LDAP server over `LDAPS` or `LDAP`. `LDAPS` is the recommended and safe option. Use `LDAP` only for setup and testing.

{% endnote %}

* `host`: Domain name or IP address of the LDAP server. Specify the schema and port number depending on the protocol you use:

    * For `LDAPS`: `ldaps://` is the schema and `636` is the port number.
    * For `LDAP`: `ldap://` is the schema and `389` is the port number.
* `certificate_path`: Path to the file with the CA root certificate used to sign the LDAP server certificate. This is an optional setting.

    Specify this option if you are using the `LDAPS` protocol, and the root certificate is not in the system trusted certificate store.

    If the `working_directory` parameter specifies the path to the working directory, you can simply specify the certificate file name instead of its full path.
* `insecure_skip_verify`: Controls whether to ignore public key certificate validation errors when connecting to the LDAP server. This is an optional setting. The possible values are as follows:

    * `false`: Certificate validation errors will not be ignored. This is a default value.
    * `true`: The synchronization agent will ignore certificate validation errors. This may prove effective for synchronization setup and testing. Not recommended for general use.
* `password_writeback`: Additional settings required for password writeback to work correctly:

    * `flavor`: Type of the LDAP folder to sync with. The possible values are as follows:

        * `freeipa`: [FreeIPA](https://www.freeipa.org/), default.
        * `apache`: [ApacheDS™](https://directory.apache.org/apacheds/).
        * `389`: [389 Directory Server](https://www.port389.org/).
    * `permanent_reset`: Credentials for an additional account in the external directory with permissions to reset user passwords without enforcing a password change upon the first sign-in. Configure settings in the `permanent_reset` section only when setting up synchronization with a FreeIPA or ApacheDS™ folder.

        Depending on your authentication method, specify the following account properties:

        {% list tabs group=authentication %}

        - With username and password {#password}

          * `username`: Account DN.
          * `password`: Account password.

        - Via Kerberos {#kerberos}

          * `kerberos`: Subsection containing Kerberos settings:

              * `keytab_path`: Path to the `keytab` file containing the encryption keys for the additional account used to reset passwords.
              * `principal`: [SPN](https://learn.microsoft.com/en-us/windows/win32/ad/service-principal-names) of the additional account used to reset passwords.
              * `krb5_config_path`: Path to the Kerberos configuration file. This is an optional setting. The default value is the `/etc/krb5.conf` path or the value set in the `KRB5_CONFIG` environment variable.
              * `disable_pa_fx_fast: true`: Parameter that manages the  mode [FAST](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/hh831747(v=ws.11)#kerberos-armoring-flexible-authentication-secure-tunneling-fast).

        {% endlist %}

        {% note warning %}

        The `ldap.password_writeback.permanent_reset` configuration section defines the credentials required for correct user password writeback.

        The credentials the agent will use to read data from the LDAP server are specified in the `ldap.username`/`ldap.password` fields or in the `kerberos` [section](#config-kerberos).

        {% endnote %}

#### Agent authentication by username and password {#config-ldap-password}

* `username`: [DN](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/ldap/distinguished-names) of the account in the LDAP folder assigned the [permissions](../../../organization/concepts/sync-external/ldap-sync.md#dc-setup) to read folder data.
* `password`: Password for the account with permissions to read data in the LDAP folder.

#### Agent authentication via Kerberos {#config-ldap-kerberos}

* `use_kerberos`: Indicates whether to use Kerberos to authenticate the user with read permissions on the LDAP server side.
