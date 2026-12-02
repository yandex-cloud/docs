To write logs, {{ sws-name }} integrates the following services:

* [{{ monium-logs-name }}](../../monium/logs/quickstart-resources.md): For security profile logs. The logs contain information about HTTP requests and triggered rules, including WAF and ARL, and are stored in {{ monium-name }} projects.
* [{{ at-name }}](../../audit-trails/): Collects {{ sws-name }} audit events. These are records of security events and actions with resources.

## Audit logs {#audit-events}

There are two types of events in {{ at-name }}:

* [Management events](../../smartwebsecurity/at-ref.md#control-plane-events), which include actions related to {{ yandex-cloud }} resource configuration, such as creating or deleting a security profile.
* [Data events](../../smartwebsecurity/at-ref.md#data-plane-events), which include actions performed on resources within {{ yandex-cloud }} services, e.g., triggering a rule from a WAF profile.

Events can be written to an {{ objstorage-name }} bucket, a {{ monium-name }} project, or a data stream in {{ yds-name }}.

## Logs of HTTP requests and triggered rules {#requests-logging}

Request verification logs can be written via the {{ sws-name }} profile to {{ monium-logs-name }} or via the L7 {{ alb-name }} to {{ cloud-logging-name }}. Logging via a security profile provides more analysis options.

Security profile logs are sent to the `folder__<directory_id>` {{ monium-name }} project, which specifies the ID of the directory containing the profile. You can view logs in the {{ sws-name }} or {{ monium-name }} UI.

Logs from proxy servers and L7 load balancers are sent to the selected log group in {{ cloud-logging-name }}. Proxy server logs are also available in the {{ sws-name }} UI, and load balancer logs, in the {{ alb-name }} UI.

Log analysis enables you to configure and monitor {{ sws-name }} performance:

* Test security rules, WAF, and ARL in **Logging only** (dry run) mode. In this mode, the system does not block user requests but logs rule matches.
* View the number of blocked and allowed requests, evaluate and adjust rule performance.
* View detailed request information and identify false positives.

In some cases, traffic may be blocked during attacks. When this happens, the logs will include the `sws_service_rule` [service rule](../../smartwebsecurity/concepts/rules.md#service-rule) label.

## Working with logs {#configure-logging}

To get started with {{ sws-name }} logs:

1. [Enable and set up logging](#enable-logging).
1. [View and filter logs](#view-logs).
