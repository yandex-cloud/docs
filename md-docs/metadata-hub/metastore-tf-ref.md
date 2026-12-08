[Документация Yandex Cloud](../index.md) > [Yandex MetaData Hub](index.md) > Apache Hive™ Metastore > Справочник Terraform

# Справочник Terraform для Apache Hive™ Metastore

[Terraform](https://www.terraform.io/) позволяет быстро создать облачную инфраструктуру в Yandex Cloud и управлять ею с помощью файлов конфигураций. В файлах конфигураций хранится описание инфраструктуры на языке HCL (HashiCorp Configuration Language). При изменении файлов конфигураций Terraform автоматически определяет, какая часть вашей конфигурации уже развернута, что следует добавить или удалить.

Terraform распространяется под лицензией [Business Source License](https://github.com/hashicorp/terraform/blob/main/LICENSE), а [провайдер Yandex Cloud для Terraform](https://github.com/yandex-cloud/terraform-provider-yandex) — под лицензией [MPL-2.0](https://www.mozilla.org/en-US/MPL/2.0/).


Подробнее о Terraform [читайте в документации](../tutorials/infrastructure-management/terraform-quickstart.md#install-terraform).

## Ресурсы {#resources}

Для Apache Hive™ Metastore поддерживается следующий ресурс провайдера Terraform:

| **Ресурс Terraform**                                                            | **Ресурс Yandex Cloud**                           |
|--------------------------------------------------------------------------------|---------------------------------------------------------|
| [yandex_metastore_cluster](../terraform/resources/metastore_cluster.md) | [Кластер Apache Hive™ Metastore](concepts/metastore.md) |
| [yandex_metastore_cluster_change_freeze](../terraform/resources/metastore_cluster_change_freeze.md) | [Мораторий на обслуживание](concepts/metastore-maintenance.md#freeze-maintenances) |
| [yandex_metastore_cluster_iam_binding](../terraform/resources/metastore_cluster_iam_binding.md) | [Настройка](../iam/concepts/access-control/index.md#access-bindings) прав доступа к кластеру |

## Источники данных {#data-sources}

Для Apache Hive™ Metastore поддерживается следующий источник данных провайдера Terraform:

| **Источник данных Terraform**                                                     | **Описание**                                                          |
|----------------------------------------------------------------------------------|-----------------------------------------------------------------------|
| [yandex_metastore_cluster](../terraform/data-sources/metastore_cluster.md) | Информация о [кластере Apache Hive™ Metastore](concepts/metastore.md) |