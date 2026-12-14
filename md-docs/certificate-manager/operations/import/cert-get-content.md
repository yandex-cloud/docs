[Документация Yandex Cloud](../../../index.md) > [Yandex Certificate Manager](../../index.md) > [Пошаговые инструкции](../index.md) > Пользовательский сертификат > Получение содержимого сертификата

# Получить содержимое пользовательского сертификата

Вы можете сохранить цепочку [сертификатов](../../concepts/index.md) и приватный ключ для самостоятельного использования, например, при настройке веб-сервера на [виртуальной машине](../../../compute/concepts/vm.md).

Для получения цепочки сертификатов и приватного ключа нужна [роль](../../security/index.md#certificate-manager-certificates-downloader) `certificate-manager.certificates.downloader` на сертификат или каталог либо роль, которая включает эти разрешения.

Чтобы получить содержимое сертификата:

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления](https://console.yandex.cloud) выберите каталог, в котором находится сертификат.
    1. [Перейдите](https://console.yandex.cloud/link/certificate-manager) в сервис **Certificate Manager**.
    1. В строке с нужным сертификатом нажмите значок ![image](../../../_assets/console-icons/ellipsis.svg) и выберите ![arrow](../../../_assets/console-icons/arrow-up-from-line.svg) **Экспортировать сертификат**.

       Экспортировать можно только сертификаты в статусе `Issued`.
    
    1. Выберите один из вариантов экспорта. В файле `certificate.pem` в текстовом формате в кодировке Base64 будут сохранены:
       
       * **Сертификат и цепочка сертификатов** — цепочка сертификатов (конечный и промежуточный сертификат) и приватный ключ со стандартным обрамлением:
          
          ```text
          -----BEGIN CERTIFICATE-----
          MIIE5zCCA8+gAwI...
          -----END CERTIFICATE-----
          -----BEGIN CERTIFICATE-----
          MIIFFjCCAv6gAwIBAg...
          -----END CERTIFICATE-----
          -----BEGIN PRIVATE KEY-----
          MIIEvgIBADANBgk...
          -----END PRIVATE KEY-----
          ```

       * **Сертификат без приватного ключа** — цепочка сертификатов (конечный и промежуточный сертификат):
         
         ```text
          -----BEGIN CERTIFICATE-----
          MIIE5zCCA8+gAwI...
          -----END CERTIFICATE-----
          -----BEGIN CERTIFICATE-----
          MIIFFjCCAv6gAwIBAg...
          -----END CERTIFICATE-----
          ```

       * **Конечный сертификат без цепочки сертификатов**:
          
          ```text
          -----BEGIN CERTIFICATE-----
          MIIFFjCCAv6gAwIBAg...
          -----END CERTIFICATE-----
          ```
       
       * **Только приватный ключ**:
          
          ```text
          -----BEGIN PRIVATE KEY-----
          MIIEvgIBADANBgk...
          -----END PRIVATE KEY-----
          ```

    1. Нажмите **Скачать сертификат**.

- CLI {#cli}

  Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../../cli/quickstart.md#install).

  По умолчанию используется каталог, указанный при [создании](../../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
  
  Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

  1. Посмотрите описание команды для получения содержимого сертификата:

     ```bash
     yc certificate-manager certificate content --help
     ```

  1. Сохраните цепочку сертификатов и приватный ключ:

     ```bash
     yc certificate-manager certificate content \
       --id <идентификатор_сертификата> \
       --chain certificate-chain.pem \
       --key private-key.pem
     ```

     Где:

     * `--id` — идентификатор сертификата. Вместо него можно указать имя сертификата в параметре `--name`.
     * `--chain` — файл для сохранения цепочки сертификатов в формате PEM. Необязательный параметр.
     * `--key` — файл для сохранения приватного ключа в формате PEM. Необязательный параметр.

     Команда выведет содержимое сертификата и приватный ключ, а также сохранит их в указанные файлы.

- Terraform {#tf}

  [Terraform](https://www.terraform.io/) позволяет быстро создать облачную инфраструктуру в Yandex Cloud и управлять ею с помощью файлов конфигураций. В файлах конфигураций хранится описание инфраструктуры на языке HCL (HashiCorp Configuration Language). При изменении файлов конфигураций Terraform автоматически определяет, какая часть вашей конфигурации уже развернута, что следует добавить или удалить.
  
  Terraform распространяется под лицензией [Business Source License](https://github.com/hashicorp/terraform/blob/main/LICENSE), а [провайдер Yandex Cloud для Terraform](https://github.com/yandex-cloud/terraform-provider-yandex) — под лицензией [MPL-2.0](https://www.mozilla.org/en-US/MPL/2.0/).
  
  Подробная информация о ресурсах провайдера в документации на сайте [Terraform](https://www.terraform.io/docs/providers/yandex/index.html) или в [зеркале](../../../terraform/index.md).

  Если у вас еще нет Terraform, [установите его и настройте провайдер Yandex Cloud](../../../tutorials/infrastructure-management/terraform-quickstart.md#install-terraform).
  
  
  Чтобы управлять инфраструктурой с помощью Terraform от имени сервисного аккаунта или пользовательских аккаунтов: аккаунта на Яндексе, федеративного аккаунта и локального пользователя, [аутентифицируйтесь](../../../terraform/authentication.md) соответствующим способом.

  Чтобы получить содержимое сертификата с помощью Terraform:
  
  1. Опишите в конфигурационном файле Terraform источник данных `yandex_cm_certificate_content` и выходные переменные:

     ```hcl
     data "yandex_cm_certificate_content" "cert_by_id" {
       certificate_id = "<идентификатор_сертификата>"
     }

     output "certificate_chain" {
       value = data.yandex_cm_certificate_content.cert_by_id.certificates
     }

     output "certificate_key" {
       value     = data.yandex_cm_certificate_content.cert_by_id.private_key
       sensitive = true
     }
     ```

     Где:
     
     * `data "yandex_cm_certificate_content"` — описание источника данных для содержимого сертификата:
       
       * `certificate_id` — идентификатор сертификата.
     
     * Блоки `output` — выходные переменные: `certificate_chain` с цепочкой сертификатов и `certificate_key` с приватным ключом:
       
       * `value` — возвращаемое значение.
       * `sensitive` — пометить как конфиденциальные данные.

     Более подробная информация о параметрах источника данных `yandex_cm_certificate_content` в [документации провайдера](../../../terraform/data-sources/cm_certificate_content.md).
  
  1. Примените изменения:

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

     Чтобы проверить результат, выполните команды:
     
     * Получить цепочку сертификатов:

       ```bash
       terraform output certificate_chain
       ```

     * Получить значение приватного ключа:

       ```bash
       terraform output -raw certificate_key
       ```

- API {#api}

    Воспользуйтесь методом REST API [get](../../api-ref/CertificateContent/get.md) для ресурса [CertificateContent](../../api-ref/CertificateContent/index.md) или вызовом gRPC API [CertificateContentService/Get](../../api-ref/grpc/CertificateContent/get.md).

    Передайте идентификатор сертификата в поле `certificateId` для REST API или `certificate_id` для gRPC API. В ответе будут возвращены цепочка сертификатов и приватный ключ в формате PEM.

{% endlist %}

Для сертификатов Let's Encrypt экспортируемая цепочка содержит конечный сертификат вашего домена и промежуточный сертификат. Корневой сертификат не включается, так как он уже встроен в доверенные хранилища операционных систем и браузеров. Этой цепочки достаточно для настройки веб-серверов, например Nginx или Apache. Если требуется полная цепочка с корневым сертификатом, его можно скачать с [сайта Let's Encrypt](https://letsencrypt.org/certificates/).

Для сертификатов НУЦ Минцифры учитывайте [поддержку в браузерах](../../concepts/managed-certificate.md#browser-support): на устройстве пользователя может потребоваться установка сертификатов НУЦ.