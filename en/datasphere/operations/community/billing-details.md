---
title: How to view {{ ml-platform-full-name }} usage details
description: In this guide, you will learn how to view your {{ ml-platform-name }} usage details.
alternate:
  - href: en/datasphere/operations/community/billing-details.md
    type: text/markdown
    title: Markdown version
---

# Viewing {{ ml-platform-name }} usage details

You can get your {{ ml-platform-name }} usage details in the [{{ billing-name }}]({{ link-console-billing }}) interface:

1. Select the billing account linked to the {{ ml-platform-name }} community.
1. Navigate to the **{{ ui-key.yacloud_billing_account.create-detail-export-dialog.field_detail-type }}** tab in the **By service** section.
1. In the **Services:** field, select {{ ml-platform-name }}.
1. Go to the **By labels** tab.
1. Select the relevant chart display parameters:
   * In the **Consumption for** field, select a time range for the chart.
   * In the **Label key:** field, select the {{ ml-platform-name }} resources you want to view the details for.
   * In the **Grouping:** field, select the data aggregating range.
   * Configure additional filters in the **Filters** field as needed.

The chart automatically refreshes as parameters change.
