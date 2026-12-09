---
title: '{{ TF }} reference for {{ cloud-registry-full-name }}'
description: This page lists {{ TF }} provider resources and data sources supported by {{ cloud-registry-full-name }}.
alternate:
  - href: en/cloud-registry/tf-ref.md
    type: text/markdown
    title: Markdown version
---

# {{ TF }} reference for {{ cloud-registry-full-name }}

{% include [terraform-ref-intro](../_includes/terraform-ref-intro.md) %}

## Resources {#resources}

{{ cloud-registry-name }} supports the following {{ TF }} provider resources:

| **{{ TF }} resource** | **{{ yandex-cloud }} resource** |
| --- | --- |
| [yandex_cloudregistry_registry]({{ tf-provider-resources-link }}/cloudregistry_registry) | [Registry](./concepts/registry.md) |
| [yandex_cloudregistry_registry_iam_binding]({{ tf-provider-resources-link }}/cloudregistry_registry_iam_binding) | [Assigning](../iam/concepts/access-control/index.md#access-bindings) access permissions for a registry |
| [yandex_cloudregistry_registry_iam_member]({{ tf-provider-resources-link }}/cloudregistry_registry_iam_member) | [Assigning](../iam/concepts/access-control/index.md#access-bindings) access permissions for a registry |
| [yandex_cloudregistry_registry_ip_permission]({{ tf-provider-resources-link }}/cloudregistry_registry_ip_permission) | IP address access policy |
| [yandex_cloudregistry_lifecycle_policy]({{ tf-provider-resources-link }}/cloudregistry_lifecycle_policy) | [Lifecycle policy](./concepts/lifecycle-policy.md) |
| [yandex_cloudregistry_scan_policy]({{ tf-provider-resources-link }}/cloudregistry_scan_policy) | Scan policy |
| [yandex_cloudregistry_folder]({{ tf-provider-resources-link }}/cloudregistry_folder) | Artifact storage directory |
| [yandex_cloudregistry_folder_iam_binding]({{ tf-provider-resources-link }}/cloudregistry_folder_iam_binding) | [Assigning](../iam/concepts/access-control/index.md#access-bindings) access permissions for a directory |
| [yandex_cloudregistry_folder_iam_member]({{ tf-provider-resources-link }}/cloudregistry_folder_iam_member) | [Assigning](../iam/concepts/access-control/index.md#access-bindings) access permissions for a directory |

## Data sources {#data-sources}

{{ cloud-registry-name }} supports the following {{ TF }} provider data sources:

| **{{ TF }} data source** | **Description** |
| --- | --- |
| [yandex_cloudregistry_registry]({{ tf-provider-datasources-link }}/cloudregistry_registry) | [Registry](./concepts/registry.md) information |
| [yandex_cloudregistry_registry_ip_permission]({{ tf-provider-datasources-link }}/cloudregistry_registry_ip_permission) | IP address access policy info |
| [yandex_cloudregistry_lifecycle_policy]({{ tf-provider-datasources-link }}/cloudregistry_lifecycle_policy) | [Lifecycle policy](./concepts/lifecycle-policy.md) information |
| [yandex_cloudregistry_scan_policy]({{ tf-provider-datasources-link }}/cloudregistry_scan_policy) | Scan policy information |
| [yandex_cloudregistry_folder]({{ tf-provider-datasources-link }}/cloudregistry_folder) | Directory information |