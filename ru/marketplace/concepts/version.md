---
alternate:
  - href: ru/marketplace/concepts/version.md
    type: text/markdown
    title: Markdown version
---
# Версия

_Версия_ — это вариант программного продукта и информация о нем.

Версия может содержать:

* {{ compute-name }} — образ диска с предустановленным программным обеспечением для виртуальной машины.
* {{ managed-k8s-name }} — ссылку на спецификацию продукта, загруженную в {{ objstorage-name }}.
* {{ cos-name }} — [спецификацию Docker Compose](../../cos/concepts/coi-specifications.md#compose-spec) для запуска контейнеров на виртуальной машине и требования к ее конфигурации.
* {{ baremetal-name }} — [образ для выделенного сервера](baremetal-product.md#create). Это архив с полной копией файловой системы Linux.
* SaaS (Software as a Service) — ссылку на страницу сервиса. При переходе по ссылке {{ marketplace-short-name }} [передает сервису токен](../license-manager/saas/api-ref/quickstart.md).
