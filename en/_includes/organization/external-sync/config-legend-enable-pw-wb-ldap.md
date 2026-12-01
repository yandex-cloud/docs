### enable_password_writeback {#config-enable-password-writeback}

Parameter which manages user [password writeback](../../../organization/concepts/sync-external/ldap-sync.md#password-writeback) to an external directory.

{% include [pw-writeback-preview-notice](./pw-writeback-preview-notice.md) %}

The possible values are as follows:

* `true`: When attempting to change the password of a synchronized user on the {{ org-full-name }} side ([password change](../../../organization/operations/manage-account.md#edit-password) by the user or [password reset](../../../organization/operations/user-pools/reset-user-password.md#reset) by the administrator), the agent first attempts to change the password of the corresponding user in the external directory. And only if the operation is successful, will the agent change the password in {{ org-full-name }}.
* `false`: If a synchronized user's password is changed on the {{ org-full-name }} side, this user's password will not be changed in the external directory. During the nearest synchronization iteration, the agent will return this user's password on the {{ org-full-name }} side to the previous value obtained from the external directory. This is also the default behavior where writeback is not enabled.

For correct password writeback, you should also set up the `ldap.password_writeback` [section](#config-ldap) of the synchronization agent's configuration.