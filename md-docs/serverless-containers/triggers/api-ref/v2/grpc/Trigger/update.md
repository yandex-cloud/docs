[Документация Yandex Cloud](../../../../../../index.md) > [Yandex Serverless Containers](../../../../../index.md) > Справочник API Triggers v2 > [gRPC (англ.)](../index.md) > [Trigger](index.md) > Update

# Cloud Functions Triggers Service, gRPC: TriggerService.Update

Updates the specified trigger.

## gRPC request

**rpc Update ([UpdateTriggerRequest](#yandex.cloud.serverless.triggers.v2.UpdateTriggerRequest)) returns ([operation.Operation](#yandex.cloud.operation.Operation))**

## UpdateTriggerRequest {#yandex.cloud.serverless.triggers.v2.UpdateTriggerRequest}

```json
{
  "trigger_id": "string",
  "update_mask": "google.protobuf.FieldMask",
  "name": "string",
  "description": "string",
  "labels": "map<string, string>",
  "source": {
    // Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billing_budget`, `logging`, `object_storage`, `container_registry`, `iot_message`, `iot_broker_message`, `telegram_message`, `yandex_messenger`, `max_message`, `yandex_forms`, `vk_messenger`
    "timer": {
      "cron_expression": "string",
      "payload": "string"
    },
    "ymq": {
      "queue_arn": "string",
      "service_account_id": "string",
      "batch_settings": {
        "max_count": "int64",
        "max_bytes": "int64",
        "cutoff": "google.protobuf.Duration"
      },
      "visibility_timeout": "google.protobuf.Duration"
    },
    "yds": {
      "database": "string",
      "stream": "string",
      "consumer": "string",
      "service_account_id": "string",
      "batch_settings": {
        "max_count": "int64",
        "max_bytes": "int64",
        "cutoff": "google.protobuf.Duration"
      }
    },
    "mail": {
      "email": "string",
      "attachments_bucket": {
        "bucket_id": "string",
        "service_account_id": "string"
      },
      "batch_settings": {
        "max_count": "int64",
        "max_bytes": "int64",
        "cutoff": "google.protobuf.Duration"
      }
    },
    "billing_budget": {
      "billing_account_id": "string",
      "budget_id": "string"
    },
    "logging": {
      "log_group_id": "string",
      "resource_type": [
        "string"
      ],
      "resource_id": [
        "string"
      ],
      "stream_name": [
        "string"
      ],
      "levels": [
        "Level"
      ],
      "batch_settings": {
        "max_count": "int64",
        "max_bytes": "int64",
        "cutoff": "google.protobuf.Duration"
      }
    },
    "object_storage": {
      "event_type": [
        "ObjectStorageEventType"
      ],
      "bucket_id": "string",
      "prefix": "string",
      "suffix": "string",
      "batch_settings": {
        "max_count": "int64",
        "max_bytes": "int64",
        "cutoff": "google.protobuf.Duration"
      }
    },
    "container_registry": {
      "event_type": [
        "ContainerRegistryEventType"
      ],
      "registry_id": "string",
      "image_name": "string",
      "tag": "string",
      "batch_settings": {
        "max_count": "int64",
        "max_bytes": "int64",
        "cutoff": "google.protobuf.Duration"
      }
    },
    "iot_message": {
      "registry_id": "string",
      "device_id": "string",
      "mqtt_topic": "string",
      "batch_settings": {
        "max_count": "int64",
        "max_bytes": "int64",
        "cutoff": "google.protobuf.Duration"
      }
    },
    "iot_broker_message": {
      "broker_id": "string",
      "mqtt_topic": "string",
      "batch_settings": {
        "max_count": "int64",
        "max_bytes": "int64",
        "cutoff": "google.protobuf.Duration"
      }
    },
    "telegram_message": {
      "bot_token": "string",
      "allowed_updates": [
        "string"
      ],
      "force": "bool"
    },
    "yandex_messenger": {
      "oauth_token": "string",
      "force": "bool",
      "bot_id": "string",
      "bot_login": "string",
      "bot_display_name": "string"
    },
    "max_message": {
      "bot_token": "string",
      "update_types": [
        "string"
      ],
      "force": "bool"
    },
    "yandex_forms": {
      "survey_id": "string",
      "oauth_token": "string",
      // Includes only one of the fields `organization_id`, `cloud_organization_id`
      "organization_id": "string",
      "cloud_organization_id": "string"
      // end of the list of possible fields
    },
    "vk_messenger": {
      "bot_token": "string",
      "events": [
        "string"
      ]
    }
    // end of the list of possible fields
  },
  "action": [
    {
      // Includes only one of the fields `invoke_container`, `invoke_function`, `gateway_websocket_broadcast`, `start_workflow`, `agent_runtime_call`
      "invoke_container": {
        "container_id": "string",
        "path": "string",
        "service_account_id": "string"
      },
      "invoke_function": {
        "function_id": "string",
        "function_tag": "string",
        "service_account_id": "string"
      },
      "gateway_websocket_broadcast": {
        "gateway_id": "string",
        "path": "string",
        "service_account_id": "string"
      },
      "start_workflow": {
        "workflow_id": "string",
        "service_account_id": "string"
      },
      "agent_runtime_call": {
        "channel_id": "string"
      },
      // end of the list of possible fields
      "filter": {
        // Includes only one of the fields `jq`
        "jq": "string"
        // end of the list of possible fields
      },
      "transformer": {
        // Includes only one of the fields `jq`
        "jq": "string"
        // end of the list of possible fields
      },
      "retry_policy": {
        "retry_attempts": "int64",
        "interval": "google.protobuf.Duration"
      },
      "dead_letter": {
        // Includes only one of the fields `dead_letter_queue`
        "dead_letter_queue": {
          "queue_arn": "string",
          "service_account_id": "string",
          "message_attributes": "map<string, string>"
        }
        // end of the list of possible fields
      }
    }
  ]
}
```

#|
||Field | Description ||
|| trigger_id | **string**

Required field. ID of the trigger to update.
To get a trigger ID make a [TriggerService.List](../../../../../../functions/triggers/api-ref/v2/grpc/Trigger/list.md#List) request. ||
|| update_mask | **[google.protobuf.FieldMask](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/field-mask)**

Field mask that specifies which attributes of the trigger should be updated. ||
|| name | **string**

New name for the trigger.
The name must be unique within the folder.

Value must match the regular expression ``` |[a-z][-a-z0-9]{1,61}[a-z0-9] ```. ||
|| description | **string**

New description of the trigger.

The maximum string length in characters is 500. ||
|| labels | **object** (map<**string**, **string**>)

Trigger labels as `key:value` pairs.
Existing set of labels is completely replaced by the provided set, so if you just want
to add or remove a label, request the current set of labels with a [TriggerService.Get](../../../../../../functions/triggers/api-ref/v2/grpc/Trigger/get.md#Get) request.

The maximum string length in characters for each value is 63. The string length in characters for each key must be 1-63. Each key must match the regular expression ` [a-z][-_./\@0-9a-z]* `. Each value must match the regular expression ` [-_./\@0-9a-z]* `. No more than 64 per resource. ||
|| source | **[Source](#yandex.cloud.serverless.triggers.v2.Source)**

New event source for the trigger. ||
|| action[] | **[Action](#yandex.cloud.serverless.triggers.v2.Action)**

New list of actions for the trigger. ||
|#

## Source {#yandex.cloud.serverless.triggers.v2.Source}

Source defines the event source for a trigger.
Exactly one source type must be specified.

#|
||Field | Description ||
|| timer | **[Timer](#yandex.cloud.serverless.triggers.v2.Timer)**

Timer source: fires on a cron schedule.

Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billing_budget`, `logging`, `object_storage`, `container_registry`, `iot_message`, `iot_broker_message`, `telegram_message`, `yandex_messenger`, `max_message`, `yandex_forms`, `vk_messenger`. ||
|| ymq | **[YMQ](#yandex.cloud.serverless.triggers.v2.YMQ)**

YMQ source: fires on messages in a Yandex Message Queue.

Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billing_budget`, `logging`, `object_storage`, `container_registry`, `iot_message`, `iot_broker_message`, `telegram_message`, `yandex_messenger`, `max_message`, `yandex_forms`, `vk_messenger`. ||
|| yds | **[YDS](#yandex.cloud.serverless.triggers.v2.YDS)**

YDS source: fires on records in a Yandex Data Streams stream.

Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billing_budget`, `logging`, `object_storage`, `container_registry`, `iot_message`, `iot_broker_message`, `telegram_message`, `yandex_messenger`, `max_message`, `yandex_forms`, `vk_messenger`. ||
|| mail | **[Mail](#yandex.cloud.serverless.triggers.v2.Mail)**

Mail source: fires on incoming emails.

Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billing_budget`, `logging`, `object_storage`, `container_registry`, `iot_message`, `iot_broker_message`, `telegram_message`, `yandex_messenger`, `max_message`, `yandex_forms`, `vk_messenger`. ||
|| billing_budget | **[BillingBudget](#yandex.cloud.serverless.triggers.v2.BillingBudget)**

Billing budget source: fires when a budget threshold is reached.

Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billing_budget`, `logging`, `object_storage`, `container_registry`, `iot_message`, `iot_broker_message`, `telegram_message`, `yandex_messenger`, `max_message`, `yandex_forms`, `vk_messenger`. ||
|| logging | **[Logging](#yandex.cloud.serverless.triggers.v2.Logging)**

Logging source: fires on matching log events.

Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billing_budget`, `logging`, `object_storage`, `container_registry`, `iot_message`, `iot_broker_message`, `telegram_message`, `yandex_messenger`, `max_message`, `yandex_forms`, `vk_messenger`. ||
|| object_storage | **[ObjectStorage](#yandex.cloud.serverless.triggers.v2.ObjectStorage)**

Object Storage source: fires on object events in a bucket.

Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billing_budget`, `logging`, `object_storage`, `container_registry`, `iot_message`, `iot_broker_message`, `telegram_message`, `yandex_messenger`, `max_message`, `yandex_forms`, `vk_messenger`. ||
|| container_registry | **[ContainerRegistry](#yandex.cloud.serverless.triggers.v2.ContainerRegistry)**

Container Registry source: fires on image and tag events.

Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billing_budget`, `logging`, `object_storage`, `container_registry`, `iot_message`, `iot_broker_message`, `telegram_message`, `yandex_messenger`, `max_message`, `yandex_forms`, `vk_messenger`. ||
|| iot_message | **[IoTMessage](#yandex.cloud.serverless.triggers.v2.IoTMessage)**

IoT Core source: fires on matching IoT Core messages.

Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billing_budget`, `logging`, `object_storage`, `container_registry`, `iot_message`, `iot_broker_message`, `telegram_message`, `yandex_messenger`, `max_message`, `yandex_forms`, `vk_messenger`. ||
|| iot_broker_message | **[IoTBrokerMessage](#yandex.cloud.serverless.triggers.v2.IoTBrokerMessage)**

IoT Core Broker source: fires on matching IoT Core Broker messages.

Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billing_budget`, `logging`, `object_storage`, `container_registry`, `iot_message`, `iot_broker_message`, `telegram_message`, `yandex_messenger`, `max_message`, `yandex_forms`, `vk_messenger`. ||
|| telegram_message | **[TelegramMessage](#yandex.cloud.serverless.triggers.v2.TelegramMessage)**

Telegram source: fires on Telegram bot updates.

Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billing_budget`, `logging`, `object_storage`, `container_registry`, `iot_message`, `iot_broker_message`, `telegram_message`, `yandex_messenger`, `max_message`, `yandex_forms`, `vk_messenger`. ||
|| yandex_messenger | **[YandexMessenger](#yandex.cloud.serverless.triggers.v2.YandexMessenger)**

Yandex Messenger source: fires on Yandex Messenger bot updates.

Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billing_budget`, `logging`, `object_storage`, `container_registry`, `iot_message`, `iot_broker_message`, `telegram_message`, `yandex_messenger`, `max_message`, `yandex_forms`, `vk_messenger`. ||
|| max_message | **[MaxMessage](#yandex.cloud.serverless.triggers.v2.MaxMessage)**

MAX source: fires on MAX bot updates.

Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billing_budget`, `logging`, `object_storage`, `container_registry`, `iot_message`, `iot_broker_message`, `telegram_message`, `yandex_messenger`, `max_message`, `yandex_forms`, `vk_messenger`. ||
|| yandex_forms | **[YandexForms](#yandex.cloud.serverless.triggers.v2.YandexForms)**

Yandex Forms source: fires when a response is submitted to a form.

Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billing_budget`, `logging`, `object_storage`, `container_registry`, `iot_message`, `iot_broker_message`, `telegram_message`, `yandex_messenger`, `max_message`, `yandex_forms`, `vk_messenger`. ||
|| vk_messenger | **[VkMessenger](#yandex.cloud.serverless.triggers.v2.VkMessenger)**

VK source: fires on VK community Callback API events.

Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billing_budget`, `logging`, `object_storage`, `container_registry`, `iot_message`, `iot_broker_message`, `telegram_message`, `yandex_messenger`, `max_message`, `yandex_forms`, `vk_messenger`. ||
|#

## Timer {#yandex.cloud.serverless.triggers.v2.Timer}

Timer fires on a schedule defined by a cron expression.
One invocation is produced per schedule tick; batching does not apply.

#|
||Field | Description ||
|| cron_expression | **string**

Required field. Cron expression defining the trigger schedule.
See http://man7.org/linux/man-pages/man5/crontab.5.html for the format; some limitations apply.

The maximum string length in characters is 100. ||
|| payload | **string**

Payload passed to the invoked target on each firing.

The maximum string length in characters is 4096. ||
|#

## YMQ {#yandex.cloud.serverless.triggers.v2.YMQ}

YMQ triggers on messages arriving in a Yandex Message Queue queue.
Do not set retry_policy on Actions used with this source.

#|
||Field | Description ||
|| queue_arn | **string**

Required field. ARN of the queue. ||
|| service_account_id | **string**

Required field. ID of the service account with read access to the queue.

The maximum string length in characters is 50. ||
|| batch_settings | **[BatchSettings](#yandex.cloud.serverless.triggers.v2.BatchSettings)**

Batch settings for reading messages from the queue. ||
|| visibility_timeout | **[google.protobuf.Duration](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/duration)**

Queue visibility timeout override. ||
|#

## BatchSettings {#yandex.cloud.serverless.triggers.v2.BatchSettings}

BatchSettings controls when accumulated events are flushed as a single batch to the target.
A batch is sent when either the size or the cutoff condition is met first.

#|
||Field | Description ||
|| max_count | **int64**

Maximum number of events in a batch.
At least one of max_count, max_bytes must be greater than 0.

Acceptable values are 0 to 1000, inclusive. ||
|| max_bytes | **int64**

Maximum size of events in a batch.

Acceptable values are 0 to 65536, inclusive. ||
|| cutoff | **[google.protobuf.Duration](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/duration)**

Required field. Maximum time to wait before flushing an incomplete batch.
Ensures events are never held indefinitely regardless of batch size. ||
|#

## YDS {#yandex.cloud.serverless.triggers.v2.YDS}

YDS triggers on records arriving in a Yandex Data Streams data stream.

#|
||Field | Description ||
|| database | **string**

Required field. YDS database path. ||
|| stream | **string**

Required field. Name of the data stream to read from. ||
|| consumer | **string**

Required field. Name of the data stream consumer. ||
|| service_account_id | **string**

Required field. ID of the service account with read access to the data stream.

The maximum string length in characters is 50. ||
|| batch_settings | **[BatchSettings](#yandex.cloud.serverless.triggers.v2.BatchSettings)**

Batch settings for reading records from the stream. ||
|#

## Mail {#yandex.cloud.serverless.triggers.v2.Mail}

Mail triggers on incoming emails sent to the trigger's dedicated address.
Retry and dead-letter settings are configured on the Action.

#|
||Field | Description ||
|| email | **string**

Email address that receives messages for this trigger. ||
|| attachments_bucket | **[ObjectStorageBucketSettings](#yandex.cloud.serverless.triggers.v2.ObjectStorageBucketSettings)**

Object Storage bucket settings for storing email attachments. ||
|| batch_settings | **[BatchSettings](#yandex.cloud.serverless.triggers.v2.BatchSettings)**

Batch settings for accumulating incoming emails. ||
|#

## ObjectStorageBucketSettings {#yandex.cloud.serverless.triggers.v2.ObjectStorageBucketSettings}

ObjectStorageBucketSettings specifies an Object Storage bucket and the credentials to access it.

#|
||Field | Description ||
|| bucket_id | **string**

ID of the Object Storage bucket.

The string length in characters must be 3-63. Value must match the regular expression ` [-.0-9a-zA-Z]* `. ||
|| service_account_id | **string**

Required field. ID of the service account with write access to the bucket.

The maximum string length in characters is 50. ||
|#

## BillingBudget {#yandex.cloud.serverless.triggers.v2.BillingBudget}

BillingBudget triggers when a billing budget threshold is reached.

#|
||Field | Description ||
|| billing_account_id | **string**

Required field. ID of the billing account to monitor.

The maximum string length in characters is 50. ||
|| budget_id | **string**

ID of the budget to monitor. If empty, the trigger fires for any budget in the account.

The maximum string length in characters is 50. ||
|#

## Logging {#yandex.cloud.serverless.triggers.v2.Logging}

Logging triggers on log events matching the specified filters.

#|
||Field | Description ||
|| log_group_id | **string**

Required field. ID of the log group to read from.

The maximum string length in characters is 50. ||
|| resource_type[] | **string**

Resource types to filter log events.

Each value must match the regular expression ` [a-zA-Z][-a-zA-Z0-9_.]{1,62} `. The maximum number of elements is 100. ||
|| resource_id[] | **string**

Resource IDs to filter log events.

Each value must match the regular expression ` [a-zA-Z][-a-zA-Z0-9_.]{1,62} `. The maximum number of elements is 100. ||
|| stream_name[] | **string**

Stream names to filter log events.

Each value must match the regular expression ``` |[a-z][-a-z0-9]{1,61}[a-z0-9] ```. The maximum number of elements is 100. ||
|| levels[] | enum **Level**

Logging levels to filter log events.

The maximum number of elements is 10.

- `TRACE`: Trace log level.
Possible use case: verbose logging of some business logic.
- `DEBUG`: Debug log level.
Possible use case: debugging special cases in application logic.
- `INFO`: Info log level.
Mostly used for information messages.
- `WARN`: Warn log level.
May be used to alert about significant events.
- `ERROR`: Error log level.
May be used to alert about errors in infrastructure, logic, etc.
- `FATAL`: Fatal log level.
May be used to alert about unrecoverable failures and events. ||
|| batch_settings | **[BatchSettings](#yandex.cloud.serverless.triggers.v2.BatchSettings)**

Batch settings for accumulating log events. ||
|#

## ObjectStorage {#yandex.cloud.serverless.triggers.v2.ObjectStorage}

ObjectStorage triggers on object events in a bucket.
Retry and dead-letter settings are configured on the Action.

#|
||Field | Description ||
|| event_type[] | enum **ObjectStorageEventType**

Event types to listen for. At least one value is required.

The number of elements must be greater than 0.

- `OBJECT_STORAGE_EVENT_TYPE_CREATE_OBJECT`: An object was created.
- `OBJECT_STORAGE_EVENT_TYPE_UPDATE_OBJECT`: An object was updated.
- `OBJECT_STORAGE_EVENT_TYPE_DELETE_OBJECT`: An object was deleted. ||
|| bucket_id | **string**

Required field. ID of the bucket to monitor. ||
|| prefix | **string**

Filter events by object key prefix. Optional. ||
|| suffix | **string**

Filter events by object key suffix. Optional. ||
|| batch_settings | **[BatchSettings](#yandex.cloud.serverless.triggers.v2.BatchSettings)**

Batch settings for accumulating object events. ||
|#

## ContainerRegistry {#yandex.cloud.serverless.triggers.v2.ContainerRegistry}

ContainerRegistry triggers on image and tag events in a registry.

#|
||Field | Description ||
|| event_type[] | enum **ContainerRegistryEventType**

Event types to listen for. At least one value is required.

The number of elements must be greater than 0.

- `CONTAINER_REGISTRY_EVENT_TYPE_CREATE_IMAGE`: An image was created.
- `CONTAINER_REGISTRY_EVENT_TYPE_DELETE_IMAGE`: An image was deleted.
- `CONTAINER_REGISTRY_EVENT_TYPE_CREATE_IMAGE_TAG`: An image tag was created.
- `CONTAINER_REGISTRY_EVENT_TYPE_DELETE_IMAGE_TAG`: An image tag was deleted. ||
|| registry_id | **string**

Required field. ID of the registry to monitor. ||
|| image_name | **string**

Filter events by image name. Optional. ||
|| tag | **string**

Filter events by image tag. Optional. ||
|| batch_settings | **[BatchSettings](#yandex.cloud.serverless.triggers.v2.BatchSettings)**

Batch settings for accumulating registry events. ||
|#

## IoTMessage {#yandex.cloud.serverless.triggers.v2.IoTMessage}

Triggers on IoT Core events matching the specified filters.

#|
||Field | Description ||
|| registry_id | **string**

Required field. ID of the IoT Core registry. ||
|| device_id | **string**

ID of the IoT Core device in the registry. ||
|| mqtt_topic | **string**

MQTT topic whose messages activate the trigger. ||
|| batch_settings | **[BatchSettings](#yandex.cloud.serverless.triggers.v2.BatchSettings)**

Batch settings for processing events. ||
|#

## IoTBrokerMessage {#yandex.cloud.serverless.triggers.v2.IoTBrokerMessage}

Triggers on IoT Core Broker events matching the specified filters.

#|
||Field | Description ||
|| broker_id | **string**

Required field. ID of the IoT Core broker. ||
|| mqtt_topic | **string**

MQTT topic whose messages activate the trigger. ||
|| batch_settings | **[BatchSettings](#yandex.cloud.serverless.triggers.v2.BatchSettings)**

Batch settings for processing events. ||
|#

## TelegramMessage {#yandex.cloud.serverless.triggers.v2.TelegramMessage}

#|
||Field | Description ||
|| bot_token | **string**

input only, always empty in output.
Required on Create; on Update, changing it re-registers the webhook. ||
|| allowed_updates[] | **string**

Types of Telegram updates to receive. Optional, default is ["message"]. ||
|| force | **bool**

input only. Overwrite a webhook the bot already has set to a different URL,
instead of failing with "webhook already in use". If the webhook already
points to this trigger, force does nothing - the existing webhook is kept. ||
|#

## YandexMessenger {#yandex.cloud.serverless.triggers.v2.YandexMessenger}

#|
||Field | Description ||
|| oauth_token | **string**

OAuth token of the Yandex Messenger bot.
input only, always empty in output.
Required on Create; on Update, changing it re-registers the webhook. ||
|| force | **bool**

input only. Overwrite a webhook the bot already has set to a different URL,
instead of failing with "webhook already in use". If the webhook already
points to this trigger, force does nothing - the existing webhook is kept. ||
|| bot_id | **string**

ID of the bot the token belongs to. output only. ||
|| bot_login | **string**

Login of the bot the token belongs to. output only. ||
|| bot_display_name | **string**

Display name of the bot the token belongs to. output only. ||
|#

## MaxMessage {#yandex.cloud.serverless.triggers.v2.MaxMessage}

#|
||Field | Description ||
|| bot_token | **string**

Input only, always empty in output.
Required on Create; on Update, changing it re-registers the subscription. ||
|| update_types[] | **string**

Types of MAX updates to receive. Optional, default is ["message_created"]. ||
|| force | **bool**

Input only. Delete all existing webhook subscriptions before registering this trigger.
Without force, registration fails if any subscription uses a different URL. ||
|#

## YandexForms {#yandex.cloud.serverless.triggers.v2.YandexForms}

Triggers on responses submitted to a Yandex Form.
When the trigger is created, an HTTP integration is added to the form automatically.

#|
||Field | Description ||
|| survey_id | **string**

Required field. ID of the Yandex Form to receive submitted responses from.

Value must match the regular expression ` [a-fA-F0-9]{24} `. ||
|| oauth_token | **string**

OAuth token of a user with permission to modify the form's integration settings.
Input only, always empty in output.
Required on Create; on Update, changing it replaces the token used to manage the HTTP integration. ||
|| organization_id | **string**

ID of the Yandex 360 for Business organization.

Includes only one of the fields `organization_id`, `cloud_organization_id`.

Organization that owns the form. Exactly one organization ID must be specified. ||
|| cloud_organization_id | **string**

ID of the Yandex Identity Hub organization.

Includes only one of the fields `organization_id`, `cloud_organization_id`.

Organization that owns the form. Exactly one organization ID must be specified. ||
|#

## VkMessenger {#yandex.cloud.serverless.triggers.v2.VkMessenger}

Triggers on VK community Callback API events.
When the trigger is created, a callback server is registered in the community automatically.

#|
||Field | Description ||
|| bot_token | **string**

Access token of the VK community.
Input only, always empty in output. Required on Create.
On Update, a token for another community registers a new callback server. ||
|| events[] | **string**

Types of VK events to receive. Optional, default is ["message_new"].
Order is not significant. Updating this to an empty list restores the default. ||
|#

## Action {#yandex.cloud.serverless.triggers.v2.Action}

Action describes what to do when a trigger fires.
Exactly one action type must be specified.
Filter and Transformer are applied before invoking the target,
allowing each action to independently select and reshape events.

#|
||Field | Description ||
|| invoke_container | **[InvokeContainer](#yandex.cloud.serverless.triggers.v2.InvokeContainer)**

Invoke a Serverless Containers container.

Includes only one of the fields `invoke_container`, `invoke_function`, `gateway_websocket_broadcast`, `start_workflow`, `agent_runtime_call`. ||
|| invoke_function | **[InvokeFunction](#yandex.cloud.serverless.triggers.v2.InvokeFunction)**

Invoke a Cloud Functions function.

Includes only one of the fields `invoke_container`, `invoke_function`, `gateway_websocket_broadcast`, `start_workflow`, `agent_runtime_call`. ||
|| gateway_websocket_broadcast | **[GatewayWebsocketBroadcast](#yandex.cloud.serverless.triggers.v2.GatewayWebsocketBroadcast)**

Broadcast a message to API Gateway WebSocket connections.

Includes only one of the fields `invoke_container`, `invoke_function`, `gateway_websocket_broadcast`, `start_workflow`, `agent_runtime_call`. ||
|| start_workflow | **[StartWorkflow](#yandex.cloud.serverless.triggers.v2.StartWorkflow)**

Start a Workflows workflow.

Includes only one of the fields `invoke_container`, `invoke_function`, `gateway_websocket_broadcast`, `start_workflow`, `agent_runtime_call`. ||
|| agent_runtime_call | **[AgentRuntimeCall](#yandex.cloud.serverless.triggers.v2.AgentRuntimeCall)**

Call an Agent Runtime agent.

Includes only one of the fields `invoke_container`, `invoke_function`, `gateway_websocket_broadcast`, `start_workflow`, `agent_runtime_call`. ||
|| filter | **[Filter](#yandex.cloud.serverless.triggers.v2.Filter)**

Optional filter applied to each event before invoking the target.
If the filter condition evaluates to false, this action is skipped for that event. ||
|| transformer | **[Transformer](#yandex.cloud.serverless.triggers.v2.Transformer)**

Optional transformer applied to the event payload before passing it to the target. ||
|| retry_policy | **[RetryPolicy](#yandex.cloud.serverless.triggers.v2.RetryPolicy)**

Retry policy for failed invocations. Optional.
Not applicable for YMQ triggers - use the queue's Redrive Policy instead. ||
|| dead_letter | **[DeadLetter](#yandex.cloud.serverless.triggers.v2.DeadLetter)**

Dead-letter destination for events that could not be processed after all retries. Optional. ||
|#

## InvokeContainer {#yandex.cloud.serverless.triggers.v2.InvokeContainer}

InvokeContainer invokes a Serverless Containers container.
Supports optional retry with dead-letter on failure.

#|
||Field | Description ||
|| container_id | **string**

Required field. ID of the container to invoke.

The maximum string length in characters is 50. ||
|| path | **string**

HTTP path to invoke on the container. ||
|| service_account_id | **string**

ID of the service account to use for invoking the container. ||
|#

## InvokeFunction {#yandex.cloud.serverless.triggers.v2.InvokeFunction}

InvokeFunction invokes a Cloud Functions function.
Supports optional retry with dead-letter on failure.

#|
||Field | Description ||
|| function_id | **string**

Required field. ID of the function to invoke.

The maximum string length in characters is 50. ||
|| function_tag | **string**

Tag of the function version to invoke. If empty, the latest version is used. ||
|| service_account_id | **string**

ID of the service account to use for invoking the function. ||
|#

## GatewayWebsocketBroadcast {#yandex.cloud.serverless.triggers.v2.GatewayWebsocketBroadcast}

GatewayWebsocketBroadcast broadcasts a message to WebSocket connections via API Gateway.
Fire-and-forget: retry is not supported for broadcast actions.

#|
||Field | Description ||
|| gateway_id | **string**

Required field. ID of the API Gateway.

The maximum string length in characters is 50. ||
|| path | **string**

Required field. WebSocket connection path on the gateway to broadcast to. ||
|| service_account_id | **string**

Required field. ID of the service account with permission to write to WebSocket connections.

The maximum string length in characters is 50. ||
|#

## StartWorkflow {#yandex.cloud.serverless.triggers.v2.StartWorkflow}

StartWorkflow starts a Serverless Workflows workflow.
Supports optional retry with dead-letter on failure.

#|
||Field | Description ||
|| workflow_id | **string**

Required field. ID of the workflow to start.

The maximum string length in characters is 50. ||
|| service_account_id | **string**

ID of the service account to use for starting the workflow. ||
|#

## AgentRuntimeCall {#yandex.cloud.serverless.triggers.v2.AgentRuntimeCall}

#|
||Field | Description ||
|| channel_id | **string**

Required field. ID of the Agent Runtime channel to call.

The maximum string length in characters is 50. ||
|#

## Filter {#yandex.cloud.serverless.triggers.v2.Filter}

Filter defines a condition for skipping events before they reach the action target.

#|
||Field | Description ||
|| jq | **string**

jq expression evaluated against the event payload.
The action is invoked only if the expression returns true.

The maximum string length in characters is 1024.

Includes only one of the fields `jq`. ||
|#

## Transformer {#yandex.cloud.serverless.triggers.v2.Transformer}

Transformer defines how to reshape the event payload before it is passed to the action target.

#|
||Field | Description ||
|| jq | **string**

jq expression applied to the event payload.
The expression result is used as the new payload.

The maximum string length in characters is 65536.

Includes only one of the fields `jq`. ||
|#

## RetryPolicy {#yandex.cloud.serverless.triggers.v2.RetryPolicy}

RetryPolicy defines retry behaviour and dead-letter destination for a failed action invocation.

#|
||Field | Description ||
|| retry_attempts | **int64**

Maximum number of retry attempts.

Acceptable values are 1 to 5, inclusive. ||
|| interval | **[google.protobuf.Duration](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/duration)**

Required field. Time interval between retry attempts. ||
|#

## DeadLetter {#yandex.cloud.serverless.triggers.v2.DeadLetter}

DeadLetter specifies where to deliver events that could not be processed after all retries.

#|
||Field | Description ||
|| dead_letter_queue | **[PutQueueMessage](#yandex.cloud.serverless.triggers.v2.PutQueueMessage)**

Deliver the failed event as a message to a YMQ queue.

Includes only one of the fields `dead_letter_queue`. ||
|#

## PutQueueMessage {#yandex.cloud.serverless.triggers.v2.PutQueueMessage}

PutQueueMessage describes writing a message to a YMQ queue.
Used as a dead-letter delivery mechanism.

#|
||Field | Description ||
|| queue_arn | **string**

Required field. ARN of the queue. ||
|| service_account_id | **string**

Required field. ID of the service account with write access to the queue.

The maximum string length in characters is 50. ||
|| message_attributes | **object** (map<**string**, **string**>)

Constant message attributes attached to every message written to the queue.

The maximum string length in characters for each value is 63. The string length in characters for each key must be 1-63. Each key must match the regular expression ` [a-z][-_0-9a-z]* `. Each value must match the regular expression ` [-_0-9a-z]* `. No more than 64 per resource. ||
|#

## operation.Operation {#yandex.cloud.operation.Operation}

```json
{
  "id": "string",
  "description": "string",
  "created_at": "google.protobuf.Timestamp",
  "created_by": "string",
  "modified_at": "google.protobuf.Timestamp",
  "done": "bool",
  "metadata": "google.protobuf.Any",
  // Includes only one of the fields `error`, `response`
  "error": "google.rpc.Status",
  "response": "google.protobuf.Any"
  // end of the list of possible fields
}
```

An Operation resource. For more information, see [Operation](../../../../../../api-design-guide/concepts/operation.md).

#|
||Field | Description ||
|| id | **string**

ID of the operation. ||
|| description | **string**

Description of the operation. 0-256 characters long. ||
|| created_at | **[google.protobuf.Timestamp](https://developers.google.com/protocol-buffers/docs/reference/google.protobuf#timestamp)**

Creation timestamp. ||
|| created_by | **string**

ID of the user or service account who initiated the operation. ||
|| modified_at | **[google.protobuf.Timestamp](https://developers.google.com/protocol-buffers/docs/reference/google.protobuf#timestamp)**

The time when the Operation resource was last modified. ||
|| done | **bool**

If the value is `false`, it means the operation is still in progress.
If `true`, the operation is completed, and either `error` or `response` is available. ||
|| metadata | **[google.protobuf.Any](https://developers.google.com/protocol-buffers/docs/proto3#any)**

Service-specific metadata associated with the operation.
It typically contains the ID of the target resource that the operation is performed on.
Any method that returns a long-running operation should document the metadata type, if any. ||
|| error | **[google.rpc.Status](https://cloud.google.com/tasks/docs/reference/rpc/google.rpc#status)**

The error result of the operation in case of failure or cancellation.

Includes only one of the fields `error`, `response`.

The operation result.
If `done == false` and there was no failure detected, neither `error` nor `response` is set.
If `done == false` and there was a failure detected, `error` is set.
If `done == true`, exactly one of `error` or `response` is set. ||
|| response | **[google.protobuf.Any](https://developers.google.com/protocol-buffers/docs/proto3#any)**

The normal response of the operation in case of success.
If the original method returns no data on success, such as Delete,
the response is [google.protobuf.Empty](https://developers.google.com/protocol-buffers/docs/reference/google.protobuf#google.protobuf.Empty).
If the original method is the standard Create/Update,
the response should be the target resource of the operation.
Any method that returns a long-running operation should document the response type, if any.

Includes only one of the fields `error`, `response`.

The operation result.
If `done == false` and there was no failure detected, neither `error` nor `response` is set.
If `done == false` and there was a failure detected, `error` is set.
If `done == true`, exactly one of `error` or `response` is set. ||
|#