Роль `postbox.admin` позволяет управлять адресами и пользовательским стоп-листом {{ postbox-name }}, отправлять письма, а также просматривать информацию об отправленных письмах и статистику по ним.

Пользователи с этой ролью могут:
* создавать, изменять и удалять [адреса](../../postbox/concepts/glossary.md#address) и их [конфигурации](../../postbox/concepts/glossary.md#configuration);
* просматривать информацию об адресах и их конфигурациях;
* получать список адресов и их конфигураций;
* создавать и удалять [пулы выделенных IP-адресов](../../postbox/concepts/glossary.md#dedicated-ip-pool), а также перемещать [выделенные IP-адреса](../../postbox/concepts/glossary.md#dedicated-ip) между пулами;
* просматривать информацию о выделенных IP-адресах и их пулах, а также получать их списки;
* отправлять письма;
* просматривать [пользовательский стоп-лист](../../postbox/concepts/suppression-list.md#user), а также добавлять в него адреса и удалять их;
* просматривать [статистику](../../postbox/concepts/statistics.md) по отправленным письмам в разделе **{{ ui-key.yacloud.postbox.label_statistics }}** [консоли управления]({{ link-console-main }});
* просматривать в разделе **{{ ui-key.yacloud.postbox.label_messages }}** консоли управления информацию об отправленных письмах, включая сведения об отправителе, получателях, теме, дате отправки, а также о [метриках](../../postbox/concepts/statistics.md#metrics) доставки и вовлеченности, жалобах и отписках.

Включает разрешения, предоставляемые ролями `postbox.editor`, `postbox.messages.reader`, `postbox.statistics.reader` и `postbox.suppressedDestinations.moderator`.
