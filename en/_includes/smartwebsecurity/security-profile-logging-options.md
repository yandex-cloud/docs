1. Under **{{ ui-key.yacloud.smart-web-security.SecurityProfileForm.LoggingSection.rulesSectionTitle_i1Fuw }}**, select the rule types:

   * **{{ ui-key.yacloud.smart-web-security.baseRulesTitle_xcJEe }}**.
   * **{{ ui-key.yacloud.smart-web-security.overview.label_smart-protection-rule }}**.
   * **{{ ui-key.yacloud.smart-web-security.overview.label_waf-rule }}**.
   * **{{ ui-key.yacloud.smart-web-security.arlTitle_e3MD8 }}**.

1. Under **{{ ui-key.yacloud.smart-web-security.SecurityProfileForm.LoggingSection.requestsSectionTitle_jMc7W }}**, select the verdicts:

   * **ALLOW**.
   * **DENY**.
   * **Sent for challenge**: **CAPTCHA** or **JS challenge**.

1. For requests with the `ALLOW` verdict, specify the percentage of logs to skip in the **{{ ui-key.yacloud.smart-web-security.SecurityProfileForm.LoggingSection.allowPercentageTitle_3334 }}** field: `0%` to log all requests, and `100%` to log none.
