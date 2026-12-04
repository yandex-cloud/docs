**{{ ui-key.yc-data-transfer.data-transfer.console.form.ydb.console.form.ydb.YdbConnectionSettings.token.title }}**: [OAuth token](https://ydb.yandex-team.ru/docs/getting_started/auth) that {{ data-transfer-name }} will use to connect to the database.

The user who owns the token must have the following [permissions](https://ydb.yandex-team.ru/docs/getting_started/start_auth):
  * `read` for the {{ dt-type-copy }} transfer type if the **{{ ui-key.yc-data-transfer.data-transfer.console.form.ydb.console.form.ydb.YdbShardedSnapshotSettings.is_snapshot_sharded.title }}** option is disabled.
  * `read` for the {{ dt-type-copy-repl }} transfer type if the **{{ ui-key.yc-data-transfer.data-transfer.console.form.ydb.console.form.ydb.YdbSource.changefeed_settings.custom_feed.title }}** option is selected in the **{{ ui-key.yc-data-transfer.data-transfer.console.form.ydb.console.form.ydb.YdbSource.YdbSourceAdvancedSettings.changefeed_settings.title }}** field.
  * `write` or `full` in all other cases.

{% note info %}

We recommend using [robot tokens](../../../../../data-transfer/api-ref/authentication.md) rather than personal ones.

{% endnote %}
