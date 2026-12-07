---
editable: false
apiPlayground:
  - url: https://serverless-triggers.{{ api-host }}/triggers/v2/triggers/{triggerId}
    method: patch
    path:
      type: object
      properties:
        triggerId:
          description: |-
            **string**
            Required field. ID of the trigger to update.
            To get a trigger ID make a [TriggerService.List](/docs/functions/triggers/api-ref/v2/Trigger/list#List) request.
          type: string
      required:
        - triggerId
      additionalProperties: false
    query: null
    body:
      type: object
      properties:
        updateMask:
          description: |-
            **string** (field-mask)
            A comma-separated names off ALL fields to be updated.
            Only the specified fields will be changed. The others will be left untouched.
            If the field is specified in `` updateMask `` and no value for that field was sent in the request,
            the field's value will be reset to the default. The default value for most fields is null or 0.
            If `` updateMask `` is not sent in the request, all fields' values will be updated.
            Fields specified in the request will be updated to provided values.
            The rest of the fields will be reset to the default.
          type: string
          format: field-mask
        name:
          description: |-
            **string**
            New name for the trigger.
            The name must be unique within the folder.
            Value must match the regular expression ` |[a-z][-a-z0-9]{1,61}[a-z0-9] `.
          pattern: '|[a-z][-a-z0-9]{1,61}[a-z0-9]'
          type: string
        description:
          description: |-
            **string**
            New description of the trigger.
            The maximum string length in characters is 500.
          type: string
        labels:
          description: |-
            **object** (map<**string**, **string**>)
            Trigger labels as `key:value` pairs.
            Existing set of labels is completely replaced by the provided set, so if you just want
            to add or remove a label, request the current set of labels with a [TriggerService.Get](/docs/functions/triggers/api-ref/v2/Trigger/get#Get) request.
            The maximum string length in characters for each value is 63. The string length in characters for each key must be 1-63. Each key must match the regular expression ` [a-z][-_./\@0-9a-z]* `. Each value must match the regular expression ` [-_./\@0-9a-z]* `. No more than 64 per resource.
          type: object
          additionalProperties:
            type: string
            pattern: '[-_./\@0-9a-z]*'
            maxLength: 63
          propertyNames:
            type: string
            pattern: '[a-z][-_./\@0-9a-z]*'
            maxLength: 63
            minLength: 1
          maxProperties: 64
        source:
          description: |-
            **[Source](#yandex.cloud.serverless.triggers.v2.Source)**
            New event source for the trigger.
          $ref: '#/definitions/Source'
        action:
          description: |-
            **[Action](#yandex.cloud.serverless.triggers.v2.Action)**
            New list of actions for the trigger.
          type: array
          items:
            $ref: '#/definitions/Action'
      additionalProperties: false
    definitions:
      Timer:
        type: object
        properties:
          cronExpression:
            description: |-
              **string**
              Required field. Cron expression defining the trigger schedule.
              See http://man7.org/linux/man-pages/man5/crontab.5.html for the format; some limitations apply.
              The maximum string length in characters is 100.
            type: string
          payload:
            description: |-
              **string**
              Payload passed to the invoked target on each firing.
              The maximum string length in characters is 4096.
            type: string
        required:
          - cronExpression
      BatchSettings:
        type: object
        properties:
          maxCount:
            description: |-
              **string** (int64)
              Maximum number of events in a batch.
              At least one of max_count, max_bytes must be greater than 0.
              Acceptable values are 0 to 1000, inclusive.
            type: string
            format: int64
          maxBytes:
            description: |-
              **string** (int64)
              Maximum size of events in a batch.
              Acceptable values are 0 to 65536, inclusive.
            type: string
            format: int64
          cutoff:
            description: |-
              **string** (duration)
              Required field. Maximum time to wait before flushing an incomplete batch.
              Ensures events are never held indefinitely regardless of batch size.
            type: string
            format: duration
        required:
          - cutoff
      YMQ:
        type: object
        properties:
          queueArn:
            description: |-
              **string**
              Required field. ARN of the queue.
            type: string
          serviceAccountId:
            description: |-
              **string**
              Required field. ID of the service account with read access to the queue.
              The maximum string length in characters is 50.
            type: string
          batchSettings:
            description: |-
              **[BatchSettings](#yandex.cloud.serverless.triggers.v2.BatchSettings)**
              Batch settings for reading messages from the queue.
            $ref: '#/definitions/BatchSettings'
          visibilityTimeout:
            description: |-
              **string** (duration)
              Queue visibility timeout override.
            type: string
            format: duration
        required:
          - queueArn
          - serviceAccountId
      YDS:
        type: object
        properties:
          database:
            description: |-
              **string**
              Required field. YDS database path.
            type: string
          stream:
            description: |-
              **string**
              Required field. Name of the data stream to read from.
            type: string
          consumer:
            description: |-
              **string**
              Required field. Name of the data stream consumer.
            type: string
          serviceAccountId:
            description: |-
              **string**
              Required field. ID of the service account with read access to the data stream.
              The maximum string length in characters is 50.
            type: string
          batchSettings:
            description: |-
              **[BatchSettings](#yandex.cloud.serverless.triggers.v2.BatchSettings)**
              Batch settings for reading records from the stream.
            $ref: '#/definitions/BatchSettings'
        required:
          - database
          - stream
          - consumer
          - serviceAccountId
      ObjectStorageBucketSettings:
        type: object
        properties:
          bucketId:
            description: |-
              **string**
              ID of the Object Storage bucket.
              The string length in characters must be 3-63. Value must match the regular expression ` [-.0-9a-zA-Z]* `.
            pattern: '[-.0-9a-zA-Z]*'
            type: string
          serviceAccountId:
            description: |-
              **string**
              Required field. ID of the service account with write access to the bucket.
              The maximum string length in characters is 50.
            type: string
        required:
          - serviceAccountId
      Mail:
        type: object
        properties:
          email:
            description: |-
              **string**
              Email address that receives messages for this trigger.
            type: string
          attachmentsBucket:
            description: |-
              **[ObjectStorageBucketSettings](#yandex.cloud.serverless.triggers.v2.ObjectStorageBucketSettings)**
              Object Storage bucket settings for storing email attachments.
            $ref: '#/definitions/ObjectStorageBucketSettings'
          batchSettings:
            description: |-
              **[BatchSettings](#yandex.cloud.serverless.triggers.v2.BatchSettings)**
              Batch settings for accumulating incoming emails.
            $ref: '#/definitions/BatchSettings'
      BillingBudget:
        type: object
        properties:
          billingAccountId:
            description: |-
              **string**
              Required field. ID of the billing account to monitor.
              The maximum string length in characters is 50.
            type: string
          budgetId:
            description: |-
              **string**
              ID of the budget to monitor. If empty, the trigger fires for any budget in the account.
              The maximum string length in characters is 50.
            type: string
        required:
          - billingAccountId
      Logging:
        type: object
        properties:
          logGroupId:
            description: |-
              **string**
              Required field. ID of the log group to read from.
              The maximum string length in characters is 50.
            type: string
          resourceType:
            description: |-
              **string**
              Resource types to filter log events.
              Each value must match the regular expression ` [a-zA-Z][-a-zA-Z0-9_.]{1,62} `. The maximum number of elements is 100.
            pattern: '[a-zA-Z][-a-zA-Z0-9_.]{1,62}'
            type: array
            items:
              type: string
          resourceId:
            description: |-
              **string**
              Resource IDs to filter log events.
              Each value must match the regular expression ` [a-zA-Z][-a-zA-Z0-9_.]{1,62} `. The maximum number of elements is 100.
            pattern: '[a-zA-Z][-a-zA-Z0-9_.]{1,62}'
            type: array
            items:
              type: string
          streamName:
            description: |-
              **string**
              Stream names to filter log events.
              Each value must match the regular expression ` |[a-z][-a-z0-9]{1,61}[a-z0-9] `. The maximum number of elements is 100.
            pattern: '|[a-z][-a-z0-9]{1,61}[a-z0-9]'
            type: array
            items:
              type: string
          levels:
            description: |-
              **enum** (Level)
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
              May be used to alert about unrecoverable failures and events.
            type: array
            items:
              type: string
              enum:
                - LEVEL_UNSPECIFIED
                - TRACE
                - DEBUG
                - INFO
                - WARN
                - ERROR
                - FATAL
          batchSettings:
            description: |-
              **[BatchSettings](#yandex.cloud.serverless.triggers.v2.BatchSettings)**
              Batch settings for accumulating log events.
            $ref: '#/definitions/BatchSettings'
        required:
          - logGroupId
      ObjectStorage:
        type: object
        properties:
          eventType:
            description: |-
              **enum** (ObjectStorageEventType)
              Event types to listen for. At least one value is required.
              The number of elements must be greater than 0.
              - `OBJECT_STORAGE_EVENT_TYPE_CREATE_OBJECT`: An object was created.
              - `OBJECT_STORAGE_EVENT_TYPE_UPDATE_OBJECT`: An object was updated.
              - `OBJECT_STORAGE_EVENT_TYPE_DELETE_OBJECT`: An object was deleted.
            type: array
            items:
              type: string
              enum:
                - OBJECT_STORAGE_EVENT_TYPE_UNSPECIFIED
                - OBJECT_STORAGE_EVENT_TYPE_CREATE_OBJECT
                - OBJECT_STORAGE_EVENT_TYPE_UPDATE_OBJECT
                - OBJECT_STORAGE_EVENT_TYPE_DELETE_OBJECT
          bucketId:
            description: |-
              **string**
              Required field. ID of the bucket to monitor.
            type: string
          prefix:
            description: |-
              **string**
              Filter events by object key prefix. Optional.
            type: string
          suffix:
            description: |-
              **string**
              Filter events by object key suffix. Optional.
            type: string
          batchSettings:
            description: |-
              **[BatchSettings](#yandex.cloud.serverless.triggers.v2.BatchSettings)**
              Batch settings for accumulating object events.
            $ref: '#/definitions/BatchSettings'
        required:
          - bucketId
      ContainerRegistry:
        type: object
        properties:
          eventType:
            description: |-
              **enum** (ContainerRegistryEventType)
              Event types to listen for. At least one value is required.
              The number of elements must be greater than 0.
              - `CONTAINER_REGISTRY_EVENT_TYPE_CREATE_IMAGE`: An image was created.
              - `CONTAINER_REGISTRY_EVENT_TYPE_DELETE_IMAGE`: An image was deleted.
              - `CONTAINER_REGISTRY_EVENT_TYPE_CREATE_IMAGE_TAG`: An image tag was created.
              - `CONTAINER_REGISTRY_EVENT_TYPE_DELETE_IMAGE_TAG`: An image tag was deleted.
            type: array
            items:
              type: string
              enum:
                - CONTAINER_REGISTRY_EVENT_TYPE_UNSPECIFIED
                - CONTAINER_REGISTRY_EVENT_TYPE_CREATE_IMAGE
                - CONTAINER_REGISTRY_EVENT_TYPE_DELETE_IMAGE
                - CONTAINER_REGISTRY_EVENT_TYPE_CREATE_IMAGE_TAG
                - CONTAINER_REGISTRY_EVENT_TYPE_DELETE_IMAGE_TAG
          registryId:
            description: |-
              **string**
              Required field. ID of the registry to monitor.
            type: string
          imageName:
            description: |-
              **string**
              Filter events by image name. Optional.
            type: string
          tag:
            description: |-
              **string**
              Filter events by image tag. Optional.
            type: string
          batchSettings:
            description: |-
              **[BatchSettings](#yandex.cloud.serverless.triggers.v2.BatchSettings)**
              Batch settings for accumulating registry events.
            $ref: '#/definitions/BatchSettings'
        required:
          - registryId
      IoTMessage:
        type: object
        properties:
          registryId:
            description: |-
              **string**
              Required field. ID of the IoT Core registry.
            type: string
          deviceId:
            description: |-
              **string**
              ID of the IoT Core device in the registry.
            type: string
          mqttTopic:
            description: |-
              **string**
              MQTT topic whose messages activate the trigger.
            type: string
          batchSettings:
            description: |-
              **[BatchSettings](#yandex.cloud.serverless.triggers.v2.BatchSettings)**
              Batch settings for processing events.
            $ref: '#/definitions/BatchSettings'
        required:
          - registryId
      IoTBrokerMessage:
        type: object
        properties:
          brokerId:
            description: |-
              **string**
              Required field. ID of the IoT Core broker.
            type: string
          mqttTopic:
            description: |-
              **string**
              MQTT topic whose messages activate the trigger.
            type: string
          batchSettings:
            description: |-
              **[BatchSettings](#yandex.cloud.serverless.triggers.v2.BatchSettings)**
              Batch settings for processing events.
            $ref: '#/definitions/BatchSettings'
        required:
          - brokerId
      TelegramMessage:
        type: object
        properties:
          botToken:
            description: |-
              **string**
              input only, always empty in output.
              Required on Create; on Update, changing it re-registers the webhook.
            type: string
          allowedUpdates:
            description: |-
              **string**
              Types of Telegram updates to receive. Optional, default is ["message"].
            type: array
            items:
              type: string
          force:
            description: |-
              **boolean**
              input only. Overwrite a webhook the bot already has set to a different URL,
              instead of failing with "webhook already in use". If the webhook already
              points to this trigger, force does nothing - the existing webhook is kept.
            type: boolean
      YandexMessenger:
        type: object
        properties:
          oauthToken:
            description: |-
              **string**
              OAuth token of the Yandex Messenger bot.
              input only, always empty in output.
              Required on Create; on Update, changing it re-registers the webhook.
            type: string
          force:
            description: |-
              **boolean**
              input only. Overwrite a webhook the bot already has set to a different URL,
              instead of failing with "webhook already in use". If the webhook already
              points to this trigger, force does nothing - the existing webhook is kept.
            type: boolean
          botId:
            description: |-
              **string**
              ID of the bot the token belongs to. output only.
            type: string
          botLogin:
            description: |-
              **string**
              Login of the bot the token belongs to. output only.
            type: string
          botDisplayName:
            description: |-
              **string**
              Display name of the bot the token belongs to. output only.
            type: string
      MaxMessage:
        type: object
        properties:
          botToken:
            description: |-
              **string**
              Input only, always empty in output.
              Required on Create; on Update, changing it re-registers the subscription.
            type: string
          updateTypes:
            description: |-
              **string**
              Types of MAX updates to receive. Optional, default is ["message_created"].
            type: array
            items:
              type: string
          force:
            description: |-
              **boolean**
              Input only. Delete all existing webhook subscriptions before registering this trigger.
              Without force, registration fails if any subscription uses a different URL.
            type: boolean
      YandexForms:
        type: object
        properties:
          surveyId:
            description: |-
              **string**
              Required field. ID of the Yandex Form to receive submitted responses from.
              Value must match the regular expression ` [a-fA-F0-9]{24} `.
            pattern: '[a-fA-F0-9]{24}'
            type: string
          oauthToken:
            description: |-
              **string**
              OAuth token of a user with permission to modify the form's integration settings.
              Input only, always empty in output.
              Required on Create; on Update, changing it replaces the token used to manage the HTTP integration.
            type: string
          organizationId:
            description: |-
              **string**
              ID of the Yandex 360 for Business organization.
              Includes only one of the fields `organizationId`, `cloudOrganizationId`.
              Organization that owns the form. Exactly one organization ID must be specified.
            type: string
          cloudOrganizationId:
            description: |-
              **string**
              ID of the Yandex Identity Hub organization.
              Includes only one of the fields `organizationId`, `cloudOrganizationId`.
              Organization that owns the form. Exactly one organization ID must be specified.
            type: string
        required:
          - surveyId
        oneOf:
          - required:
              - organizationId
          - required:
              - cloudOrganizationId
      VkMessenger:
        type: object
        properties:
          botToken:
            description: |-
              **string**
              Access token of the VK community.
              Input only, always empty in output. Required on Create.
              On Update, a token for another community registers a new callback server.
            type: string
          events:
            description: |-
              **string**
              Types of VK events to receive. Optional, default is ["message_new"].
              Order is not significant. Updating this to an empty list restores the default.
            type: array
            items:
              type: string
      Source:
        type: object
        properties:
          timer:
            description: |-
              **[Timer](#yandex.cloud.serverless.triggers.v2.Timer)**
              Timer source: fires on a cron schedule.
              Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billingBudget`, `logging`, `objectStorage`, `containerRegistry`, `iotMessage`, `iotBrokerMessage`, `telegramMessage`, `yandexMessenger`, `maxMessage`, `yandexForms`, `vkMessenger`.
            $ref: '#/definitions/Timer'
          ymq:
            description: |-
              **[YMQ](#yandex.cloud.serverless.triggers.v2.YMQ)**
              YMQ source: fires on messages in a Yandex Message Queue.
              Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billingBudget`, `logging`, `objectStorage`, `containerRegistry`, `iotMessage`, `iotBrokerMessage`, `telegramMessage`, `yandexMessenger`, `maxMessage`, `yandexForms`, `vkMessenger`.
            $ref: '#/definitions/YMQ'
          yds:
            description: |-
              **[YDS](#yandex.cloud.serverless.triggers.v2.YDS)**
              YDS source: fires on records in a Yandex Data Streams stream.
              Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billingBudget`, `logging`, `objectStorage`, `containerRegistry`, `iotMessage`, `iotBrokerMessage`, `telegramMessage`, `yandexMessenger`, `maxMessage`, `yandexForms`, `vkMessenger`.
            $ref: '#/definitions/YDS'
          mail:
            description: |-
              **[Mail](#yandex.cloud.serverless.triggers.v2.Mail)**
              Mail source: fires on incoming emails.
              Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billingBudget`, `logging`, `objectStorage`, `containerRegistry`, `iotMessage`, `iotBrokerMessage`, `telegramMessage`, `yandexMessenger`, `maxMessage`, `yandexForms`, `vkMessenger`.
            $ref: '#/definitions/Mail'
          billingBudget:
            description: |-
              **[BillingBudget](#yandex.cloud.serverless.triggers.v2.BillingBudget)**
              Billing budget source: fires when a budget threshold is reached.
              Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billingBudget`, `logging`, `objectStorage`, `containerRegistry`, `iotMessage`, `iotBrokerMessage`, `telegramMessage`, `yandexMessenger`, `maxMessage`, `yandexForms`, `vkMessenger`.
            $ref: '#/definitions/BillingBudget'
          logging:
            description: |-
              **[Logging](#yandex.cloud.serverless.triggers.v2.Logging)**
              Logging source: fires on matching log events.
              Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billingBudget`, `logging`, `objectStorage`, `containerRegistry`, `iotMessage`, `iotBrokerMessage`, `telegramMessage`, `yandexMessenger`, `maxMessage`, `yandexForms`, `vkMessenger`.
            $ref: '#/definitions/Logging'
          objectStorage:
            description: |-
              **[ObjectStorage](#yandex.cloud.serverless.triggers.v2.ObjectStorage)**
              Object Storage source: fires on object events in a bucket.
              Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billingBudget`, `logging`, `objectStorage`, `containerRegistry`, `iotMessage`, `iotBrokerMessage`, `telegramMessage`, `yandexMessenger`, `maxMessage`, `yandexForms`, `vkMessenger`.
            $ref: '#/definitions/ObjectStorage'
          containerRegistry:
            description: |-
              **[ContainerRegistry](#yandex.cloud.serverless.triggers.v2.ContainerRegistry)**
              Container Registry source: fires on image and tag events.
              Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billingBudget`, `logging`, `objectStorage`, `containerRegistry`, `iotMessage`, `iotBrokerMessage`, `telegramMessage`, `yandexMessenger`, `maxMessage`, `yandexForms`, `vkMessenger`.
            $ref: '#/definitions/ContainerRegistry'
          iotMessage:
            description: |-
              **[IoTMessage](#yandex.cloud.serverless.triggers.v2.IoTMessage)**
              IoT Core source: fires on matching IoT Core messages.
              Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billingBudget`, `logging`, `objectStorage`, `containerRegistry`, `iotMessage`, `iotBrokerMessage`, `telegramMessage`, `yandexMessenger`, `maxMessage`, `yandexForms`, `vkMessenger`.
            $ref: '#/definitions/IoTMessage'
          iotBrokerMessage:
            description: |-
              **[IoTBrokerMessage](#yandex.cloud.serverless.triggers.v2.IoTBrokerMessage)**
              IoT Core Broker source: fires on matching IoT Core Broker messages.
              Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billingBudget`, `logging`, `objectStorage`, `containerRegistry`, `iotMessage`, `iotBrokerMessage`, `telegramMessage`, `yandexMessenger`, `maxMessage`, `yandexForms`, `vkMessenger`.
            $ref: '#/definitions/IoTBrokerMessage'
          telegramMessage:
            description: |-
              **[TelegramMessage](#yandex.cloud.serverless.triggers.v2.TelegramMessage)**
              Telegram source: fires on Telegram bot updates.
              Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billingBudget`, `logging`, `objectStorage`, `containerRegistry`, `iotMessage`, `iotBrokerMessage`, `telegramMessage`, `yandexMessenger`, `maxMessage`, `yandexForms`, `vkMessenger`.
            $ref: '#/definitions/TelegramMessage'
          yandexMessenger:
            description: |-
              **[YandexMessenger](#yandex.cloud.serverless.triggers.v2.YandexMessenger)**
              Yandex Messenger source: fires on Yandex Messenger bot updates.
              Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billingBudget`, `logging`, `objectStorage`, `containerRegistry`, `iotMessage`, `iotBrokerMessage`, `telegramMessage`, `yandexMessenger`, `maxMessage`, `yandexForms`, `vkMessenger`.
            $ref: '#/definitions/YandexMessenger'
          maxMessage:
            description: |-
              **[MaxMessage](#yandex.cloud.serverless.triggers.v2.MaxMessage)**
              MAX source: fires on MAX bot updates.
              Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billingBudget`, `logging`, `objectStorage`, `containerRegistry`, `iotMessage`, `iotBrokerMessage`, `telegramMessage`, `yandexMessenger`, `maxMessage`, `yandexForms`, `vkMessenger`.
            $ref: '#/definitions/MaxMessage'
          yandexForms:
            description: |-
              **[YandexForms](#yandex.cloud.serverless.triggers.v2.YandexForms)**
              Yandex Forms source: fires when a response is submitted to a form.
              Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billingBudget`, `logging`, `objectStorage`, `containerRegistry`, `iotMessage`, `iotBrokerMessage`, `telegramMessage`, `yandexMessenger`, `maxMessage`, `yandexForms`, `vkMessenger`.
            $ref: '#/definitions/YandexForms'
          vkMessenger:
            description: |-
              **[VkMessenger](#yandex.cloud.serverless.triggers.v2.VkMessenger)**
              VK source: fires on VK community Callback API events.
              Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billingBudget`, `logging`, `objectStorage`, `containerRegistry`, `iotMessage`, `iotBrokerMessage`, `telegramMessage`, `yandexMessenger`, `maxMessage`, `yandexForms`, `vkMessenger`.
            $ref: '#/definitions/VkMessenger'
        oneOf:
          - required:
              - timer
          - required:
              - ymq
          - required:
              - yds
          - required:
              - mail
          - required:
              - billingBudget
          - required:
              - logging
          - required:
              - objectStorage
          - required:
              - containerRegistry
          - required:
              - iotMessage
          - required:
              - iotBrokerMessage
          - required:
              - telegramMessage
          - required:
              - yandexMessenger
          - required:
              - maxMessage
          - required:
              - yandexForms
          - required:
              - vkMessenger
      InvokeContainer:
        type: object
        properties:
          containerId:
            description: |-
              **string**
              Required field. ID of the container to invoke.
              The maximum string length in characters is 50.
            type: string
          path:
            description: |-
              **string**
              HTTP path to invoke on the container.
            type: string
          serviceAccountId:
            description: |-
              **string**
              ID of the service account to use for invoking the container.
            type: string
        required:
          - containerId
      InvokeFunction:
        type: object
        properties:
          functionId:
            description: |-
              **string**
              Required field. ID of the function to invoke.
              The maximum string length in characters is 50.
            type: string
          functionTag:
            description: |-
              **string**
              Tag of the function version to invoke. If empty, the latest version is used.
            type: string
          serviceAccountId:
            description: |-
              **string**
              ID of the service account to use for invoking the function.
            type: string
        required:
          - functionId
      GatewayWebsocketBroadcast:
        type: object
        properties:
          gatewayId:
            description: |-
              **string**
              Required field. ID of the API Gateway.
              The maximum string length in characters is 50.
            type: string
          path:
            description: |-
              **string**
              Required field. WebSocket connection path on the gateway to broadcast to.
            type: string
          serviceAccountId:
            description: |-
              **string**
              Required field. ID of the service account with permission to write to WebSocket connections.
              The maximum string length in characters is 50.
            type: string
        required:
          - gatewayId
          - path
          - serviceAccountId
      StartWorkflow:
        type: object
        properties:
          workflowId:
            description: |-
              **string**
              Required field. ID of the workflow to start.
              The maximum string length in characters is 50.
            type: string
          serviceAccountId:
            description: |-
              **string**
              ID of the service account to use for starting the workflow.
            type: string
        required:
          - workflowId
      AgentRuntimeCall:
        type: object
        properties:
          channelId:
            description: |-
              **string**
              Required field. ID of the Agent Runtime channel to call.
              The maximum string length in characters is 50.
            type: string
        required:
          - channelId
      Filter:
        type: object
        properties:
          jq:
            description: |-
              **string**
              jq expression evaluated against the event payload.
              The action is invoked only if the expression returns true.
              The maximum string length in characters is 1024.
              Includes only one of the fields `jq`.
            type: string
        oneOf:
          - required:
              - jq
      Transformer:
        type: object
        properties:
          jq:
            description: |-
              **string**
              jq expression applied to the event payload.
              The expression result is used as the new payload.
              The maximum string length in characters is 65536.
              Includes only one of the fields `jq`.
            type: string
        oneOf:
          - required:
              - jq
      RetryPolicy:
        type: object
        properties:
          retryAttempts:
            description: |-
              **string** (int64)
              Maximum number of retry attempts.
              Acceptable values are 1 to 5, inclusive.
            type: string
            format: int64
          interval:
            description: |-
              **string** (duration)
              Required field. Time interval between retry attempts.
            type: string
            format: duration
        required:
          - interval
      PutQueueMessage:
        type: object
        properties:
          queueArn:
            description: |-
              **string**
              Required field. ARN of the queue.
            type: string
          serviceAccountId:
            description: |-
              **string**
              Required field. ID of the service account with write access to the queue.
              The maximum string length in characters is 50.
            type: string
          messageAttributes:
            description: |-
              **object** (map<**string**, **string**>)
              Constant message attributes attached to every message written to the queue.
              The maximum string length in characters for each value is 63. The string length in characters for each key must be 1-63. Each key must match the regular expression ` [a-z][-_0-9a-z]* `. Each value must match the regular expression ` [-_0-9a-z]* `. No more than 64 per resource.
            type: object
            additionalProperties:
              type: string
              pattern: '[-_0-9a-z]*'
              maxLength: 63
            propertyNames:
              type: string
              pattern: '[a-z][-_0-9a-z]*'
              maxLength: 63
              minLength: 1
            maxProperties: 64
        required:
          - queueArn
          - serviceAccountId
      DeadLetter:
        type: object
        properties:
          deadLetterQueue:
            description: |-
              **[PutQueueMessage](#yandex.cloud.serverless.triggers.v2.PutQueueMessage)**
              Deliver the failed event as a message to a YMQ queue.
              Includes only one of the fields `deadLetterQueue`.
            $ref: '#/definitions/PutQueueMessage'
        oneOf:
          - required:
              - deadLetterQueue
      Action:
        type: object
        properties:
          invokeContainer:
            description: |-
              **[InvokeContainer](#yandex.cloud.serverless.triggers.v2.InvokeContainer)**
              Invoke a Serverless Containers container.
              Includes only one of the fields `invokeContainer`, `invokeFunction`, `gatewayWebsocketBroadcast`, `startWorkflow`, `agentRuntimeCall`.
            $ref: '#/definitions/InvokeContainer'
          invokeFunction:
            description: |-
              **[InvokeFunction](#yandex.cloud.serverless.triggers.v2.InvokeFunction)**
              Invoke a Cloud Functions function.
              Includes only one of the fields `invokeContainer`, `invokeFunction`, `gatewayWebsocketBroadcast`, `startWorkflow`, `agentRuntimeCall`.
            $ref: '#/definitions/InvokeFunction'
          gatewayWebsocketBroadcast:
            description: |-
              **[GatewayWebsocketBroadcast](#yandex.cloud.serverless.triggers.v2.GatewayWebsocketBroadcast)**
              Broadcast a message to API Gateway WebSocket connections.
              Includes only one of the fields `invokeContainer`, `invokeFunction`, `gatewayWebsocketBroadcast`, `startWorkflow`, `agentRuntimeCall`.
            $ref: '#/definitions/GatewayWebsocketBroadcast'
          startWorkflow:
            description: |-
              **[StartWorkflow](#yandex.cloud.serverless.triggers.v2.StartWorkflow)**
              Start a Workflows workflow.
              Includes only one of the fields `invokeContainer`, `invokeFunction`, `gatewayWebsocketBroadcast`, `startWorkflow`, `agentRuntimeCall`.
            $ref: '#/definitions/StartWorkflow'
          agentRuntimeCall:
            description: |-
              **[AgentRuntimeCall](#yandex.cloud.serverless.triggers.v2.AgentRuntimeCall)**
              Call an Agent Runtime agent.
              Includes only one of the fields `invokeContainer`, `invokeFunction`, `gatewayWebsocketBroadcast`, `startWorkflow`, `agentRuntimeCall`.
            $ref: '#/definitions/AgentRuntimeCall'
          filter:
            description: |-
              **[Filter](#yandex.cloud.serverless.triggers.v2.Filter)**
              Optional filter applied to each event before invoking the target.
              If the filter condition evaluates to false, this action is skipped for that event.
            $ref: '#/definitions/Filter'
          transformer:
            description: |-
              **[Transformer](#yandex.cloud.serverless.triggers.v2.Transformer)**
              Optional transformer applied to the event payload before passing it to the target.
            $ref: '#/definitions/Transformer'
          retryPolicy:
            description: |-
              **[RetryPolicy](#yandex.cloud.serverless.triggers.v2.RetryPolicy)**
              Retry policy for failed invocations. Optional.
              Not applicable for YMQ triggers - use the queue's Redrive Policy instead.
            $ref: '#/definitions/RetryPolicy'
          deadLetter:
            description: |-
              **[DeadLetter](#yandex.cloud.serverless.triggers.v2.DeadLetter)**
              Dead-letter destination for events that could not be processed after all retries. Optional.
            $ref: '#/definitions/DeadLetter'
        oneOf:
          - required:
              - invokeContainer
          - required:
              - invokeFunction
          - required:
              - gatewayWebsocketBroadcast
          - required:
              - startWorkflow
          - required:
              - agentRuntimeCall
alternate:
  - href: en/serverless-containers/triggers/api-ref/v2/Trigger/update.md
    type: text/markdown
    title: Markdown version
---

# Cloud Functions Triggers Service, REST: Trigger.Update

Updates the specified trigger.

## HTTP request

```
PATCH https://serverless-triggers.{{ api-host }}/triggers/v2/triggers/{triggerId}
```

## Path parameters

#|
||Field | Description ||
|| triggerId | **string**

Required field. ID of the trigger to update.
To get a trigger ID make a [TriggerService.List](/docs/functions/triggers/api-ref/v2/Trigger/list#List) request. ||
|#

## Body parameters {#yandex.cloud.serverless.triggers.v2.UpdateTriggerRequest}

```json
{
  "updateMask": "string",
  "name": "string",
  "description": "string",
  "labels": "object",
  "source": {
    // Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billingBudget`, `logging`, `objectStorage`, `containerRegistry`, `iotMessage`, `iotBrokerMessage`, `telegramMessage`, `yandexMessenger`, `maxMessage`, `yandexForms`, `vkMessenger`
    "timer": {
      "cronExpression": "string",
      "payload": "string"
    },
    "ymq": {
      "queueArn": "string",
      "serviceAccountId": "string",
      "batchSettings": {
        "maxCount": "string",
        "maxBytes": "string",
        "cutoff": "string"
      },
      "visibilityTimeout": "string"
    },
    "yds": {
      "database": "string",
      "stream": "string",
      "consumer": "string",
      "serviceAccountId": "string",
      "batchSettings": {
        "maxCount": "string",
        "maxBytes": "string",
        "cutoff": "string"
      }
    },
    "mail": {
      "email": "string",
      "attachmentsBucket": {
        "bucketId": "string",
        "serviceAccountId": "string"
      },
      "batchSettings": {
        "maxCount": "string",
        "maxBytes": "string",
        "cutoff": "string"
      }
    },
    "billingBudget": {
      "billingAccountId": "string",
      "budgetId": "string"
    },
    "logging": {
      "logGroupId": "string",
      "resourceType": [
        "string"
      ],
      "resourceId": [
        "string"
      ],
      "streamName": [
        "string"
      ],
      "levels": [
        "string"
      ],
      "batchSettings": {
        "maxCount": "string",
        "maxBytes": "string",
        "cutoff": "string"
      }
    },
    "objectStorage": {
      "eventType": [
        "string"
      ],
      "bucketId": "string",
      "prefix": "string",
      "suffix": "string",
      "batchSettings": {
        "maxCount": "string",
        "maxBytes": "string",
        "cutoff": "string"
      }
    },
    "containerRegistry": {
      "eventType": [
        "string"
      ],
      "registryId": "string",
      "imageName": "string",
      "tag": "string",
      "batchSettings": {
        "maxCount": "string",
        "maxBytes": "string",
        "cutoff": "string"
      }
    },
    "iotMessage": {
      "registryId": "string",
      "deviceId": "string",
      "mqttTopic": "string",
      "batchSettings": {
        "maxCount": "string",
        "maxBytes": "string",
        "cutoff": "string"
      }
    },
    "iotBrokerMessage": {
      "brokerId": "string",
      "mqttTopic": "string",
      "batchSettings": {
        "maxCount": "string",
        "maxBytes": "string",
        "cutoff": "string"
      }
    },
    "telegramMessage": {
      "botToken": "string",
      "allowedUpdates": [
        "string"
      ],
      "force": "boolean"
    },
    "yandexMessenger": {
      "oauthToken": "string",
      "force": "boolean",
      "botId": "string",
      "botLogin": "string",
      "botDisplayName": "string"
    },
    "maxMessage": {
      "botToken": "string",
      "updateTypes": [
        "string"
      ],
      "force": "boolean"
    },
    "yandexForms": {
      "surveyId": "string",
      "oauthToken": "string",
      // Includes only one of the fields `organizationId`, `cloudOrganizationId`
      "organizationId": "string",
      "cloudOrganizationId": "string"
      // end of the list of possible fields
    },
    "vkMessenger": {
      "botToken": "string",
      "events": [
        "string"
      ]
    }
    // end of the list of possible fields
  },
  "action": [
    {
      // Includes only one of the fields `invokeContainer`, `invokeFunction`, `gatewayWebsocketBroadcast`, `startWorkflow`, `agentRuntimeCall`
      "invokeContainer": {
        "containerId": "string",
        "path": "string",
        "serviceAccountId": "string"
      },
      "invokeFunction": {
        "functionId": "string",
        "functionTag": "string",
        "serviceAccountId": "string"
      },
      "gatewayWebsocketBroadcast": {
        "gatewayId": "string",
        "path": "string",
        "serviceAccountId": "string"
      },
      "startWorkflow": {
        "workflowId": "string",
        "serviceAccountId": "string"
      },
      "agentRuntimeCall": {
        "channelId": "string"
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
      "retryPolicy": {
        "retryAttempts": "string",
        "interval": "string"
      },
      "deadLetter": {
        // Includes only one of the fields `deadLetterQueue`
        "deadLetterQueue": {
          "queueArn": "string",
          "serviceAccountId": "string",
          "messageAttributes": "object"
        }
        // end of the list of possible fields
      }
    }
  ]
}
```

#|
||Field | Description ||
|| updateMask | **string** (field-mask)

A comma-separated names off ALL fields to be updated.
Only the specified fields will be changed. The others will be left untouched.
If the field is specified in `` updateMask `` and no value for that field was sent in the request,
the field's value will be reset to the default. The default value for most fields is null or 0.

If `` updateMask `` is not sent in the request, all fields' values will be updated.
Fields specified in the request will be updated to provided values.
The rest of the fields will be reset to the default. ||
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
to add or remove a label, request the current set of labels with a [TriggerService.Get](/docs/functions/triggers/api-ref/v2/Trigger/get#Get) request.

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

Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billingBudget`, `logging`, `objectStorage`, `containerRegistry`, `iotMessage`, `iotBrokerMessage`, `telegramMessage`, `yandexMessenger`, `maxMessage`, `yandexForms`, `vkMessenger`. ||
|| ymq | **[YMQ](#yandex.cloud.serverless.triggers.v2.YMQ)**

YMQ source: fires on messages in a Yandex Message Queue.

Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billingBudget`, `logging`, `objectStorage`, `containerRegistry`, `iotMessage`, `iotBrokerMessage`, `telegramMessage`, `yandexMessenger`, `maxMessage`, `yandexForms`, `vkMessenger`. ||
|| yds | **[YDS](#yandex.cloud.serverless.triggers.v2.YDS)**

YDS source: fires on records in a Yandex Data Streams stream.

Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billingBudget`, `logging`, `objectStorage`, `containerRegistry`, `iotMessage`, `iotBrokerMessage`, `telegramMessage`, `yandexMessenger`, `maxMessage`, `yandexForms`, `vkMessenger`. ||
|| mail | **[Mail](#yandex.cloud.serverless.triggers.v2.Mail)**

Mail source: fires on incoming emails.

Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billingBudget`, `logging`, `objectStorage`, `containerRegistry`, `iotMessage`, `iotBrokerMessage`, `telegramMessage`, `yandexMessenger`, `maxMessage`, `yandexForms`, `vkMessenger`. ||
|| billingBudget | **[BillingBudget](#yandex.cloud.serverless.triggers.v2.BillingBudget)**

Billing budget source: fires when a budget threshold is reached.

Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billingBudget`, `logging`, `objectStorage`, `containerRegistry`, `iotMessage`, `iotBrokerMessage`, `telegramMessage`, `yandexMessenger`, `maxMessage`, `yandexForms`, `vkMessenger`. ||
|| logging | **[Logging](#yandex.cloud.serverless.triggers.v2.Logging)**

Logging source: fires on matching log events.

Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billingBudget`, `logging`, `objectStorage`, `containerRegistry`, `iotMessage`, `iotBrokerMessage`, `telegramMessage`, `yandexMessenger`, `maxMessage`, `yandexForms`, `vkMessenger`. ||
|| objectStorage | **[ObjectStorage](#yandex.cloud.serverless.triggers.v2.ObjectStorage)**

Object Storage source: fires on object events in a bucket.

Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billingBudget`, `logging`, `objectStorage`, `containerRegistry`, `iotMessage`, `iotBrokerMessage`, `telegramMessage`, `yandexMessenger`, `maxMessage`, `yandexForms`, `vkMessenger`. ||
|| containerRegistry | **[ContainerRegistry](#yandex.cloud.serverless.triggers.v2.ContainerRegistry)**

Container Registry source: fires on image and tag events.

Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billingBudget`, `logging`, `objectStorage`, `containerRegistry`, `iotMessage`, `iotBrokerMessage`, `telegramMessage`, `yandexMessenger`, `maxMessage`, `yandexForms`, `vkMessenger`. ||
|| iotMessage | **[IoTMessage](#yandex.cloud.serverless.triggers.v2.IoTMessage)**

IoT Core source: fires on matching IoT Core messages.

Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billingBudget`, `logging`, `objectStorage`, `containerRegistry`, `iotMessage`, `iotBrokerMessage`, `telegramMessage`, `yandexMessenger`, `maxMessage`, `yandexForms`, `vkMessenger`. ||
|| iotBrokerMessage | **[IoTBrokerMessage](#yandex.cloud.serverless.triggers.v2.IoTBrokerMessage)**

IoT Core Broker source: fires on matching IoT Core Broker messages.

Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billingBudget`, `logging`, `objectStorage`, `containerRegistry`, `iotMessage`, `iotBrokerMessage`, `telegramMessage`, `yandexMessenger`, `maxMessage`, `yandexForms`, `vkMessenger`. ||
|| telegramMessage | **[TelegramMessage](#yandex.cloud.serverless.triggers.v2.TelegramMessage)**

Telegram source: fires on Telegram bot updates.

Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billingBudget`, `logging`, `objectStorage`, `containerRegistry`, `iotMessage`, `iotBrokerMessage`, `telegramMessage`, `yandexMessenger`, `maxMessage`, `yandexForms`, `vkMessenger`. ||
|| yandexMessenger | **[YandexMessenger](#yandex.cloud.serverless.triggers.v2.YandexMessenger)**

Yandex Messenger source: fires on Yandex Messenger bot updates.

Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billingBudget`, `logging`, `objectStorage`, `containerRegistry`, `iotMessage`, `iotBrokerMessage`, `telegramMessage`, `yandexMessenger`, `maxMessage`, `yandexForms`, `vkMessenger`. ||
|| maxMessage | **[MaxMessage](#yandex.cloud.serverless.triggers.v2.MaxMessage)**

MAX source: fires on MAX bot updates.

Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billingBudget`, `logging`, `objectStorage`, `containerRegistry`, `iotMessage`, `iotBrokerMessage`, `telegramMessage`, `yandexMessenger`, `maxMessage`, `yandexForms`, `vkMessenger`. ||
|| yandexForms | **[YandexForms](#yandex.cloud.serverless.triggers.v2.YandexForms)**

Yandex Forms source: fires when a response is submitted to a form.

Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billingBudget`, `logging`, `objectStorage`, `containerRegistry`, `iotMessage`, `iotBrokerMessage`, `telegramMessage`, `yandexMessenger`, `maxMessage`, `yandexForms`, `vkMessenger`. ||
|| vkMessenger | **[VkMessenger](#yandex.cloud.serverless.triggers.v2.VkMessenger)**

VK source: fires on VK community Callback API events.

Includes only one of the fields `timer`, `ymq`, `yds`, `mail`, `billingBudget`, `logging`, `objectStorage`, `containerRegistry`, `iotMessage`, `iotBrokerMessage`, `telegramMessage`, `yandexMessenger`, `maxMessage`, `yandexForms`, `vkMessenger`. ||
|#

## Timer {#yandex.cloud.serverless.triggers.v2.Timer}

Timer fires on a schedule defined by a cron expression.
One invocation is produced per schedule tick; batching does not apply.

#|
||Field | Description ||
|| cronExpression | **string**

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
|| queueArn | **string**

Required field. ARN of the queue. ||
|| serviceAccountId | **string**

Required field. ID of the service account with read access to the queue.

The maximum string length in characters is 50. ||
|| batchSettings | **[BatchSettings](#yandex.cloud.serverless.triggers.v2.BatchSettings)**

Batch settings for reading messages from the queue. ||
|| visibilityTimeout | **string** (duration)

Queue visibility timeout override. ||
|#

## BatchSettings {#yandex.cloud.serverless.triggers.v2.BatchSettings}

BatchSettings controls when accumulated events are flushed as a single batch to the target.
A batch is sent when either the size or the cutoff condition is met first.

#|
||Field | Description ||
|| maxCount | **string** (int64)

Maximum number of events in a batch.
At least one of max_count, max_bytes must be greater than 0.

Acceptable values are 0 to 1000, inclusive. ||
|| maxBytes | **string** (int64)

Maximum size of events in a batch.

Acceptable values are 0 to 65536, inclusive. ||
|| cutoff | **string** (duration)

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
|| serviceAccountId | **string**

Required field. ID of the service account with read access to the data stream.

The maximum string length in characters is 50. ||
|| batchSettings | **[BatchSettings](#yandex.cloud.serverless.triggers.v2.BatchSettings)**

Batch settings for reading records from the stream. ||
|#

## Mail {#yandex.cloud.serverless.triggers.v2.Mail}

Mail triggers on incoming emails sent to the trigger's dedicated address.
Retry and dead-letter settings are configured on the Action.

#|
||Field | Description ||
|| email | **string**

Email address that receives messages for this trigger. ||
|| attachmentsBucket | **[ObjectStorageBucketSettings](#yandex.cloud.serverless.triggers.v2.ObjectStorageBucketSettings)**

Object Storage bucket settings for storing email attachments. ||
|| batchSettings | **[BatchSettings](#yandex.cloud.serverless.triggers.v2.BatchSettings)**

Batch settings for accumulating incoming emails. ||
|#

## ObjectStorageBucketSettings {#yandex.cloud.serverless.triggers.v2.ObjectStorageBucketSettings}

ObjectStorageBucketSettings specifies an Object Storage bucket and the credentials to access it.

#|
||Field | Description ||
|| bucketId | **string**

ID of the Object Storage bucket.

The string length in characters must be 3-63. Value must match the regular expression ` [-.0-9a-zA-Z]* `. ||
|| serviceAccountId | **string**

Required field. ID of the service account with write access to the bucket.

The maximum string length in characters is 50. ||
|#

## BillingBudget {#yandex.cloud.serverless.triggers.v2.BillingBudget}

BillingBudget triggers when a billing budget threshold is reached.

#|
||Field | Description ||
|| billingAccountId | **string**

Required field. ID of the billing account to monitor.

The maximum string length in characters is 50. ||
|| budgetId | **string**

ID of the budget to monitor. If empty, the trigger fires for any budget in the account.

The maximum string length in characters is 50. ||
|#

## Logging {#yandex.cloud.serverless.triggers.v2.Logging}

Logging triggers on log events matching the specified filters.

#|
||Field | Description ||
|| logGroupId | **string**

Required field. ID of the log group to read from.

The maximum string length in characters is 50. ||
|| resourceType[] | **string**

Resource types to filter log events.

Each value must match the regular expression ` [a-zA-Z][-a-zA-Z0-9_.]{1,62} `. The maximum number of elements is 100. ||
|| resourceId[] | **string**

Resource IDs to filter log events.

Each value must match the regular expression ` [a-zA-Z][-a-zA-Z0-9_.]{1,62} `. The maximum number of elements is 100. ||
|| streamName[] | **string**

Stream names to filter log events.

Each value must match the regular expression ``` |[a-z][-a-z0-9]{1,61}[a-z0-9] ```. The maximum number of elements is 100. ||
|| levels[] | **enum** (Level)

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
|| batchSettings | **[BatchSettings](#yandex.cloud.serverless.triggers.v2.BatchSettings)**

Batch settings for accumulating log events. ||
|#

## ObjectStorage {#yandex.cloud.serverless.triggers.v2.ObjectStorage}

ObjectStorage triggers on object events in a bucket.
Retry and dead-letter settings are configured on the Action.

#|
||Field | Description ||
|| eventType[] | **enum** (ObjectStorageEventType)

Event types to listen for. At least one value is required.

The number of elements must be greater than 0.

- `OBJECT_STORAGE_EVENT_TYPE_CREATE_OBJECT`: An object was created.
- `OBJECT_STORAGE_EVENT_TYPE_UPDATE_OBJECT`: An object was updated.
- `OBJECT_STORAGE_EVENT_TYPE_DELETE_OBJECT`: An object was deleted. ||
|| bucketId | **string**

Required field. ID of the bucket to monitor. ||
|| prefix | **string**

Filter events by object key prefix. Optional. ||
|| suffix | **string**

Filter events by object key suffix. Optional. ||
|| batchSettings | **[BatchSettings](#yandex.cloud.serverless.triggers.v2.BatchSettings)**

Batch settings for accumulating object events. ||
|#

## ContainerRegistry {#yandex.cloud.serverless.triggers.v2.ContainerRegistry}

ContainerRegistry triggers on image and tag events in a registry.

#|
||Field | Description ||
|| eventType[] | **enum** (ContainerRegistryEventType)

Event types to listen for. At least one value is required.

The number of elements must be greater than 0.

- `CONTAINER_REGISTRY_EVENT_TYPE_CREATE_IMAGE`: An image was created.
- `CONTAINER_REGISTRY_EVENT_TYPE_DELETE_IMAGE`: An image was deleted.
- `CONTAINER_REGISTRY_EVENT_TYPE_CREATE_IMAGE_TAG`: An image tag was created.
- `CONTAINER_REGISTRY_EVENT_TYPE_DELETE_IMAGE_TAG`: An image tag was deleted. ||
|| registryId | **string**

Required field. ID of the registry to monitor. ||
|| imageName | **string**

Filter events by image name. Optional. ||
|| tag | **string**

Filter events by image tag. Optional. ||
|| batchSettings | **[BatchSettings](#yandex.cloud.serverless.triggers.v2.BatchSettings)**

Batch settings for accumulating registry events. ||
|#

## IoTMessage {#yandex.cloud.serverless.triggers.v2.IoTMessage}

Triggers on IoT Core events matching the specified filters.

#|
||Field | Description ||
|| registryId | **string**

Required field. ID of the IoT Core registry. ||
|| deviceId | **string**

ID of the IoT Core device in the registry. ||
|| mqttTopic | **string**

MQTT topic whose messages activate the trigger. ||
|| batchSettings | **[BatchSettings](#yandex.cloud.serverless.triggers.v2.BatchSettings)**

Batch settings for processing events. ||
|#

## IoTBrokerMessage {#yandex.cloud.serverless.triggers.v2.IoTBrokerMessage}

Triggers on IoT Core Broker events matching the specified filters.

#|
||Field | Description ||
|| brokerId | **string**

Required field. ID of the IoT Core broker. ||
|| mqttTopic | **string**

MQTT topic whose messages activate the trigger. ||
|| batchSettings | **[BatchSettings](#yandex.cloud.serverless.triggers.v2.BatchSettings)**

Batch settings for processing events. ||
|#

## TelegramMessage {#yandex.cloud.serverless.triggers.v2.TelegramMessage}

#|
||Field | Description ||
|| botToken | **string**

input only, always empty in output.
Required on Create; on Update, changing it re-registers the webhook. ||
|| allowedUpdates[] | **string**

Types of Telegram updates to receive. Optional, default is ["message"]. ||
|| force | **boolean**

input only. Overwrite a webhook the bot already has set to a different URL,
instead of failing with "webhook already in use". If the webhook already
points to this trigger, force does nothing - the existing webhook is kept. ||
|#

## YandexMessenger {#yandex.cloud.serverless.triggers.v2.YandexMessenger}

#|
||Field | Description ||
|| oauthToken | **string**

OAuth token of the Yandex Messenger bot.
input only, always empty in output.
Required on Create; on Update, changing it re-registers the webhook. ||
|| force | **boolean**

input only. Overwrite a webhook the bot already has set to a different URL,
instead of failing with "webhook already in use". If the webhook already
points to this trigger, force does nothing - the existing webhook is kept. ||
|| botId | **string**

ID of the bot the token belongs to. output only. ||
|| botLogin | **string**

Login of the bot the token belongs to. output only. ||
|| botDisplayName | **string**

Display name of the bot the token belongs to. output only. ||
|#

## MaxMessage {#yandex.cloud.serverless.triggers.v2.MaxMessage}

#|
||Field | Description ||
|| botToken | **string**

Input only, always empty in output.
Required on Create; on Update, changing it re-registers the subscription. ||
|| updateTypes[] | **string**

Types of MAX updates to receive. Optional, default is ["message_created"]. ||
|| force | **boolean**

Input only. Delete all existing webhook subscriptions before registering this trigger.
Without force, registration fails if any subscription uses a different URL. ||
|#

## YandexForms {#yandex.cloud.serverless.triggers.v2.YandexForms}

Triggers on responses submitted to a Yandex Form.
When the trigger is created, an HTTP integration is added to the form automatically.

#|
||Field | Description ||
|| surveyId | **string**

Required field. ID of the Yandex Form to receive submitted responses from.

Value must match the regular expression ` [a-fA-F0-9]{24} `. ||
|| oauthToken | **string**

OAuth token of a user with permission to modify the form's integration settings.
Input only, always empty in output.
Required on Create; on Update, changing it replaces the token used to manage the HTTP integration. ||
|| organizationId | **string**

ID of the Yandex 360 for Business organization.

Includes only one of the fields `organizationId`, `cloudOrganizationId`.

Organization that owns the form. Exactly one organization ID must be specified. ||
|| cloudOrganizationId | **string**

ID of the Yandex Identity Hub organization.

Includes only one of the fields `organizationId`, `cloudOrganizationId`.

Organization that owns the form. Exactly one organization ID must be specified. ||
|#

## VkMessenger {#yandex.cloud.serverless.triggers.v2.VkMessenger}

Triggers on VK community Callback API events.
When the trigger is created, a callback server is registered in the community automatically.

#|
||Field | Description ||
|| botToken | **string**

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
|| invokeContainer | **[InvokeContainer](#yandex.cloud.serverless.triggers.v2.InvokeContainer)**

Invoke a Serverless Containers container.

Includes only one of the fields `invokeContainer`, `invokeFunction`, `gatewayWebsocketBroadcast`, `startWorkflow`, `agentRuntimeCall`. ||
|| invokeFunction | **[InvokeFunction](#yandex.cloud.serverless.triggers.v2.InvokeFunction)**

Invoke a Cloud Functions function.

Includes only one of the fields `invokeContainer`, `invokeFunction`, `gatewayWebsocketBroadcast`, `startWorkflow`, `agentRuntimeCall`. ||
|| gatewayWebsocketBroadcast | **[GatewayWebsocketBroadcast](#yandex.cloud.serverless.triggers.v2.GatewayWebsocketBroadcast)**

Broadcast a message to API Gateway WebSocket connections.

Includes only one of the fields `invokeContainer`, `invokeFunction`, `gatewayWebsocketBroadcast`, `startWorkflow`, `agentRuntimeCall`. ||
|| startWorkflow | **[StartWorkflow](#yandex.cloud.serverless.triggers.v2.StartWorkflow)**

Start a Workflows workflow.

Includes only one of the fields `invokeContainer`, `invokeFunction`, `gatewayWebsocketBroadcast`, `startWorkflow`, `agentRuntimeCall`. ||
|| agentRuntimeCall | **[AgentRuntimeCall](#yandex.cloud.serverless.triggers.v2.AgentRuntimeCall)**

Call an Agent Runtime agent.

Includes only one of the fields `invokeContainer`, `invokeFunction`, `gatewayWebsocketBroadcast`, `startWorkflow`, `agentRuntimeCall`. ||
|| filter | **[Filter](#yandex.cloud.serverless.triggers.v2.Filter)**

Optional filter applied to each event before invoking the target.
If the filter condition evaluates to false, this action is skipped for that event. ||
|| transformer | **[Transformer](#yandex.cloud.serverless.triggers.v2.Transformer)**

Optional transformer applied to the event payload before passing it to the target. ||
|| retryPolicy | **[RetryPolicy](#yandex.cloud.serverless.triggers.v2.RetryPolicy)**

Retry policy for failed invocations. Optional.
Not applicable for YMQ triggers - use the queue's Redrive Policy instead. ||
|| deadLetter | **[DeadLetter](#yandex.cloud.serverless.triggers.v2.DeadLetter)**

Dead-letter destination for events that could not be processed after all retries. Optional. ||
|#

## InvokeContainer {#yandex.cloud.serverless.triggers.v2.InvokeContainer}

InvokeContainer invokes a Serverless Containers container.
Supports optional retry with dead-letter on failure.

#|
||Field | Description ||
|| containerId | **string**

Required field. ID of the container to invoke.

The maximum string length in characters is 50. ||
|| path | **string**

HTTP path to invoke on the container. ||
|| serviceAccountId | **string**

ID of the service account to use for invoking the container. ||
|#

## InvokeFunction {#yandex.cloud.serverless.triggers.v2.InvokeFunction}

InvokeFunction invokes a Cloud Functions function.
Supports optional retry with dead-letter on failure.

#|
||Field | Description ||
|| functionId | **string**

Required field. ID of the function to invoke.

The maximum string length in characters is 50. ||
|| functionTag | **string**

Tag of the function version to invoke. If empty, the latest version is used. ||
|| serviceAccountId | **string**

ID of the service account to use for invoking the function. ||
|#

## GatewayWebsocketBroadcast {#yandex.cloud.serverless.triggers.v2.GatewayWebsocketBroadcast}

GatewayWebsocketBroadcast broadcasts a message to WebSocket connections via API Gateway.
Fire-and-forget: retry is not supported for broadcast actions.

#|
||Field | Description ||
|| gatewayId | **string**

Required field. ID of the API Gateway.

The maximum string length in characters is 50. ||
|| path | **string**

Required field. WebSocket connection path on the gateway to broadcast to. ||
|| serviceAccountId | **string**

Required field. ID of the service account with permission to write to WebSocket connections.

The maximum string length in characters is 50. ||
|#

## StartWorkflow {#yandex.cloud.serverless.triggers.v2.StartWorkflow}

StartWorkflow starts a Serverless Workflows workflow.
Supports optional retry with dead-letter on failure.

#|
||Field | Description ||
|| workflowId | **string**

Required field. ID of the workflow to start.

The maximum string length in characters is 50. ||
|| serviceAccountId | **string**

ID of the service account to use for starting the workflow. ||
|#

## AgentRuntimeCall {#yandex.cloud.serverless.triggers.v2.AgentRuntimeCall}

#|
||Field | Description ||
|| channelId | **string**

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
|| retryAttempts | **string** (int64)

Maximum number of retry attempts.

Acceptable values are 1 to 5, inclusive. ||
|| interval | **string** (duration)

Required field. Time interval between retry attempts. ||
|#

## DeadLetter {#yandex.cloud.serverless.triggers.v2.DeadLetter}

DeadLetter specifies where to deliver events that could not be processed after all retries.

#|
||Field | Description ||
|| deadLetterQueue | **[PutQueueMessage](#yandex.cloud.serverless.triggers.v2.PutQueueMessage)**

Deliver the failed event as a message to a YMQ queue.

Includes only one of the fields `deadLetterQueue`. ||
|#

## PutQueueMessage {#yandex.cloud.serverless.triggers.v2.PutQueueMessage}

PutQueueMessage describes writing a message to a YMQ queue.
Used as a dead-letter delivery mechanism.

#|
||Field | Description ||
|| queueArn | **string**

Required field. ARN of the queue. ||
|| serviceAccountId | **string**

Required field. ID of the service account with write access to the queue.

The maximum string length in characters is 50. ||
|| messageAttributes | **object** (map<**string**, **string**>)

Constant message attributes attached to every message written to the queue.

The maximum string length in characters for each value is 63. The string length in characters for each key must be 1-63. Each key must match the regular expression ` [a-z][-_0-9a-z]* `. Each value must match the regular expression ` [-_0-9a-z]* `. No more than 64 per resource. ||
|#

## Response {#yandex.cloud.operation.Operation}

**HTTP Code: 200 - OK**

```json
{
  "id": "string",
  "description": "string",
  "createdAt": "string",
  "createdBy": "string",
  "modifiedAt": "string",
  "done": "boolean",
  "metadata": "object",
  // Includes only one of the fields `error`, `response`
  "error": {
    "code": "integer",
    "message": "string",
    "details": [
      "object"
    ]
  },
  "response": "object"
  // end of the list of possible fields
}
```

An Operation resource. For more information, see [Operation](/docs/api-design-guide/concepts/operation).

#|
||Field | Description ||
|| id | **string**

ID of the operation. ||
|| description | **string**

Description of the operation. 0-256 characters long. ||
|| createdAt | **string** (date-time)

Creation timestamp.

String in [RFC3339](https://www.ietf.org/rfc/rfc3339.txt) text format. The range of possible values is from
`0001-01-01T00:00:00Z` to `9999-12-31T23:59:59.999999999Z`, i.e. from 0 to 9 digits for fractions of a second.

To work with values in this field, use the APIs described in the
[Protocol Buffers reference](https://developers.google.com/protocol-buffers/docs/reference/overview).
In some languages, built-in datetime utilities do not support nanosecond precision (9 digits). ||
|| createdBy | **string**

ID of the user or service account who initiated the operation. ||
|| modifiedAt | **string** (date-time)

The time when the Operation resource was last modified.

String in [RFC3339](https://www.ietf.org/rfc/rfc3339.txt) text format. The range of possible values is from
`0001-01-01T00:00:00Z` to `9999-12-31T23:59:59.999999999Z`, i.e. from 0 to 9 digits for fractions of a second.

To work with values in this field, use the APIs described in the
[Protocol Buffers reference](https://developers.google.com/protocol-buffers/docs/reference/overview).
In some languages, built-in datetime utilities do not support nanosecond precision (9 digits). ||
|| done | **boolean**

If the value is `false`, it means the operation is still in progress.
If `true`, the operation is completed, and either `error` or `response` is available. ||
|| metadata | **object**

Service-specific metadata associated with the operation.
It typically contains the ID of the target resource that the operation is performed on.
Any method that returns a long-running operation should document the metadata type, if any. ||
|| error | **[Status](#google.rpc.Status)**

The error result of the operation in case of failure or cancellation.

Includes only one of the fields `error`, `response`.

The operation result.
If `done == false` and there was no failure detected, neither `error` nor `response` is set.
If `done == false` and there was a failure detected, `error` is set.
If `done == true`, exactly one of `error` or `response` is set. ||
|| response | **object**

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

## Status {#google.rpc.Status}

The error result of the operation in case of failure or cancellation.

#|
||Field | Description ||
|| code | **integer** (int32)

Error code. An enum value of [google.rpc.Code](https://github.com/googleapis/googleapis/blob/master/google/rpc/code.proto). ||
|| message | **string**

An error message. ||
|| details[] | **object**

A list of messages that carry the error details. ||
|#