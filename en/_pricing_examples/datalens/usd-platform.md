#|
|| **Expense item** | **Monthly calculation** | **Cost** ||
|| BI seat | One seat per {{ datalens-name }} instance is free of charge | {% calc [currency=USD] 0 %} ||
|| {{ TR }} cluster, 8 vCPUs and 32 GB of RAM | (8 × {% calc [currency=USD] 1,64 / 122 %} + 32 × {% calc [currency=USD] 0,44 / 122 %}) × {% calc 30 × 24 %} | {% calc [currency=USD] (8 × 1,64 + 32 × 0,44) × 30 × 24 / 122 %} ||
|| {{ SPRK }} cluster, 4 vCPUs and 16 GB of RAM | (4 × {% calc [currency=USD] 1,64 / 122 %} + 16 × {% calc [currency=USD] 0,44 / 122 %}) × {% calc 30 × 24 %} | {% calc [currency=USD] (4 × 1,64 + 16 × 0,44) × 30 × 24 / 122 %} ||
|| Storing 100 GB in {{ objstorage-name }} at the standard rate | (100 − 1) × {{ sku|USD|storage.bucket.used_space.standard|pricingRate.720|month|string }} | {% calc [currency=USD] (100 - 1) × {{ sku|USD|storage.bucket.used_space.standard|pricingRate.720|month|number }} %} ||
|| [S3 operations]({{ link-docs }}/storage/pricing#prices-operations) at standard rates | {% calc [currency=USD] (45,53 + 13,66 + 8,58 + 7,80) / 122 %} × 30 | {% calc [currency=USD] (45,53 + 13,66 + 8,58 + 7,80) × 30 / 122 %} ||
|| One [NAT gateway]({{ link-docs }}/vpc/pricing#nat-gateways) | {% calc [currency=USD] {{ sku|USD|vpc.gateway.shared_egress_gateway.v1|number }} × 24 %} × 30 | {% calc [currency=USD] {{ sku|USD|vpc.gateway.shared_egress_gateway.v1|number }} × 24 × 30 %} ||
|| Log ingestion in {{ monium-name }} | {% calc [currency=USD] 0,57 / 122 %} × 30 | {% calc [currency=USD] 0,57 × 30 / 122 %} ||
|| [Outgoing traffic]({{ link-docs }}/storage/pricing#prices-traffic) from {{ objstorage-name }} to the internet | The first 100 GB per month are free of charge | {% calc [currency=USD] 0 %} ||
|#

The first gigabyte of [standard storage]({{ link-docs }}/storage/pricing#standard-storage) is free each month. Of the 100 GB in this example, you pay for {% calc 100 - 1 %} GB. Data in the bucket does not count toward the workspace's SSD storage.

To estimate the cost of S3 operations, use the charges for one day from your billing data. Suppose you were charged {% calc [currency=USD] 45,53 / 122 %} for `GET`, {% calc [currency=USD] 13,66 / 122 %} for `HEAD`, {% calc [currency=USD] 8,58 / 122 %} for `PUT`, and {% calc [currency=USD] 7,80 / 122 %} for `LIST`. The daily total is {% calc [currency=USD] (45,53 + 13,66 + 8,58 + 7,80) / 122 %}. At the same daily workload, the cost for 30 days is {% calc [currency=USD] (45,53 + 13,66 + 8,58 + 7,80) × 30 / 122 %}. The billed amounts already account for free operations, so you do not need to deduct them again.

In this example, the NAT gateway runs 24 hours a day at {{ sku|USD|vpc.gateway.shared_egress_gateway.v1|string }} per hour. To estimate the cost of log ingestion in {{ monium-name }}, we use the charges for one day from the billing data.

**The total for 30 days is {% calc [currency=USD] ((8 + 4) × 1,64 + (32 + 16) × 0,44) × 30 × 24 / 122 + (100 - 1) × {{ sku|USD|storage.bucket.used_space.standard|pricingRate.720|month|number }} + (45,53 + 13,66 + 8,58 + 7,80 + 0,57) × 30 / 122 + {{ sku|USD|vpc.gateway.shared_egress_gateway.v1|number }} × 24 × 30 %}**, including {% calc [currency=USD] ((8 + 4) × 1,64 + (32 + 16) × 0,44) × 30 × 24 / 122 %} for cluster computing resources. The estimate excludes workspaces and node disks. The cost may change if you change the number of seats, scale the clusters, or stop them.
