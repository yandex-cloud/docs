---
title: Как создать продукт в кабинете партнера {{ marketplace-full-name }}
description: Следуя данной инструкции, вы сможете создать продукт в кабинете партнера {{ marketplace-full-name }}.
alternate:
  - href: ru/marketplace/operations/create-product.md
    type: text/markdown
    title: Markdown version
---

# Создание продукта в кабинете партнера {{ marketplace-short-name }}

Вы можете добавить в {{ marketplace-short-name }} разные типы продуктов:

* {{ compute-full-name }} — загрузите [образ на базе Linux](../concepts/compute-product.md#create).
* {{ managed-k8s-full-name }} — загрузите Helm-чарт и все входящие в него Docker-образы в [реестр](../../container-registry/concepts/registry.md) {{ yandex-cloud }}. Подробнее в [{#T}](../concepts/kubernetes-product.md).
* {{ cos-full-name }} (COS) — подготовьте [спецификацию Docker Compose](../../cos/concepts/coi-specifications.md#compose-spec) в формате YAML и определите требования к конфигурации виртуальной машины.
* {{ baremetal-full-name }} — создайте [образ на базе Linux](../concepts/baremetal-product.md#create) в формате `tar.gz` или `tar.bz2` и загрузите его в {{ yandex-cloud }}.
* SaaS (Software as a Service) — подготовьте ссылку на страницу вашего сервиса, на которую пользователи будут переходить из {{ marketplace-short-name }}. Подробнее о [настройке интеграции с {{ license-manager }} SaaS API](../license-manager/saas/api-ref/quickstart.md).


## Создать заявку на утверждение продукта {#create-prod}

{% include [product](../../_includes/marketplace/product-new.md) %}