---
alternate:
  - href: en/serverless-containers/concepts/trigger/cloud-logging-trigger.md
    type: text/markdown
    title: Markdown version
---
# Trigger for {{ cloud-logging-name }} that invokes a {{ serverless-containers-name }} container

A [trigger](../trigger/) for {{ cloud-logging-name }} invokes a {{ serverless-containers-name }} [container](../container.md) when messages are received in a [log group](../../../logging/migration-to-monium.md).

A trigger for {{ cloud-logging-name }} needs a [service account](../../../iam/concepts/users/service-accounts.md) to read messages from the log group and invoke a container.

For more information about creating a trigger for {{ cloud-logging-name }}, see [{#T}](../../operations/cloud-logging-trigger-create.md).

## Roles required for the proper operation of a trigger for {{ cloud-logging-name }} {#roles}

* To create a trigger, you need a permission for the service account under which the trigger runs the operation. This permission comes with the [iam.serviceAccounts.user](../../../iam/roles-reference.md#iam-serviceAccounts-user) and [editor](../../../iam/roles-reference.md#editor) roles or higher.
* For the trigger to fire, the service account needs the following roles:
    * `{{ roles-serverless-containers-invoker }}` for the container the trigger invokes.
    * `{{ roles-logging-reader }}` for the log group that will fire the trigger when entries are added to it.

## Format of the message from the trigger for {{ cloud-logging-name }} {#format}

After the trigger is activated, it sends the following message to the container:

{% include [logging-format](../../../_includes/functions/logging-format.md) %}

## Useful links {#see-also}

* [{#T}](../../../functions/concepts/trigger/cloud-logging-trigger.md)
* [{#T}](../../../api-gateway/concepts/trigger/cloud-logging-trigger.md)
