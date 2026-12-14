Вы можете сохранить цепочку [сертификатов](../../certificate-manager/concepts/index.md) и приватный ключ для самостоятельного использования, например, при настройке веб-сервера на [виртуальной машине](../../compute/concepts/vm.md).

Для получения цепочки сертификатов и приватного ключа нужна [роль](../../certificate-manager/security/index.md#certificate-manager-certificates-downloader) `certificate-manager.certificates.downloader` на сертификат или каталог либо роль, которая включает эти разрешения.

Чтобы получить содержимое сертификата:

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором находится сертификат.
    1. [Перейдите]({{ link-console-main }}/link/certificate-manager) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_certificate-manager }}**.
    1. В строке с нужным сертификатом нажмите значок ![image](../../_assets/console-icons/ellipsis.svg) и выберите ![arrow](../../_assets/console-icons/arrow-up-from-line.svg) **{{ ui-key.yacloud.certificate-manager.overview.certificate_content_export }}**.

       Экспортировать можно только сертификаты в статусе `Issued`.
    
    1. Выберите один из вариантов экспорта. В файле `certificate.pem` в текстовом формате в кодировке Base64 будут сохранены:
       
       * **{{ ui-key.yacloud.certificate-manager.overview.certificate_content_select_full }}** — цепочка сертификатов (конечный и промежуточный сертификат) и приватный ключ со стандартным обрамлением:
          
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

       * **{{ ui-key.yacloud.certificate-manager.overview.certificate_content_select_no_private_key }}** — цепочка сертификатов (конечный и промежуточный сертификат):
         
         ```text
          -----BEGIN CERTIFICATE-----
          MIIE5zCCA8+gAwI...
          -----END CERTIFICATE-----
          -----BEGIN CERTIFICATE-----
          MIIFFjCCAv6gAwIBAg...
          -----END CERTIFICATE-----
          ```

       * **{{ ui-key.yacloud.certificate-manager.overview.certificate_content_select_leaf_only }}**:
          
          ```text
          -----BEGIN CERTIFICATE-----
          MIIFFjCCAv6gAwIBAg...
          -----END CERTIFICATE-----
          ```
       
       * **{{ ui-key.yacloud.certificate-manager.overview.certificate_content_select_private_key_only }}**:
          
          ```text
          -----BEGIN PRIVATE KEY-----
          MIIEvgIBADANBgk...
          -----END PRIVATE KEY-----
          ```

    1. Нажмите **{{ ui-key.yacloud.certificate-manager.overview.certificate_content_download }}**.

- CLI {#cli}

  {% include [cli-install](../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../_includes/default-catalogue.md) %}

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

- {{ TF }} {#tf}

  {% include [terraform-definition](../../_tutorials/_tutorials_includes/terraform-definition.md) %}

  {% include [terraform-install](../../_includes/terraform-install.md) %}

  Чтобы получить содержимое сертификата с помощью {{ TF }}:
  
  1. Опишите в конфигурационном файле {{ TF }} источник данных `yandex_cm_certificate_content` и выходные переменные:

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

     Более подробная информация о параметрах источника данных `yandex_cm_certificate_content` в [документации провайдера]({{ tf-provider-datasources-link }}/cm_certificate_content).
  
  1. Примените изменения:

     {% include [terraform-validate-plan-apply](../../_tutorials/_tutorials_includes/terraform-validate-plan-apply.md) %}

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

    Воспользуйтесь методом REST API [get](../../certificate-manager/api-ref/CertificateContent/get.md) для ресурса [CertificateContent](../../certificate-manager/api-ref/CertificateContent/index.md) или вызовом gRPC API [CertificateContentService/Get](../../certificate-manager/api-ref/grpc/CertificateContent/get.md).

    Передайте идентификатор сертификата в поле `certificateId` для REST API или `certificate_id` для gRPC API. В ответе будут возвращены цепочка сертификатов и приватный ключ в формате PEM.

{% endlist %}

Для сертификатов Let's Encrypt экспортируемая цепочка содержит конечный сертификат вашего домена и промежуточный сертификат. Корневой сертификат не включается, так как он уже встроен в доверенные хранилища операционных систем и браузеров. Этой цепочки достаточно для настройки веб-серверов, например Nginx или Apache. Если требуется полная цепочка с корневым сертификатом, его можно скачать с [сайта Let's Encrypt](https://letsencrypt.org/certificates/).

Для сертификатов НУЦ Минцифры учитывайте [поддержку в браузерах](../../certificate-manager/concepts/managed-certificate.md#browser-support): на устройстве пользователя может потребоваться установка сертификатов НУЦ.
