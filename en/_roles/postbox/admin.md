The `postbox.admin` role enables managing {{ postbox-name }} addresses and the user suppression list, sending emails, and viewing info on sent emails as well as their statistics.

Users with this role can:
* Create, modify, and delete [addresses](../../postbox/concepts/glossary.md#address) and their [configurations](../../postbox/concepts/glossary.md#configuration).
* View info on addresses and their configurations.
* Get a list of addresses and their configurations.
* Create and delete [dedicated IP address pools](../../postbox/concepts/glossary.md#dedicated-ip-pool), as well as move [dedicated IP addresses](../../postbox/concepts/glossary.md#dedicated-ip) between pools.
* View info on dedicated IP addresses and their pools and get lists of them.
* Send emails.
* View the [user suppression list](../../postbox/concepts/suppression-list.md#user) as well as add addresses to it and remove them.
* View [statistics](../../postbox/concepts/statistics.md) on sent emails in the **{{ ui-key.yacloud.postbox.label_statistics }}** section of the [management console]({{ link-console-main }}).
* View info on sent emails in the **{{ ui-key.yacloud.postbox.label_messages }}** section of the management console, including data on the sender, receivers, subject, sending date, deliverability and engagement [metrics](../../postbox/concepts/statistics.md#metrics), complaints, and unsubscriptions.

This role includes the `postbox.editor`, `postbox.messages.reader`, `postbox.statistics.reader`, and `postbox.suppressedDestinations.moderator` permissions.
