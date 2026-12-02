---
alternate:
  - href: en/smartwebsecurity/quickstart.md
    type: text/markdown
    title: Markdown version
---
# Getting started with {{ sws-full-name }}

{{ sws-name }} protects web applications against DDoS attacks, bots, and vulnerability exploits. The primary protection component is a security profile containing rules for inspecting incoming traffic. You can associate it with an [L7 load balancer](*l7-balancer), an [API gateway](*api-gateway), or a [domain](*domain).

Within a security profile, Smart Protection detects DDoS attacks and bots, while {{ captcha-name }} helps distinguish humans from bots. You can also attach Cloud WAF profiles to protect against vulnerability exploits and Advanced Rate Limiter (ARL) profiles to cap request rates over a set time window.

For large and business-critical applications, SolidWall WAF is also available. Service analysts configure its rules and handle ongoing maintenance. To set up SolidWall WAF only, proceed to [{#T}](tutorials/solidwall-waf.md).

## Setup steps {#steps}

* [Get your cloud ready](#before-you-begin).
* [Create and configure a resource that needs protection](#resource-create).
* [Create and check a security profile](#security-profile).
* [Connect a security profile to the resource](#profile-connect).
* [Test the security profile](#monitoring).
* Optionally, [create and connect a Cloud WAF profile](#waf).
* Optionally, [create and connect an ARL profile](#arl).

Set up your protection tools incrementally. First, test new and modified rules in **{{ ui-key.yacloud.smart-web-security.overview.column_dry-run-rule }}** mode and [analyze the logs](operations/configure-logging.md).

If you are having problems configuring {{ sws-name }}:

* For the Business and Premium [support plans](../support/pricing.md), contact [support]({{ link-console-support }}).
* In other cases, contact your account manager to get you in touch with their support team.


## Get your cloud ready {#before-you-begin}

{% include [before-you-begin](../_tutorials/_tutorials_includes/before-you-begin.md) %}


## Create and configure a resource that needs protection {#resource-create}

{% list tabs group=resources %}

- L7 load balancer {#balancer}

  {{ alb-name }} evenly distributes incoming traffic between nodes, thus preventing overload and improving fault tolerance. If you have no L7 load balancer set up yet, you can deploy a [test infrastructure](tutorials/balancer-with-sws-profile/index.md).

- API gateway {#api-gateway}

  API gateway is the single entry point for APIs of various services, enabling requests management, routing, authentication, and so forth. If you have no API gateway configured, you can deploy one with a [test specification](../api-gateway/tutorials/api-gw-sws-integration.md).

- Domain {#domain}

  For domain-based application protection, {{ sws-name }} provides a proxy server with load balancing, request analysis and routing, and basic [DDoS protection](../vpc/ddos-protection/).

  The proxy server has an MTU limit of 1,450 bytes for all packets.

  {% include [preview-domain](../_includes/smartwebsecurity/preview-domain.md)%}


  ### Prepare data about the resource {#domain-info}

    * Address of the domain the web application is running on. You need access to the domain management interface to update the A record.
    * Server IP address, port and protocol used by the web application.
    * Valid private key and TLS certificate for this domain in [PEM](https://en.wikipedia.org/wiki/Privacy-Enhanced_Mail)-encoded format. Certificates with RSA-2048 and RSA-4096 keys are supported.


  ### Create a proxy server {#create-proxy}

  {% include [roles-for-creating-proxy-notice](../_includes/smartwebsecurity/roles-for-creating-proxy-notice.md)%}

  {% list tabs group=instructions %}

  - Management console {#console}

    1. In the [management console]({{ link-console-main }}), select the folder.
    1. [Navigate]({{ link-console-main }}/link/smartwebsecurity) to **{{ ui-key.yacloud.iam.folder.dashboard.label_smartwebsecurity }}**.
    1. In the left-hand panel, select ![domain-protection-icon](../_assets/smartwebsecurity/domain-protection-icon.svg) **{{ ui-key.yacloud.smart-web-security.label_domain-protection }}**.
    1. Click **{{ ui-key.yacloud.smart-web-security.ProxyServers.createProxyServer_jatYQ }}**.
    1. Enter a name for the proxy server, e.g., `test-proxy`.
    1. Optionally, enable **{{ ui-key.yacloud.smart-web-security.ProxyServerForm.swith-enable-logging_e42nT }}** and select a [log group](../logging/migration-to-monium.md) in {{ cloud-logging-name }} or [create a new one](../logging/migration-to-monium.md).

       To reduce the volume of logs, set up a discard rule:

       1. Under **{{ ui-key.yacloud.smart-web-security.ProxyServerForm.discard-rules-title_xn6cP }}**, click **{{ ui-key.yacloud.smart-web-security.ProxyServerForm.add-rule_fnmLk }}**.
       1. Select HTTP codes or HTTP code classes and specify what share of logs to discard.

    1. Click **{{ ui-key.yacloud.smart-web-security.ProxyServerFormCreate.createServer_sycVk }}**.

        {% include [after-proxy-create](../_includes/smartwebsecurity/after-proxy-create.md) %}

  {% endlist %}


  ### Add a domain {#add-domain}

  {% list tabs group=instructions %}

  - Management console {#console}

    1. Navigate to the **{{ ui-key.yacloud.smart-web-security.label_domain-protection-domains }}** tab and click **{{ ui-key.yacloud.smart-web-security.ProxyServer.Domains.createDomain_49MGX }}**.
    1. Enter the address of the domain your web application is in, e.g., `example.com`.
    1. Click **{{ ui-key.yacloud.common.continue }}**.
    1. Select the connection type used by your application. We recommend the secure **{{ ui-key.yacloud.smart-web-security.DomainForm.ConnectionSection.https_qWPJb }}** protocol.
    1. If you use [{{ certificate-manager-name }}](../certificate-manager/) and have added your domain certificate to it, select it from the list.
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

  1. {% include [create-proxy-a-record](../_includes/smartwebsecurity/create-proxy-a-record.md) %}
  1. {% include [limit-traffic-to-yc](../_includes/smartwebsecurity/limit-traffic-to-yc.md) %}


  ### Check your resource status {#check-status}

  {% list tabs group=instructions %}

  - Management console {#console}

    {% include [validate-resource-stats](../_includes/smartwebsecurity/validate-resource-stats.md) %}

  {% endlist %}

{% endlist %}


## Create and check a security profile {#security-profile}

### Create a security profile {#profile-create}

{% include [user-data-to-ml](../_includes/smartwebsecurity/user-data-to-ml.md)%}

{% list tabs group=instructions %}

- Management console {#console}

  1. In the [management console]({{ link-console-main }}), select the folder containing the protected resources.
  1. [Navigate]({{ link-console-main }}/link/smartwebsecurity) to **{{ ui-key.yacloud.iam.folder.dashboard.label_smartwebsecurity }}**.
  1. In the left-hand panel, select ![shield-check](../_assets/console-icons/shield-check.svg) **{{ ui-key.yacloud.smart-web-security.title_profiles }}**.
  1. Click **{{ ui-key.yacloud.smart-web-security.action_empty }}** and select `{{ ui-key.yacloud.smart-web-security.title_default-template }}`.

      {% include [pre-configured-profile](../_includes/smartwebsecurity/pre-configured-profile.md) %}

      {% include [smart-protection-tip](../_includes/smartwebsecurity/smart-protection-tip.md) %}

  1. Enter a name for the profile, e.g., `test-sp1`.
  1. In the **{{ ui-key.yacloud.smart-web-security.form.label_default-action }}** field, select `{{ ui-key.yacloud.smart-web-security.form.label_action-deny }}`.
  1. Optionally, enable or disable the use of HTTP request info to improve your machine learning models under **{{ ui-key.yacloud.component.disallow-data-processing.title_ml-model-training }}**.
  1. Click **{{ ui-key.yacloud.common.create }}**.

{% endlist %}

For security profile configuration guidelines, see [{#T}](tutorials/sws-basic-protection.md).


### Check your security profile settings {#profile-check}

{% list tabs group=instructions %}

- Management console {#console}

  1. Select the `test-sp1` profile you created earlier.
  1. Make sure the **{{ ui-key.yacloud.smart-web-security.overview.title_security-rules }}** tab contains a rule with the following parameters:

      * **{{ ui-key.yacloud.smart-web-security.overview.column_type }}**: `{{ ui-key.yacloud.smart-web-security.overview.label_smart-protection-rule }}`.
      * **{{ ui-key.yacloud.smart-web-security.overview.column_action-type }}**: `{{ ui-key.yacloud.smart-web-security.overview.cell_mode-api }}`.
      * **{{ ui-key.yacloud.smart-web-security.overview.column_rule-conditions }}**: `{{ ui-key.yacloud.component.condition-column.condition_full-trafic }}`.

      This rule sends all incoming traffic of the protected resource for an automatic check using ML and behavioral analysis algorithms. As a result of this check:

      * Legitimate requests are routed to the protected resource.
      * Illegitimate requests and attacks are blocked.

{% endlist %}


## Connect a security profile to the resource {#profile-connect}

The connection method depends on the resource type.

{% list tabs %}

- L7 load balancer {#balancer}

  If the load balancer is managed by an {{ alb-name }} [ingress controller](../application-load-balancer/tools/k8s-ingress-controller/index.md), use the [ingress resource annotation](../application-load-balancer/k8s-ref/ingress.md#annot-security-profile-id).

  To connect a virtual host:

  {% include [host-connect](../_includes/smartwebsecurity/security-profile-host-connect.md) %}

- API gateway {#api-gateway}

  To connect an API gateway:

  {% include [api-gateway-connect](../_includes/smartwebsecurity/security-profile-api-gateway-connect.md) %}

- Domain {#domain}

  To connect a domain:

  {% include [domain-connect](../_includes/smartwebsecurity/security-profile-domain-connect.md) %}

{% endlist %}


## Monitor the security profile operation {#monitoring}

{% list tabs group=instructions %}

- Management console {#console}

  {% include [view-metrics](../_includes/smartwebsecurity/view-metrics.md) %}

  View the [charts](operations/monitoring.md) of allowed and blocked requests.

{% endlist %}


## Create and connect a Cloud WAF profile {#waf}

Cloud WAF allows using rule sets to protect web applications against various cyber attacks. We recommend configuring your Cloud WAF profile only after setting up and testing the basic rules and Smart Protection rules in the security profile.


### Create a Cloud WAF profile {#waf-create}

{% list tabs group=instructions %}

- Management console {#console}

  1. In the [management console]({{ link-console-main }}), select the folder where you want to create a Cloud WAF profile.
  1. [Navigate]({{ link-console-main }}/link/smartwebsecurity) to **{{ ui-key.yacloud.iam.folder.dashboard.label_smartwebsecurity }}**.
  1. In the left-hand panel, select ![image](../_assets/smartwebsecurity/waf.svg) **{{ ui-key.yacloud.smart-web-security.waf.label_profiles }}** and open the **{{ ui-key.yacloud.smart-web-security.cloudWafTab_oR48G }}** tab.
  1. Click **{{ ui-key.yacloud.smart-web-security.WafCreateProfileAction.createWafOrSolidWallProfileButton_6J5WK }}** and select **{{ ui-key.yacloud.smart-web-security.cloudWafProfile_4E82H }}**.
  1. Enter a name for the profile, e.g., `test-waf-profile-1`.
  1. Enable a rule set, e.g., the [OWASP Core Rule Set](https://coreruleset.org/), and make sure to use its latest version. To view the rules it includes, click the row with its description.
  1. Click **{{ ui-key.yacloud.common.create }}**.

{% endlist %}


### Configuring a rule set {#waf-configure-rules}

{% list tabs group=instructions %}

- Management console {#console}

  1. On the Cloud WAF profile overview page that opens, click ![image](../_assets/console-icons/gear.svg) **Configure** next to the rule set.
  1. Set the **{{ ui-key.yacloud.smart-web-security.waf.label_anomaly-threshold }}**, which is the total [anomaly](concepts/waf.md#anomaly) score of triggered rules that results in blocking the request, e.g., `{{ ui-key.yacloud.smart-web-security.waf.label_anomaly-medium }}`.

      We recommend that you start with an anomaly threshold of `25` and gradually reduce it to `5`. To reduce the anomaly threshold, address WAF false positives triggered by legitimate requests. To do so, select rules from the basic set and configure [exclusion rules](#create-exclusion). You can use the **{{ ui-key.yacloud.smart-web-security.overview.column_dry-run-rule }} (dry-run)** mode in the security profile to test various anomaly thresholds.

  1. Set a **{{ ui-key.yacloud.smart-web-security.waf.label_paranoia-level }}**, e.g., `{{ ui-key.yacloud.smart-web-security.waf.label_paranoia-option-1 }}`.

      The [paranoia level](concepts/waf.md#paranoia) classifies rules based on how aggressive they are. The higher the paranoia level, the better the protection, but also the greater the risk of WAF false positives.

  1. Check the rules you included in the set. Add or delete them as needed. When using rules, pay attention to their anomaly scores and paranoia levels.

  You can make any rule in the set the blocking one. Requests matching such a rule get blocked regardless of the anomaly threshold you set. To turn a rule into a blocking one, click ![image](../_assets/console-icons/ban.svg) on its right. If the **{{ ui-key.yacloud.smart-web-security.overview.column_dry-run-rule }}(dry-run)** mode is enabled in the security profile, requests will not be blocked even when if they match the blocking rules.

{% endlist %}


### Create an exclusion rule {#create-exclusion}

{% list tabs group=instructions %}

- Management console {#console}

  1. Navigate to the **{{ ui-key.yacloud.smart-web-security.waf.title_exclusion-rules }}** tab and click **{{ ui-key.yacloud.smart-web-security.waf.label_create-exclusion-rule }}**.
  1. Enter a name for the [exclusion rule](concepts/waf.md#exclusion-rules), e.g., `exception-rule-1`.
  1. Under **{{ ui-key.yacloud.smart-web-security.WafProfileExclusionRuleForm.RulesSection.field_exclude-all_gKv9U }}**, specify rules from the basic set for which the exclusion will apply. You can either select `{{ ui-key.yacloud.smart-web-security.waf.value_exclude-all-yes }}` or specify particular rules.
  1. Under **Exclusion condition**, select a scope for the exclusion rule. The rule can be applied to the entire request or to its individual parts, i.e., `HTTP body`, `Cookie`, `HTTP header` and `Query params`.
  1. Under **{{ ui-key.yacloud.smart-web-security.waf.title_exclusion-rule-condition-section }}**, select the triggering [conditions](concepts/conditions.md) for the exclusion rule.

      If you leave the **{{ ui-key.yacloud.smart-web-security.overview.column_rule-conditions }}** field empty, the exclusion rule will apply to all traffic.

  1. Click **{{ ui-key.yacloud.common.create }}**.

{% endlist %}


### Connect the Cloud WAF profile to the security profile {#waf-connect}

{% list tabs group=instructions %}

- Management console {#console}

  1. Navigate to the ![image](../_assets/console-icons/shield-check.svg) **{{ ui-key.yacloud.smart-web-security.title_profiles }}** tab.
  1. From the list, select the security profile to connect your Cloud WAF profile to, e.g., `test-sp1`.
  1. Click ![plus-sign](../_assets/console-icons/plus.svg) **{{ ui-key.yacloud.smart-web-security.form.button_add-rule }}**.
  1. Enter a name for the rule, e.g., `waf-rule-1`.
  1. In the **{{ ui-key.yacloud.smartcaptcha.field_security-rule_priority }}** field, set a value higher than that of the Smart Protection rules already existing in the security profile, e.g., `888800`.
  1. Optionally, to test your Cloud WAF profile and simulate false positives triggered by legitimate requests, use the **{{ ui-key.yacloud.smart-web-security.overview.column_dry-run-rule }} (dry-run)** mode in the security profile.
  1. In the **Rule type** field, select `{{ ui-key.yacloud.smart-web-security.overview.label_waf-rule }}`.
  1. In the **{{ ui-key.yacloud.smart-web-security.overview.title_waf-profile }}** field, select the previously created profile named `test-waf-profile-1`.
  1. In the **{{ ui-key.yacloud.smart-web-security.overview.column_action-type }}** field, select `{{ ui-key.yacloud.smart-web-security.overview.cell_mode-full }}`.
  1. If required, set the [conditions](concepts/conditions.md) for traffic mapping.
  1. Click **{{ ui-key.yacloud.common.add }}**.

{% endlist %}


## Create and connect an ARL profile {#arl}

ARL allows limiting the number of requests to the protected resource to prevent an overload.


### Create an ARL profile {#arl-create}

{% list tabs group=instructions %}

- Management console {#console}

  1. In the [management console]({{ link-console-main }}), select the folder where you want to create an ARL profile.
  1. [Navigate]({{ link-console-main }}/link/smartwebsecurity) to **{{ ui-key.yacloud.iam.folder.dashboard.label_smartwebsecurity }}**.
  1. Go to the ![image](../_assets/smartwebsecurity/arl.svg) **{{ ui-key.yacloud.smart-web-security.arl.label_profiles }}** tab and click **{{ ui-key.yacloud.smart-web-security.arl.label_create-profile }}**.
  1. Enter a name for the profile, e.g., `test-arl-profile-1`.
  1. Add a profile description and labels if needed.
  1. Click **{{ ui-key.yacloud.common.create }}**.

{% endlist %}


### Configure rules {#arl-configure-rules}

{% list tabs group=instructions %}

- Management console {#console}

  1. On the ARL profile overview page that opens, click ![plus](../_assets/console-icons/plus.svg) **{{ ui-key.yacloud.smart-web-security.form.button_add-rule }}**.
  1. Enter a name for the rule, e.g., `arl-rule-1`.
  1. In the **{{ ui-key.yacloud.smartcaptcha.field_security-rule_priority }}** field, set the rule priority within the ARL profile, e.g., `1000`.
  1. Optionally, to test the ARL rule, enable the **{{ ui-key.yacloud.smart-web-security.overview.column_dry-run-rule }} (dry run)** mode. Requests will not be blocked in this mode.
  1. Under **{{ ui-key.yacloud.smart-web-security.waf.title_exclusion-rule-condition-section }}**, select `All traffic` or `On condition`.
  1. To set [traffic conditions](concepts/conditions.md), select one or more items from the **Conditions** list:

      {% include [traffic-conditions-list](../_includes/smartwebsecurity/traffic-conditions-list.md) %}

  1. Under **Request counting**, select how to count requests for limiting:

      * `{{ ui-key.yacloud.smart-web-security.arl.label_rule-without-grouping }}`: Count each request separately.
      * `Grouping by property`: Count the number of request groups sharing one or more properties.

      1. Select a grouping property:

          * `Request path`: Request path.
          * `{{ ui-key.yacloud.component.condition-column.condition_name-httpMethod }}`: Request method.
          * `IP address`: IP address the request originates from.
          * `Region`: IP address region of the requests.
          * `{{ ui-key.yacloud.component.condition-column.condition_name-host }}`: Domain receiving the request.
          * `HTTP cookie`: String in the cookie header.
          * `{{ ui-key.yacloud.component.condition-column.condition_name-header }}`: HTTP header string.
          * `Query params`: String in the request parameters.

      1. Optionally, enable **Case-sensitive** to put properties with the same values in different cases into different groups.

  1. Specify the request limit and select the time interval, e.g., `1000` requests per `1` minute.
  1. {% include [arl-rule-action-over-limit](../_includes/smartwebsecurity/arl-rule-action-over-limit.md) %}
  1. Click **{{ ui-key.yacloud.smart-web-security.arl.label_save-rule }}**.

{% endlist %}


### Connect your ARL profile to the security profile {#arl-connect}

{% list tabs group=instructions %}

- Management console {#console}

  1. Navigate to the ![image](../_assets/console-icons/shield-check.svg) **{{ ui-key.yacloud.smart-web-security.title_profiles }}** tab.
  1. From the list, select the security profile to connect your ARL profile to, e.g., `test-sp1`.
  1. Click ![image](../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.smart-web-security.overview.action_edit-profile }}**.
  1. In the **{{ ui-key.yacloud.smart-web-security.form.label_arl-profile }}** list, select the previously created `test-arl-profile-1`.
  1. Click **{{ ui-key.yacloud.common.save }}**.

{% endlist %}


#### Useful links {#see-also}

* [{#T}](operations/profile-create.md)
* [{#T}](tutorials/sws-basic-protection.md)

[*l7-balancer]: {% include notitle [l7-balancer](../_popups/application-load-balancer/l7-balancer.md) %}

[*api-gateway]: {% include notitle [api-gateway](../_popups/api-gateway/api-gateway.md) %}

[*domain]: {% include notitle [domain](../_popups/sws/domain.md) %}
