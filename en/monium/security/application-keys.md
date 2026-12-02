---
title: Application keys in {{ monium-full-name }}
description: How to create an application key for writing metrics, logs, and traces to {{ monium-name }}, sending telemetry, and rotating keys.
alternate:
  - href: en/monium/security/application-keys.md
    type: text/markdown
    title: Markdown version
---

# Application keys

An application key allows applications and agents to write metrics, logs, and traces to {{ monium-name }}.

An application key is recommended for writing telemetry to a single project. An [API key](../../iam/concepts/authorization/api-key.md) is suitable if the integration already uses a service account or requires access management through IAM roles. Its access permissions are determined by the service account's roles and the key's scope.

Application key limitations:

* It only allows telemetry writing. It cannot be used to read data or manage project settings.
* It is bound to a single [project](../collector/project.md). You cannot send data to another project using this key.
* The scope determines the telemetry types available for writing and cannot be changed after the key is created. To change the set of types, create a new key.

These limitations reduce the possible damage if the key is leaked. For an API key as well, assign only the minimum required roles to the service account and limit the key's scope.

The cluster and service are specified when sending data, not in the key settings. The general [quotas and limits](../concepts/limits.md) apply to automatic shard creation and data writing.

Application keys can be used in the client code of web applications and mobile applications. Store keys in a secrets store, such as [{{ lockbox-name }}](../../lockbox/), or in build variables, and [rotate](#rotation) them regularly.

## Creating a key {#create}

Creating and deleting keys requires project administrator permissions.

{% list tabs group=instructions %}

- {{ monium-name }} UI {#console}

  1. On the [{{ monium-name }}]({{ link-monium }}) home page, select ![alt](../../_assets/console-icons/sliders.svg) **{{ ui-key.yacloud_monitoring.aside-navigation.all-panel.menu.category.configure }}** → ![alt](../../_assets/console-icons/key.svg) **Application keys** on the left.
  1. Select the project in the top left.
  1. Click **Create key**.
  1. In the window that opens, set the parameters:

     * **Name**: Random name for the key.
     * **Scope**: The telemetry types that the application will write: **Metrics**, **Logs**, **Traces**.

  1. Click **{{ ui-key.yacloud.common.create }}**.
  1. In the window with the created key, click **{{ ui-key.yacloud.common.copy }}** and save the key. i.e., `MONIUM_Fc6m****`.

{% endlist %}

The full value of the key is shown only once. After the window is closed, it cannot be viewed: {{ monium-name }} stores only the key hash.

The key list displays the name, an ID in `MONIUM**xxxxxxxx` format, the scope, and the creation date. By default, a project can have up to 1,000 active keys. Deleted keys are not counted.

## Sending telemetry {#send}

Provide the key in the `Authorization` header with every HTTP or gRPC request:

```text
Authorization: Application-Key MONIUM_Fc6m****
```

In the request, specify the ID of the project in which the key was created. For directory and cloud projects, use `folder__<folder_ID>` and `cloud__<cloud_ID>`; for self-created projects, use their own IDs.

To send over OTLP, use {{ monium-name }} [endpoints](../collector/otlp-protocol.md#endpoints). Provide the project ID in the `x-monium-project` header. To explicitly select a cluster and service, set the `x-monium-cluster` and `x-monium-service` headers.

To send a test metric over HTTP in Push JSON format, use a key with the **Metrics** scope and run the following request:

```bash
MONIUM_APPLICATION_KEY="<application_key>"
MONIUM_PROJECT_ID="<project_ID>"

curl -sS -i -X POST \
  "https://{{ api-host-monium }}/api/v2/metrics?project=${MONIUM_PROJECT_ID}&cluster=test&service=test" \
  -H "Authorization: Application-Key ${MONIUM_APPLICATION_KEY}" \
  -H 'Content-Type: application/json' \
  -d '{"sensors":[{"labels":{"sensor":"app_key_smoke_test"},"value":1}]}'
```

In the example, the `app_key_smoke_test` metric is sent to the `test` cluster and the `test` service of the specified project.

## Rotating a key {#rotation}

Separate keys can be created for different applications so that they can be rotated independently.

To rotate the key or change its scope, replace it with a new one:

{% list tabs group=instructions %}

- {{ monium-name }} UI {#console}

  1. [Create a new key](#create) with the required scope.
  1. Replace the key in the application settings and make sure telemetry is being sent to {{ monium-name }}.
  1. On the [{{ monium-name }}]({{ link-monium }}) home page, select ![alt](../../_assets/console-icons/sliders.svg) **{{ ui-key.yacloud_monitoring.aside-navigation.all-panel.menu.category.configure }}** → ![alt](../../_assets/console-icons/key.svg) **Application keys** on the left.
  1. Select the project in the top left.
  1. To delete the old key, click ![image](../../_assets/console-icons/trash-bin.svg) in its row.

{% endlist %}

## Checking key usage {#usage}

Authorization check statistics are available in the [metrics](../metrics/metric-explorer.md) of the `__monitoring__` service in the project where the key was created:

* `auth.authorize.completed_ok`: Successful checks.
* `auth.authorize.completed_error`: Checks the resulted in errors.

To filter application key metrics, set the `type=application_key` label. To select a specific key and scope, use the `visible_id` and `scope` labels. In the `visible_id` value, the `*` characters from the ID in the key list are replaced with `_`.

## Typical errors {#errors}

#|
|| **HTTP_code** | **Cause** | **What to do** ||
|| `401` | The key is invalid or has been deleted. | Check the `Authorization` header value. Create a new key, if required. ||
|| `403` | The telemetry type is not included in the key's scope, the project in the request does not match the key's project, or the key has been revoked. | Check the key's scope and the project ID. If the key has been revoked, use a new one. ||
|| `429` | A service limit was triggered. | Clarify the cause in the error message and check the [quotas and limits](../concepts/limits.md). ||
|#
