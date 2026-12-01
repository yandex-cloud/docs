### enable_password_writeback {#config-enable-password-writeback}

Manages user [password writeback](../../../organization/concepts/sync-external/ad-sync.md#password-writeback) in {{ microsoft-idp.ad-short }}.

{% include [pw-writeback-preview-notice](pw-writeback-preview-notice.md) %}

The possible values are as follows:

* `true`: When an attempt is made to change a synchronized user's password in {{ org-full-name }}, either when the user [updates their own password](../../../organization/operations/manage-account.md#edit-password) or the administrator [resets it](../../../organization/operations/user-pools/reset-user-password.md#reset), the agent will first try to update that user's password in {{ microsoft-idp.ad-short }}. And only if the operation is successful, will the agent change the password in {{ org-full-name }}.
* `false`: When changing the password of a synchronized user in {{ org-full-name }}, the user's password remains unchanged in {{ microsoft-idp.ad-short }}. If you perform a [full sync](../../../organization/concepts/sync-external/ad-sync.md#full-sync) after changing the password, the agent replaces the updated password in {{ org-full-name }} with the one from {{ microsoft-idp.ad-short }}. This is also the default behavior where writeback is not enabled.