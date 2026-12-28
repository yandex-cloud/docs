#### Quotas {#postbox-quotas}

#|
|| Type of limit | Value ||
|| Maximum number of recipients per email
`postbox.recipients_per_email.count` | 200 ||
|| {{ ui-key.yacloud_quotas.quotas.postbox.email.size }}
`postbox.email.size` | 30 MB ||
|| Maximum number of [addresses](../../postbox/concepts/glossary.md#address) 
`postbox.identities.count` | 10 ||
|| Maximum email send rate 
`postbox.send.rate` | 1 email per second ||
|| Maximum frequency of calling the [SendBulkEmail](../../postbox/operations/send-bulk-email.md) method per cloud
`postbox.send_bulk.rate` | 1 request per second ||
|| {{ ui-key.yacloud_quotas.quotas.postbox.emailsSent.count }}
`postbox.emailsSent.count` | 200 ||
|| {{ ui-key.yacloud_quotas.quotas.postbox.configurationSets.count }}
`postbox.configurationSets.count` | 10 ||
|#

#### Limits {#postbox-limits}

The [SendBulkEmail](../../postbox/operations/send-bulk-email.md) method has the following limits:

#|
|| Type of limit | Value ||
|| Maximum number of `BulkEmailEntries` elements per request | 50 ||
|| Maximum total number of recipients across all `BulkEmailEntries` elements^1^ | 500 ||
|| Maximum total size of the subject and body in a global template (`TemplateContent.Subject`, `TemplateContent.Text`, and `TemplateContent.Html`) | 1 MB ||
|| Maximum number of variables per global template | 50 ||
|#

^1^ When counting recipients, the addresses from `ToAddresses`, `CcAddresses`, and `BccAddresses` are included.
