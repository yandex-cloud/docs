---
title: Initial protection setup in {{ sws-name }}
description: Follow this guide to secure your service from scratch using {{ sws-full-name }}.
---

# Setting up basic protection in {{ sws-name }}

[{{ sws-name }}](../../smartwebsecurity/concepts/index.md) (SWS) protects web resources from internet threats by filtering malicious traffic.

For individual customization, you can connect several {{ sws-name }} tools:

* Basic rules for simple filtering.
* Smart Protection rules for DDoS protection.
* [{{ captcha-name }}](../../smartcaptcha/) for protection against bots.
* Web Application Firewall (WAF) as a safeguard from exploitation of vulnerabilities.
* Advanced Rate Limiter (ARL) for traffic limiting.

Setting up each tool includes these steps: adding rules, testing them in real-world conditions, and adjusting. We recommend setting up the tools one by one, starting from the basic and Smart Protection rules. This will allow you to quickly enable protection and easily monitor and adjust your rules.

In this guide, you will set up web resource protection using SWS tools connected to a security profile, an essential SWS element. Security profile setup involves rule adjustment based on real web application traffic. So here we assume that you already have a configured web resource in {{ yandex-cloud }} or another infrastructure.

## Steps {#steps}

1. Connecting resources to {{ yandex-cloud }}:
   1. [Get your cloud ready](#before-you-begin)
   1. [Create a resource that needs protection](#resource-create)

1. [Set up DDoS and anti-bot protection](#antiddos-antibot-protection):

   1. [Create a security profile](#security-profile-create)
   1. [Set up filtering by IP address lists](#list-filters)
   1. Optionally, [set up filtering by regions](#region-filters)
   1. [Set up an allowing rule for captcha](#captcha-rule)
   1. [Check the order of executing the rules](#rules-execution-order)
   1. [Connect the security profile to your resources](#profile-connect)
   1. [Test your security profile in logging mode](#test-sp-rules)
   1. [Test your security profile in real mode](#check-sp-rules)

1. [Set up load limitations](#rate-limiter):

   1. [Create an ARL profile](#arl-create)
   1. [Set up ARL rules](#arl-configure-rules)
   1. [Add your ARL profile to the security profile](#arl-add-to-profile)
   1. [Test the ARL rules](#test-arl-rules)

1. Optionally, [set up the web application firewall](#firewall)

   1. [Create a Cloud WAF profile](#waf-create)
   1. [Configure Yandex Ruleset](#waf-configure-rules)
   1. [Create an exclusion rule](#create-exclusion)
   1. [Add your Cloud WAF profile to the security profile](#waf-add-to-profile)
   1. [Test the WAF rules](#test-waf-rules)

## Required paid resources {#paid-resources}

* [Fee for the number of requests](../../smartwebsecurity/pricing.md) to {{ sws-name }}.
* Fee for the [{{ alb-name }}](../../application-load-balancer/pricing.md) or [{{ api-gw-name }}](../../api-gateway/pricing.md) infrastructure if using one.
* Fee for [proxy server](../../smartwebsecurity/pricing.md) resources when using [domains](../../smartwebsecurity/concepts/domain-protect.md).
* [Fee for logging and log storage](../../monium/pricing.md) in {{ monium-logs-name }}.
* [Fee for logging and log storage](../../logging/migration-to-monium.md) in {{ cloud-logging-name }} when logging is enabled for a proxy server or L7 balancer.

## Get your cloud ready {#before-you-begin}

{% include [before-you-begin](../../_tutorials/_tutorials_includes/before-you-begin.md) %}

## Create a resource that needs protection {#resource-create}

{% include [sws-type-resources](../../_includes/smartwebsecurity/sws-type-resources.md) %}

This guide assumes that you already have a configured web resource. If your resource is not in {{ yandex-cloud }} or you are not using {{ alb-name }} and {{ api-gw-name }}, create a domain by following the steps below. You can also see the documentation of other services with {{ sws-name }} support and set up the relevant infrastructure.

{% list tabs group=resources %}

- L7 load balancer {#balancer}

  [{{ alb-name }}](../../smartwebsecurity/tutorials/balancer-with-sws-profile/index.md) evenly distributes incoming traffic between nodes, thus preventing overload and improving fault tolerance.

- API gateway {#api-gateway}

  [API gateway](../../api-gateway/tutorials/api-gw-sws-integration.md) is the single entry point for APIs of various services, enabling requests management, routing, authentication, and so forth.

- Domain {#domain}

  Domain is a server, website, or application that processes external requests to a web address. For domain protection, {{ sws-name }} provides a proxy server with load balancing, request analysis and routing, and basic [DDoS](../../vpc/ddos-protection/) protection.

  The proxy server has an MTU limit of 1,450 bytes for all packets.

  {% include [preview-domain](../../_includes/smartwebsecurity/preview-domain.md)%}

  ### Prepare data about the resource {#domain-info}

  * Address of the domain the web application is running on. You need access to the domain management interface to update the A record.
  * Server IP address, port and protocol used by the web application.
  * Valid private key and TLS certificate for this domain in [PEM](https://en.wikipedia.org/wiki/Privacy-Enhanced_Mail)-encoded format. Certificates with RSA-2048 and RSA-4096 keys are supported.

  ### Create a proxy server {#create-proxy}

  {% include [roles-for-creating-proxy-notice](../../_includes/smartwebsecurity/roles-for-creating-proxy-notice.md)%}

  {% list tabs group=instructions %}

  - Management console {#console}

    1. In the [management console]({{ link-console-main }}), select the folder.
    1. [Navigate]({{ link-console-main }}/link/smartwebsecurity) to **{{ ui-key.yacloud.iam.folder.dashboard.label_smartwebsecurity }}**.
    1. In the left-hand panel, select ![domain-protection-icon](../../_assets/smartwebsecurity/domain-protection-icon.svg) **{{ ui-key.yacloud.smart-web-security.label_domain-protection }}**.
    1. Click **{{ ui-key.yacloud.smart-web-security.ProxyServers.createProxyServer_jatYQ }}**.
    1. Enter a name for the proxy server, e.g., `test-proxy`.
    1. Optionally, enable **{{ ui-key.yacloud.smart-web-security.ProxyServerForm.swith-enable-logging_e42nT }}** and select a [log group](../../logging/migration-to-monium.md) in {{ cloud-logging-name }} or [create a new one](../../logging/migration-to-monium.md).

       To reduce the volume of logs, set up a discard rule:

       1. Under **{{ ui-key.yacloud.smart-web-security.ProxyServerForm.discard-rules-title_xn6cP }}**, click **{{ ui-key.yacloud.smart-web-security.ProxyServerForm.add-rule_fnmLk }}**.
       1. Select HTTP codes or HTTP code classes and specify what share of logs to discard.

    1. Click **{{ ui-key.yacloud.smart-web-security.ProxyServerFormCreate.createServer_sycVk }}**.

        {% include [after-proxy-create](../../_includes/smartwebsecurity/after-proxy-create.md) %}

  {% endlist %}

  ### Add a domain {#add-domain}

  {% list tabs group=instructions %}

  - Management console {#console}

    1. Navigate to the **{{ ui-key.yacloud.smart-web-security.label_domain-protection-domains }}** tab and click **{{ ui-key.yacloud.smart-web-security.ProxyServer.Domains.createDomain_49MGX }}**.
    1. Enter the address of the domain your web application is in, e.g., `example.com`.
    1. Click **{{ ui-key.yacloud.common.continue }}**.
    1. Select the connection type used by your application. We recommend the secure `{{ ui-key.yacloud.smart-web-security.DomainForm.ConnectionSection.https_qWPJb }}` protocol.
    1. If you use [{{ certificate-manager-name }}](../../certificate-manager/) and have added your domain certificate to it, select it from the list.
    1. If not using {{ certificate-manager-name }}, click **{{ ui-key.yacloud.common.create }}** → **{{ ui-key.yacloud.certificate-manager.CertificateField.userCertificate_bChXn }}**.
       1. Enter a name for the certificate.
       1. Copy or upload the private key, certificate, and intermediate certificate chain as a file in PEM format.
       1. Click **{{ ui-key.yacloud.certificate-manager.CertificateImportDialog.createCertificate_x7Ww3 }}**.
    1. Click **{{ ui-key.yacloud.common.continue }}**.

    1. Under **{{ ui-key.yacloud.smart-web-security.DomainForm.TargetResourcesSection.targetResources_hqBQm }}**, set up the targets:
       1. IP address and port your web application runs on.
       1. Optionally, expand the **{{ ui-key.yacloud.smart-web-security.DomainForm.TargetResourcesSection.connectTargetResources_1mGNK }}** section to select the protocol your web application runs on.
    1. Click **{{ ui-key.yacloud.smart-web-security.CreateDomain.createDomain_b2Ykj }}**.

    After you create a domain, the domain parameters overview page will open. Under **{{ ui-key.yacloud.smart-web-security.Domain.Overview.howToActivateProtection_dK3yy }}**, copy the proxy server IP address, as you will need it in the next step.

  {% endlist %}

  ### Set up your infrastructure {#infrastructure-settings}

  1. {% include [create-proxy-a-record](../../_includes/smartwebsecurity/create-proxy-a-record.md) %}
  1. {% include [limit-traffic-to-yc](../../_includes/smartwebsecurity/limit-traffic-to-yc.md) %}

  ### Check your resource status {#check-status}

  {% list tabs group=instructions %}

  - Management console {#console}

    {% include [validate-resource-stats](../../_includes/smartwebsecurity/validate-resource-stats.md) %}

  {% endlist %}

{% endlist %}

## Set up DDoS and anti-bot protection {#antiddos-antibot-protection}

### Create a security profile {#security-profile-create}

{% include [setting-by-expert](../../_includes/smartwebsecurity/setting-by-expert.md) %}

This guide uses a ready-made security profile template.

{% note info %}

WAF rules include L7 DDoS protection. If you add a WAF rule to a security profile, a Smart Protection rule is not required.

{% endnote %}

{% list tabs group=instructions %}

- Management console {#console}

  1. In the [management console]({{ link-console-main }}), select the folder containing the protected resources.
  1. [Navigate]({{ link-console-main }}/link/smartwebsecurity) to **{{ ui-key.yacloud.iam.folder.dashboard.label_smartwebsecurity }}**.
  1. In the left-hand panel, select ![shield-check](../../_assets/console-icons/shield-check.svg) **{{ ui-key.yacloud.smart-web-security.title_profiles }}**.
  1. Click **{{ ui-key.yacloud.smart-web-security.action_empty }}** and select `{{ ui-key.yacloud.smart-web-security.title_default-template }}`.

      {% include [pre-configured-profile](../../_includes/smartwebsecurity/pre-configured-profile.md) %}

  1. Enter a name for the profile, e.g., `site-protection`.

  1. Enable test mode for the `sp-rule-1` Smart Protection rule:
     1. For **{{ ui-key.yacloud.smart-web-security.form.label_default-action }}**, select `{{ ui-key.yacloud.smart-web-security.form.label_action-allow }}`.
     1. Next to `sp-rule-1`, click ![image](../../_assets/console-icons/ellipsis.svg) → ![pencil](../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.common.edit }}**.
     1. Enable **{{ ui-key.yacloud.smart-web-security.overview.column_dry-run-rule }}**.
     1. Click **{{ ui-key.yacloud.common.save-changes }}**.

      {% note info %}

      Rules in a security profile apply based on the first triggered rule in the priority order. Rules in the **{{ ui-key.yacloud.smart-web-security.overview.column_dry-run-rule }}** mode do not actually apply. Logs only collect the information on possible rule triggering. That is why the first triggered rule will be the basic default rule with the `{{ ui-key.yacloud.smart-web-security.overview.cell_sec-action-deny }}` action type. This will block all traffic to your resource. To prevent this, switch the basic default rule to the `{{ ui-key.yacloud.smart-web-security.form.label_action-allow }}` mode.

      You will be charged for the traffic handled by the rules in the **{{ ui-key.yacloud.smart-web-security.overview.column_dry-run-rule }}** mode. For details, see [{#T}](../../smartwebsecurity/pricing.md).

      {% endnote %}

  1. Optionally, set up security policies for API calls.

      If your service additionally processes requests to a public API, set up a separate Smart Protection rule with the `{{ ui-key.yacloud.smart-web-security.overview.cell_mode-api }}` action. In contrast to full protection, in this mode, requests are not sent to {{ captcha-name }} for an additional check for automated traffic. To do this, enable the **{{ ui-key.yacloud.smart-web-security.overview.column_dry-run-rule }}** mode for this rule as well.

     1. Click ![image](../../_assets/console-icons/plus.svg) **{{ ui-key.yacloud.smart-web-security.form.button_add-rule }}**.
     1. Enter a name for the rule, e.g., `api-protection`.
     1. Set a higher priority than that of the full protection rule, e.g., `900000`.
     1. Enable **{{ ui-key.yacloud.smart-web-security.overview.column_dry-run-rule }}**.
     1. Specify the rule settings:
        * **Rule type**: `{{ ui-key.yacloud.smart-web-security.overview.label_smart-protection-rule }}`.
        * **Action**: `{{ ui-key.yacloud.smart-web-security.overview.cell_mode-api }}`.
        * **Traffic**: `On condition`.
        * **Conditions**: `{{ ui-key.yacloud.component.condition-column.condition_name-requestUri }}`.
        * **Request path**: Relative path for requests to the API. Let’s assume your primary domain is `example.com`, and requests to the API are received at `example.com/api`. In this case, select `Starts with` as a condition and specify this path: `/api`.
     1. Click **{{ ui-key.yacloud.common.add }}**.

  1. Enable **{{ ui-key.yacloud.smart-web-security.SecurityProfileForm.LoggingSection.loggingEnable_6eK2x }}** and configure logging to verify the rules:

     1. In the **{{ ui-key.yacloud.smart-web-security.SecurityProfileForm.LoggingSection.outputTitle_tw1oT }}** field, select **{{ monium-name }}**.
     1. Under **{{ ui-key.yacloud.smart-web-security.SecurityProfileForm.LoggingSection.rulesSectionTitle_i1Fuw }}**, select all rule types.
     1. Under **{{ ui-key.yacloud.smart-web-security.SecurityProfileForm.LoggingSection.requestsSectionTitle_jMc7W }}**, select all verdicts.
     1. In the **{{ ui-key.yacloud.smart-web-security.SecurityProfileForm.LoggingSection.allowPercentageTitle_3334 }}** field, specify `0%` to log all allowed requests.

     Logs will be sent to {{ monium-logs-name }}, to the `folder__<directory_id>` project for the directory containing the security profile.

  1. Under **{{ ui-key.yacloud.component.disallow-data-processing.title_ml-model-training }}**, do not withdraw your consent to the use of HTTP request info to improve your machine learning models. Otherwise, {{ sws-name }} will not be getting the data it needs to investigate security incidents.
  1. Click **{{ ui-key.yacloud.common.create }}**.

{% endlist %}

### Set up filtering by IP address lists {#list-filters}

[IP address lists](../../smartwebsecurity/concepts/lists.md) allow you to optimize traffic checks by allowing requests from trusted (white) addresses. You can instantly block unsecure or questionable addresses or redirect their requests to {{ captcha-name }}.

{{ sws-name }} has pre-installed lists of untrusted (black) IP addresses. You can manually add lists of white addresses, e.g., addresses of your counterparties or partners. You can also add your own lists of black addresses.

{% list tabs group=instructions %}

- Management console {#console}

  1. Add your own black and white address lists.

     1. In the left-hand panel, select ![image](../../_assets/console-icons/files.svg) **{{ ui-key.yacloud.smart-web-security.match-lists.label_match-lists }}**.
     1. Click **{{ ui-key.yacloud.smart-web-security.match-lists.label_create-list }}**.
     1. Enter a name for the list, e.g., `my-partners`, and click **{{ ui-key.yacloud.smart-web-security.match-lists.label_create-match-list }}**.
     1. Click **{{ ui-key.yacloud.smart-web-security.MatchListTable.button_add-to-list_1kKXh }}**.
     1. Enter or upload a list of white addresses that you do not need to filter.
     1. Click **{{ ui-key.yacloud.common.save-changes }}**.
     1. If needed, add a list of black addresses.

  1. Configure a rule for blocking by IP address lists.
     1. In the left-hand panel, navigate to ![shield-check](../../_assets/console-icons/shield-check.svg) **{{ ui-key.yacloud.smart-web-security.title_profiles }}** and select the `site-protection` profile.
     1. Click ![image](../../_assets/console-icons/plus.svg) **{{ ui-key.yacloud.smart-web-security.form.button_add-rule }}**.
     1. Enter a name for the rule, e.g., `block-by-list`.
     1. Set a higher **{{ ui-key.yacloud.smart-web-security.overview.column_priority }}** than that of the Smart Protection rules, e.g., `9100`.
     1. Enable **{{ ui-key.yacloud.smart-web-security.overview.column_dry-run-rule }}**.
     1. Specify the rule settings:
        * **{{ ui-key.yacloud.smart-web-security.overview.column_type }}**: `{{ ui-key.yacloud.smart-web-security.overview.label_base-rule }}`.
        * **{{ ui-key.yacloud.smart-web-security.overview.column_action-type }}**: `{{ ui-key.yacloud.smart-web-security.form.label_action-deny }}` or `{{ ui-key.yacloud.smart-web-security.overview.cell_sec-action-captcha }}`.
        * **Traffic**: `On condition`.
        * **{{ ui-key.yacloud.smart-web-security.overview.column_rule-conditions }}**: `{{ ui-key.yacloud.component.condition-column.condition_name-ip-range }}`.
        * **Conditions for IP**: `IP belongs to the list`.
        * Select the `is_ddoser` list (IP addresses used in DDoS attacks). Requests from these addresses will be blocked.
        * To add another list, click **+ or** and select a list.

          Add pre-installed `is_tor` lists (IP addresses of the Tor network used for traffic anonymization), `is_anonymous` (IP addresses of anonymous networks frequently used to hide one’s identity), and your own black lists.
       1. Click **{{ ui-key.yacloud.common.add }}**.

  1. Set up an allowing rule to allow all requests from white IP addresses.
     1. In the `site-protection` profile, click ![image](../../_assets/console-icons/plus.svg) **{{ ui-key.yacloud.smart-web-security.form.button_add-rule }}**.
     1. Enter a name for the rule, e.g., `allow-by-list`.
     1. Set a higher **{{ ui-key.yacloud.smart-web-security.overview.column_priority }}** than that of the blocking rule for black lists, e.g., `9000`.
     1. Enable **{{ ui-key.yacloud.smart-web-security.overview.column_dry-run-rule }}**.
     1. Specify the rule settings:
        * **{{ ui-key.yacloud.smart-web-security.overview.column_type }}**: `{{ ui-key.yacloud.smart-web-security.overview.label_base-rule }}`.
        * **{{ ui-key.yacloud.smart-web-security.overview.column_action-type }}**: `{{ ui-key.yacloud.smart-web-security.form.label_action-allow }}`.
        * **Traffic**: `On condition`.
        * **{{ ui-key.yacloud.smart-web-security.overview.column_rule-conditions }}**: `{{ ui-key.yacloud.component.condition-column.condition_name-ip-range }}`.
        * **Conditions for IP**: `IP belongs to the list`.
        * Select the white address lists you created earlier.
     1. Click **{{ ui-key.yacloud.common.add }}**.

{% endlist %}

### Set up filtering by regions {#region-filters}

If your service does not expect traffic from certain countries, you can set up policies to handle such traffic, e.g., block it or redirect it to captcha.

{% list tabs group=instructions %}

- Management console {#console}

  1. In the `site-protection` profile, click ![image](../../_assets/console-icons/plus.svg) **{{ ui-key.yacloud.smart-web-security.form.button_add-rule }}**.
  1. Enter a name for the rule, e.g., `block-by-geo`.
  1. Enable **{{ ui-key.yacloud.smart-web-security.overview.column_dry-run-rule }}**.
  1. Set a higher **{{ ui-key.yacloud.smart-web-security.overview.column_priority }}** than that of the Smart Protection rules, but lower than that of the rules for IP address lists, e.g., `9200`.
  1. Specify the rule settings:
      * **{{ ui-key.yacloud.smart-web-security.overview.column_type }}**: `{{ ui-key.yacloud.smart-web-security.overview.label_base-rule }}`.
      * **{{ ui-key.yacloud.smart-web-security.overview.column_action-type }}**: `{{ ui-key.yacloud.smart-web-security.form.label_action-deny }}` or `{{ ui-key.yacloud.smart-web-security.overview.cell_sec-action-captcha }}`.
      * **Traffic**: `On condition`.
      * **{{ ui-key.yacloud.smart-web-security.overview.column_rule-conditions }}**: `{{ ui-key.yacloud.component.condition-column.condition_name-ip-range }}`.
      * **Conditions for IP**: `IP belongs to the region`.
      * Select a region where your service is not available, e.g., `CN`, `US`, `IN`.

         To add another region, click **+ or**.

      {% note tip %}

      If your service operates only in certain regions, select the `IP does not belong to the region` condition. In the list, specify the target region, e.g., `RU`. Traffic from other regions will be blocked.

      You can look up the region based on IP address at [ipinfo.io](https://ipinfo.io/) or using [provider ASN](https://en.wikipedia.org/wiki/Autonomous_system_(Internet)).

      {% endnote %}

   1. Click **{{ ui-key.yacloud.common.add }}**.

{% endlist %}

### Set up an allowing rule for captcha {#captcha-rule}

An allowing rule for {{ captcha-name }} is requred in case the `{{ ui-key.yacloud.smart-web-security.overview.cell_sec-action-deny }}` action is set for the default basic rule and the requests are sent to {{ captcha-name }} for verification.

1. In the left-hand panel, click ![image](../../_assets/console-icons/shield-check.svg) **{{ ui-key.yacloud.smart-web-security.title_profiles }}** and select `site-protection`.
1. {% include [allow-captcha](../../_includes/smartwebsecurity/allow-captcha.md) %}

{% include [allow-path-captcha](../../_includes/smartwebsecurity/allow-patch-captcha.md) %}

### Check the order of executing the rules {#rules-execution-order}

{% include [waf-priority-rules](../../_includes/smartwebsecurity/waf-priority-rules.md) %}

Learn more about rule priorities in [{#T}](../../smartwebsecurity/concepts/rules.md#rules-order).

### Connect the security profile to the resources {#profile-connect}

{% include [sws-profile-connect](../_tutorials_includes/sws-profile-connect.md) %}

### Test your security profile in logging mode {#test-sp-rules}

{% note info %}

Keep the rules in the **{{ ui-key.yacloud.smart-web-security.overview.column_dry-run-rule }}** mode for a few days. This will help you detect false positives, while your service will continue to operate.

{% endnote %}

Examine the `site-protection` profile logs in the {{ sws-name }} or {{ monium-name }} UI.

{% list tabs group=instructions %}

- Management console {#console}

  {% include [log-requests](../../_includes/smartwebsecurity/log-requests.md) %}

- {{ monium-name }} {#monium}

  1. [Open the log search page](../../monium/logs/logs-explorer.md#logs-search) and set the search period.
  1. In the query string, specify these labels:

     * `project` = `folder__<folder_id>`: Folder containing the security profile.
     * `security_profile_id` = `<profile_id>`: `site-protection` profile.

     Select the `cluster` and `service` values from the drop-down lists.

  1. Click **{{ ui-key.yacloud_monitoring.querystring.action.execute-query }}**.

{% endlist %}

To analyze rule triggers, use [filters for rules in logging mode](../../smartwebsecurity/operations/configure-logging.md#dry-run-filters).

For more information about working with logs, see [{#T}](../../smartwebsecurity/operations/configure-logging.md).

After testing the rules, make the required adjustments and test the rules again in the **{{ ui-key.yacloud.smart-web-security.overview.column_dry-run-rule }}** mode.

### Test your security profile in real mode {#check-sp-rules}

Once you make sure the rules work correctly:
  1. Disable the **{{ ui-key.yacloud.smart-web-security.overview.column_dry-run-rule }}** mode for all security profile rules.
  1. Set the `{{ ui-key.yacloud.smart-web-security.overview.cell_sec-action-deny }}` action for the basic default rule.

Use logs and monitoring charts to check the performance of your rules:

{% list tabs group=instructions %}

- Management console {#console}

  1. [Open the monitoring section](../../smartwebsecurity/operations/monitoring.md) in {{ sws-name }}.
  1. Examine the data displayed on the charts:
     * **Denied by Security Profile RPS**: Number of incoming requests per second the security profile has checked and blocked.
     * **Redirected to SmartCaptcha RPS**: Number of incoming requests per second redirected to {{ captcha-name }} for additional verification.
     * **Redirected to JS challenge RPS**: Number of incoming requests per second redirected to a client-side [JavaScript challenge](../../smartwebsecurity/concepts/rules.md#client-checks).
     * **Redirected to cookie challenge RPS**: Number of incoming requests per second redirected to a client-side [cookie challenge](../../smartwebsecurity/concepts/rules.md#client-checks).

{% endlist %}

For descriptions of the charts and metrics, see [here](../../smartwebsecurity/operations/monitoring.md).

## Set up load limitations {#rate-limiter}

After setting up and testing a security profile, set limitations for the number of requests. This will keep your service alive in case of accidental traffic spikes or request flooding during DDoS attacks.

Request limitations are set in an advanced rate limiter (ARL) profile. It runs checks after the security profile and only works with the traffic that passed the initial verification. Unlike security profile rules, ARL rules can be triggered simultaneously. In this case, a higher priority rule applies to the traffic.

To set a request limitation, estimate your standard service load first. If you use an L7 load balancer, in the {{ sws-name }} monitoring section, look at the [Inbound total RPS](../../smartwebsecurity/operations/monitoring.md#monitoring-dashboards) chart, which shows the total number of incoming requests per second. Set the request limit with a small margin. Instead of setting a limit for the whole traffic, you can set one by certain [conditions](../../smartwebsecurity/concepts/conditions.md), e.g., by region, by IP address range or list, by request address, etc.

### Create an ARL profile {#arl-create}

{% list tabs group=instructions %}

- Management console {#console}

  1. In the [management console]({{ link-console-main }}), select the folder containing the security profile.
  1. [Navigate]({{ link-console-main }}/link/smartwebsecurity) to **{{ ui-key.yacloud.iam.folder.dashboard.label_smartwebsecurity }}**.
  1. In the left-hand panel, select ![image](../../_assets/smartwebsecurity/arl.svg) **{{ ui-key.yacloud.smart-web-security.arl.label_profiles }}** and click **{{ ui-key.yacloud.smart-web-security.arl.label_create-profile }}**.
  1. Enter a name for the profile, e.g., `arl-site-protection`.
  1. Click **{{ ui-key.yacloud.common.create }}**.

{% endlist %}

### Set up ARL rules {#arl-configure-rules}

{% list tabs group=instructions %}

- Management console {#console}

  1. On the ARL profile page, click ![plus-sign](../../_assets/console-icons/plus.svg) **{{ ui-key.yacloud.smart-web-security.form.button_add-rule }}**.
  1. Enter a name for the rule, e.g., `arl-rule-1`.
  1. In the **{{ ui-key.yacloud.smart-web-security.arl.column_rule-priority }}** field, set the rule triggering priority, e.g., `1000`.

     Since all ARL profile rules apply after the security profile rules, this priority applies only to ARL rules and is independent of the rule priority in the security profile.
  1. Enable the **{{ ui-key.yacloud.smart-web-security.overview.column_dry-run-rule }} (dry run) mode.
  1. Under **{{ ui-key.yacloud.smart-web-security.waf.title_exclusion-rule-condition-section }}**, select `All traffic` or `On condition`.
  1. To set [traffic conditions](../../smartwebsecurity/concepts/conditions.md), select one or more items from the **Conditions** list:

      {% include [traffic-conditions-list](../../_includes/smartwebsecurity/traffic-conditions-list.md) %}

  1. Under **Request counting**, select how to count requests for limiting:

      * `{{ ui-key.yacloud.smart-web-security.arl.label_rule-without-grouping }}`: Count each request separately.
      * `Grouping by property`: Count the number of request groups sharing one or more properties.
      1. Optionally, enable **Case-sensitive** to put properties with the same values but in different cases into separate groups.

  1. Specify the request limit and select the time interval, e.g., `1000` requests per `1` minute.
  1. Click **{{ ui-key.yacloud.smart-web-security.arl.label_save-rule }}**.

{% endlist %}

### Add your ARL profile to the security profile {#arl-add-to-profile}

{% list tabs group=instructions %}

- Management console {#console}

  1. In the left-hand panel, select ![shield-check](../../_assets/console-icons/shield-check.svg) **{{ ui-key.yacloud.smart-web-security.title_profiles }}**.
  1. Open the `site-protection` security profile.
  1. Click ![image](../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.smart-web-security.overview.action_edit-profile }}**.
  1. From the **{{ ui-key.yacloud.smart-web-security.form.label_arl-profile }}** list, select `arl-site-protection`.
  1. Click **{{ ui-key.yacloud.common.save }}**.

{% endlist %}

### Test the ARL rules {#test-arl-rules}

You normally need to test your ARL rules only once; then the security system can enter its regular operation mode. However, in certain cases, rules might require more testing and adjustment.

To test ARL rules, use a suitable load testing tool with HTTP support.

{% list tabs group=instructions %}

- Management console or {{ monium-name }} {#console}

  1. [Open the `site-protection` security profile logs](#test-sp-rules).
  1. In text mode, add conditions to the query selector for searching ARL rules, keeping the `project`, `cluster`, `service`, and `security_profile_id` labels.

      Here are some condition examples:

      * Requests that exceeded the limit of `arl-rule-1` in logging mode:

        ```text
        meta.arl_dry_run_exceeded_quota_names = "arl-rule-1"
        ```

      * Requests blocked by ARL rules after logging mode was disabled:

        ```text
        meta.arl_verdict = "DENY"
        ```

  1. Click **{{ ui-key.yacloud_monitoring.querystring.action.execute-query }}**.

{% endlist %}

After disabling the **{{ ui-key.yacloud.smart-web-security.overview.column_dry-run-rule }}** mode, use logs and monitoring charts to check the performance of your profile.

{% list tabs group=instructions %}

- Management console {#console}

  1. [Open the monitoring section](../../smartwebsecurity/operations/monitoring.md) in {{ sws-name }}.
  1. Examine the data displayed on the charts:
     * **Allowed by ARL Profile RPS**: Number of incoming requests per second not exceeding the ARL profile limit.
     * **Denied by ARL Profile RPS**: Number of incoming requests per second exceeding the ARL profile limit and blocked.
     * **Redirected to SmartCaptcha by ARL Profile RPS**: Number of incoming requests per second redirected by the ARL profile to {{ captcha-name }} for additional verification.

{% endlist %}

For descriptions of the charts and metrics, see [here](../../smartwebsecurity/operations/monitoring.md#monitoring-dashboards).

## Set up the web application firewall {#firewall}

A web application firewall (WAF) protects your web apps from various vulnerability exploits and requires fine tuning depending on the specific features of your service.

When creating a Cloud WAF profile, you can enable multiple rule sets. For a quick start, we recommend [ML WAF](../../smartwebsecurity/concepts/waf.md#yandex-ml-ruleset) (Yandex Malicious Score) and [Yandex Ruleset](../../smartwebsecurity/concepts/waf.md#yandex-ruleset): they return the least number of false positives.

For added protection, use additional rule sets and tailor them to your service.

A rule you consider critical can be used as a blocking rule. This rule will block all trigger requests regardless of their total score.

You may need to disable certain rules to prevent false positives and create exclusion rules. Since every service is unique, configuring WAF might take a while.

### Create a Cloud WAF profile {#waf-create}

{% list tabs group=instructions %}

- Management console {#console}

  1. In the [management console]({{ link-console-main }}), select the folder containing the security profile.
  1. [Navigate]({{ link-console-main }}/link/smartwebsecurity) to **{{ ui-key.yacloud.iam.folder.dashboard.label_smartwebsecurity }}**.
  1. In the left-hand panel, select ![image](../../_assets/smartwebsecurity/waf.svg) **{{ ui-key.yacloud.smart-web-security.waf.label_profiles }}** and open the **{{ ui-key.yacloud.smart-web-security.cloudWafTab_oR48G }}** tab.
  1. Click **{{ ui-key.yacloud.smart-web-security.WafCreateProfileAction.createWafOrSolidWallProfileButton_6J5WK }}** and select **{{ ui-key.yacloud.smart-web-security.cloudWafProfile_4E82H }}**.
  1. Enter a name for the profile, e.g., `waf-site-protection`.
  1. Enable rule sets, e.g., ML WAF and Yandex Ruleset. To view the rules it includes, click the row with its description.
  1. Click **{{ ui-key.yacloud.common.create }}**.

{% endlist %}

### Configure Yandex Ruleset {#waf-configure-rules}

{% list tabs group=instructions %}

- Management console {#console}

  1. On the Cloud WAF profile page, click ![image](../../_assets/console-icons/gear.svg) **Configure** next to the rule set.
  1. For each group of rules:

      1. Click ![image](../../_assets/console-icons/chevron-down.svg) next to a rule group name to expand it.
      1. Check the rules you included in the set. Add or delete them as needed. When using rules, pay attention to their anomaly scores.
      1. If needed, set one or multiple rules as blocking ones by clicking ![image](../../_assets/console-icons/ban.svg) to the right of the rule. Requests matching such a rule get blocked regardless of the anomaly threshold you set.


{% endlist %}

### Create an exclusion rule {#create-exclusion}

{% list tabs group=instructions %}

- Management console {#console}

  1. Navigate to the **{{ ui-key.yacloud.smart-web-security.waf.title_exclusion-rules }}** tab and click **{{ ui-key.yacloud.smart-web-security.waf.label_create-exclusion-rule }}**.
  1. Enter a name for the [exclusion rule](../../smartwebsecurity/concepts/waf.md#exclusion-rules), e.g., `exception-rule-1`.
  1. Under **{{ ui-key.yacloud.smart-web-security.WafProfileExclusionRuleForm.RulesSection.field_exclude-all_gKv9U }}**, specify rules from the active sets for which the exclusion will apply. You can either select `{{ ui-key.yacloud.smart-web-security.waf.value_exclude-all-yes }}` or specify particular rules from particular sets.
  1. Under **Exclusion condition**, select a scope for the exclusion rule. The rule can be applied to the entire request or its individual parts, i.e., `HTTP body`, `Cookie`, `HTTP header`, and `Query params`.
  1. Under **{{ ui-key.yacloud.smart-web-security.waf.title_exclusion-rule-condition-section }}**, select the triggering [conditions](../../smartwebsecurity/concepts/conditions.md) for the exclusion rule.

      If you leave the **{{ ui-key.yacloud.smart-web-security.overview.column_rule-conditions }}** field empty, the exclusion rule will apply to all traffic.

  1. Click **{{ ui-key.yacloud.common.create }}**.

{% endlist %}

### Add your Cloud WAF profile to the security profile {#waf-add-to-profile}

{% list tabs group=instructions %}

- Management console {#console}

  1. In the left-hand panel, select ![shield-check](../../_assets/console-icons/shield-check.svg) **{{ ui-key.yacloud.smart-web-security.title_profiles }}**.
  1. Open the `site-protection` security profile.
  1. Click ![plus-sign](../../_assets/console-icons/plus.svg) **{{ ui-key.yacloud.smart-web-security.form.button_add-rule }}**.
  1. Enter a name for the rule, e.g., `waf-rule-1`.
  1. Set a higher priority for the rule than that of the Smart Protection rules, e.g., `1111`.
  1. Enable **{{ ui-key.yacloud.smart-web-security.overview.column_dry-run-rule }}**.
  1. Select **{{ ui-key.yacloud.smart-web-security.overview.column_type }}** for `{{ ui-key.yacloud.smart-web-security.overview.label_waf-rule }}`.
  1. In the list of WAF profiles, select `waf-site-protection`.
  1. Click **{{ ui-key.yacloud.common.add }}**.

{% endlist %}

### Test the WAF rules {#test-waf-rules}

{% list tabs group=instructions %}

- Management console or {{ monium-name }} {#console}

  1. [Open the `site-protection` security profile logs](#test-sp-rules).
  1. In text mode, add conditions to the query selector for searching WAF rules, keeping the `project`, `cluster`, `service`, and `security_profile_id` labels.

      Here are some condition examples:

      * Requests that would have been blocked by the `waf-site-protection` profile in logging mode:

        ```text
        meta.dry_run_waf_profile_name = "waf-site-protection", meta.dry_run_matched_rule_verdict = "DENY"
        ```

      * Requests blocked by WAF rules after logging mode was disabled:

        ```text
        module_type = "WAF", meta.matched_rule_verdict = "DENY"
        ```

  1. Click **{{ ui-key.yacloud_monitoring.querystring.action.execute-query }}**.

{% endlist %}

{% include [waf-tuning-recommendation](../../_includes/smartwebsecurity/waf-tuning-recommendation.md) %}

## Further configuration of security policies {#further-configuration}

Each time you update or add security profile, WAF, or ARL rules, enable the **{{ ui-key.yacloud.smart-web-security.overview.column_dry-run-rule }}** mode. Activate a rule only after the logs confirm that it works correctly. This way you will avoid false positives and ensure stable operation of your web app.
