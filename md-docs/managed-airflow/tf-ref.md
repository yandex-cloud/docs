[Документация Yandex Cloud](../index.md) > [Yandex Managed Service for Apache Airflow™](index.md) > Справочник Terraform

# Справочник Terraform для Yandex Managed Service for Apache Airflow™

[Terraform](https://www.terraform.io/) позволяет быстро создать облачную инфраструктуру в Yandex Cloud и управлять ею с помощью файлов конфигураций. В файлах конфигураций хранится описание инфраструктуры на языке HCL (HashiCorp Configuration Language). При изменении файлов конфигураций Terraform автоматически определяет, какая часть вашей конфигурации уже развернута, что следует добавить или удалить.

Terraform распространяется под лицензией [Business Source License](https://github.com/hashicorp/terraform/blob/main/LICENSE), а [провайдер Yandex Cloud для Terraform](https://github.com/yandex-cloud/terraform-provider-yandex) — под лицензией [MPL-2.0](https://www.mozilla.org/en-US/MPL/2.0/).


Подробнее о Terraform [читайте в документации](../tutorials/infrastructure-management/terraform-quickstart.md#install-terraform).

## Ресурсы {#resources}

Для Managed Service for Apache Airflow™ поддерживаются следующие ресурсы провайдера Terraform:

| **Ресурс Terraform** | **Ресурс Yandex Cloud** |
| --- | --- |
| [yandex_airflow_cluster](../terraform/resources/airflow_cluster.md) | [Кластер](concepts/index.md#cluster) |
| [yandex_airflow_cluster_change_freeze](../terraform/resources/airflow_cluster_change_freeze.md) | [Мораторий на обслуживание](concepts/maintenance.md#freeze-maintenances) |
| [yandex_airflow_cluster_iam_binding](../terraform/resources/airflow_cluster_iam_binding.md) | [Настройка](../iam/concepts/access-control/index.md#access-bindings) прав доступа к кластеру |