[Документация Yandex Cloud](../../index.md) > [Yandex Key Management Service](../index.md) > [Практические руководства](index.md) > Шифрование секретов в HashiCorp Terraform

# Шифрование секретов в HashiCorp Terraform

Если у вас еще нет Terraform, [установите его и настройте провайдер Yandex Cloud](../../tutorials/infrastructure-management/terraform-quickstart.md#install-terraform).


Чтобы управлять инфраструктурой с помощью Terraform от имени сервисного аккаунта или пользовательских аккаунтов: аккаунта на Яндексе, федеративного аккаунта и локального пользователя, [аутентифицируйтесь](../../terraform/authentication.md) соответствующим способом.

Чтобы зашифровать данные:

1. Опишите в конфигурационном файле параметры ресурса `yandex_kms_secret_ciphertext` с указанием на [ключ KMS](../concepts/key.md) в поле `key_id`:

   ```hcl
   resource "yandex_kms_secret_ciphertext" "password" {
     key_id      = "<идентификатор_ключа>"
     aad_context = "additional authenticated data"
     plaintext   = "strong password"
   }
   ```

   Где:

   * `key_id` — идентификатор ключа KMS.
   * `aad_context` — ([AAD-контекст](../concepts/symmetric-encryption.md#add-context)).
   * `plaintext` — строка, которую нужно зашифровать.

   {% note warning %}

   Использование `yandex_kms_secret_ciphertext` позволяет скрыть секреты при разворачивании инфраструктуры, но в общем случае указание `plaintext` и `aad_context` в конфигурационном файле в открытом виде небезопасно. Секреты могут быть прочитаны из файла конфигурации, могут попасть в Terraform-state или могут быть прочитаны из логов выполнения.

   {% endnote %}

   Более подробную информацию о параметрах ресурсов в Terraform смотрите в [документации провайдера](../../terraform/resources/kms_secret_ciphertext.md).

1. В терминале перейдите в директорию с конфигурационным файлом.
1. Проверьте корректность конфигурации с помощью команды:

   ```bash
   terraform validate
   ```

   Если конфигурация является корректной, появится сообщение:

   ```bash
   Success! The configuration is valid.
   ```

1. Выполните команду:

   ```bash
   terraform plan
   ```

   В терминале будет выведен список планируемых изменений: ресурсы и/или выходные переменные. На этом этапе изменения не будут внесены. Если в конфигурации есть ошибки, Terraform на них укажет.
1. Примените изменения конфигурации:

   ```bash
   terraform apply
   ```

1. Подтвердите изменения: введите в терминале слово `yes` и нажмите **Enter**.

   После применения конфигурации доступ к шифртексту можно получить через переменную `ciphertext`, а к зашифрованным данным — через переменную `plaintext`.


   Для проверки вы можете добавить в файл конфигурации следующий код с выходной переменной `decrypted_pass`.

   {% note alert %}
   
   Это небезопасно и может быть использовано только для тестирования.

   {% endnote %}

   ```hcl
   output "decrypted_pass" {
     sensitive = true
     value     = yandex_kms_secret_ciphertext.password.plaintext
   }
   ```

   После обновления конфигурации можно проверить зашифрованные данные командой:

   ```bash
   terraform output decrypted_pass
   ```

   Результат:
   
   ```
   "strong password"
   ```

## Рекомендации для безопасного хранения секретных данных {#save-secret}

* Не указывайте значения секретов в конфигурационном файле явно. Читайте их из хранилища, доступ к которому ограничен (например, вы можете использовать хранилища секретов).
* Рассмотрите возможность [удаленного хранения Terraform-state](https://developer.hashicorp.com/terraform/language/state/sensitive-data).

## Полезные ссылки {#see-also}

* [Начало работы с Terraform в Yandex Cloud](../../tutorials/infrastructure-management/terraform-quickstart.md).
* [Документация провайдера Yandex Cloud](../../terraform/index.md).
* [Sensitive Data in State](https://developer.hashicorp.com/terraform/language/state/sensitive-data).
* [Шифрование данных с помощью CLI и API Yandex Cloud](../operations/symmetric-encryption.md).
* [Auto Unseal в HashiCorp Vault](vault-secret.md)