# Шифрование секретов в {{ TF-full }}

{% include [terraform-encryption](../../_includes/kms/terraform-encryption.md) %}

## Рекомендации для безопасного хранения секретных данных {#save-secret}

* Не указывайте значения секретов в конфигурационном файле явно. Читайте их из хранилища, доступ к которому ограничен (например, вы можете использовать хранилища секретов).
* Рассмотрите возможность [удаленного хранения {{ TF }}-state](https://developer.hashicorp.com/terraform/language/state/sensitive-data).

## Полезные ссылки {#see-also}

* [Начало работы с {{ TF }} в {{ yandex-cloud }}](../../tutorials/infrastructure-management/terraform-quickstart.md).
* [Документация провайдера {{ yandex-cloud }}]({{ tf-provider-link }}).
* [Sensitive Data in State](https://developer.hashicorp.com/terraform/language/state/sensitive-data).
* [Шифрование данных с помощью CLI и API {{ yandex-cloud }}](../../kms/operations/symmetric-encryption.md).
* [{#T}](../../kms/tutorials/vault-secret.md)
