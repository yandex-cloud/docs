1. In the [management console]({{ link-console-main }}), select the folder with the security profile.
1. [Navigate]({{ link-console-main }}/link/smartwebsecurity) to **{{ ui-key.yacloud.iam.folder.dashboard.label_smartwebsecurity }}**.
1. In the left-hand panel, select ![receipt](../../_assets/console-icons/receipt.svg) **{{ ui-key.yacloud.common.logs }}**.
1. Specify the log search period.
1. In the query row, select the fields for filtering. To find the logs of a specific profile, add the `security_profile_id = "<profile_id>"` condition.

   To enter your query in text mode, click ![code](../../_assets/console-icons/code.svg) and use the [{{ monium-name }} query language](../../monium/logs/query.md). Save the `project`, `cluster`, and `service` labels selected by default.

1. Click **{{ ui-key.yacloud_monitoring.querystring.action.execute-query }}**. To view the contents of a record, expand it.
