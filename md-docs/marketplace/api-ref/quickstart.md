[Документация Yandex Cloud](../../index.md) > [Yandex Cloud Marketplace](../index.md) > Партнерам > Справочник Metering API > Начало работы с API

# Как начать работать с Marketplace Metering API

В этом разделе вы научитесь отправлять [метрики потребления](../concepts/api-usage.md) вашего [продукта](../concepts/product.md) в Marketplace Metering API.

Выберите, где проверить отправку метрик:

* Локально — запустите [тестовый сервер](#test-server). Он имитирует работу Metering API. Сервисный аккаунт и IAM-токен для примера не нужны.
* В Marketplace — [подготовьтесь к отправке метрик](#before-begin). Если вы еще не создали собственный продукт и тариф, используйте [тестовый продукт](#test-product).


## Проверьте отправку метрик на тестовом сервере {#test-server}

Метрики остаются на вашем компьютере, плата за потребление не списывается. В [репозитории на GitHub](https://github.com/yandex-cloud-examples/yc-marketplace-api-usage-examples/tree/main/metering) доступны исходный код сервера и примеры клиентов на [Go](https://github.com/yandex-cloud-examples/yc-marketplace-api-usage-examples/blob/main/metering/demo/go/main.go) и [Python](https://github.com/yandex-cloud-examples/yc-marketplace-api-usage-examples/blob/main/metering/demo/python/main.py).

Для примера понадобятся Bash, Git, Go версии 1.22.5 или выше, OpenSSL, [gRPCurl](https://github.com/fullstorydev/grpcurl) и `uuidgen`.

1. Склонируйте репозиторий:

    ```bash
    git clone https://github.com/yandex-cloud-examples/yc-marketplace-api-usage-examples.git
    ```

1. Перейдите в директорию сервера:

    ```bash
    cd yc-marketplace-api-usage-examples/metering/fake
    ```

1. Создайте новые тестовые сертификаты. Скрипт заменит сертификаты и ключи в директории `x509` локальной копии репозитория.

    ```bash
    (cd x509 && bash ssl.sh)
    ```

1. Запустите сервер в изолированной среде. Он принимает подключения на порте `8080` на всех сетевых интерфейсах. Для запуска задайте локальные идентификаторы продукта `product` и SKU `sku`:

    ```bash
    BINDINGS='[{"sku_id":"sku","product_id":"product"}]' go run .
    ```

1. В другом окне терминала перейдите в ту же директорию `metering/fake` и отправьте проверочный запрос:

    ```bash
    grpcurl \
      -cacert ./x509/ca.crt \
      -authority api.yc.local \
      -d @ \
      127.0.0.1:8080 yandex.cloud.marketplace.metering.v1.ImageProductUsageService/Write <<EOF
    {
      "product_id": "product",
      "validate_only": true,
      "usage_records": [
        {
          "uuid": "$(uuidgen)",
          "sku_id": "sku",
          "quantity": 1,
          "timestamp": "$(date -u +%Y-%m-%dT%H:%M:%SZ)"
        }
      ]
    }
    EOF
    ```

    Параметр `-cacert` задает путь к сертификату тестового центра сертификации, а `-authority` — имя сервера для проверки сертификата.

    Если проверка прошла успешно, в массиве `accepted` вы увидите `uuid` записи. Чтобы проверить обработку ошибок, замените `quantity` на `0` и повторите запрос. Сервер вернет запись в массиве `rejected` с причиной `INVALID_QUANTITY`.

1. Чтобы остановить сервер, нажмите **Ctrl** + **C** в первом окне терминала.


## Подготовьтесь к отправке метрик в Metering API {#before-begin}

Чтобы начать работать с Marketplace Metering API:

1. Если вы используете [тестовый продукт](#test-product), пропустите этот шаг. Для собственного продукта получите идентификаторы продукта (`productId`) и SKU (`skuId`) на странице продукта в [кабинете партнера Marketplace](https://partners.yandex.cloud/).
1. [Назначьте](../../iam/operations/sa/assign-role-for-sa.md#binding-role-organization) сервисному аккаунту, от имени которого вы будете аутентифицироваться в Marketplace Metering API и отправлять метрики, роль `marketplace.meteringAgent` на ваш [каталог](../../resource-manager/concepts/resources-hierarchy.md#folder). Подробнее в разделе [Управление доступом](../security/index.md).
1. [Получите](../../iam/concepts/authorization/iam-token.md) IAM-токен для того же сервисного аккаунта.

Чтобы воспользоваться примерами, установите:

* [cURL](https://curl.haxx.se)
* [gRPCurl](https://github.com/fullstorydev/grpcurl) (при использовании [gRPC API](../metering/api-ref/ImageProductUsage/index.md))
* [uuidgen](https://uuidgen.org/)


### Получите доступ к тестовому продукту {#test-product}

До создания собственного продукта и тарифа вы можете проверить отправку метрик в Metering API на примере продукта [Test SaaS Subscriptions](https://yandex.cloud/ru/marketplace/products/yc/test-saas-subscriptions).

1. Обратитесь в [техническую поддержку](https://center.yandex.cloud/support) и запросите доступ к тестовому продукту для отправки метрик. Укажите в обращении идентификатор сервисного аккаунта, от имени которого будете отправлять метрики.
1. Когда получите доступ, [проверьте отправку метрик](#dry-run). В проверочном запросе укажите:
    * `product_id` — `f2e07nh5fl3h274t3pvc`;
    * `sku_id` — `dn272e8979uvek5cnuhk`.


## Проверьте возможность отправки метрик {#dry-run}

Проверьте отправку метрик в Marketplace Metering API. Проверочный запрос отличается от реальной отправки метрик только параметром `validate_only` со значением `true`.

Для проверки выполните команду:

{% list tabs group=instructions %}

- REST API {#api}

  ```bash
  curl \
    --request POST \
    --url 'https://marketplace.api.cloud.yandex.net/marketplace/metering/v1/imageProductUsage/write' \
    --header 'Authorization: Bearer <IAM-токен>' \
    --header 'Content-Type: application/json' \
    --data '{
      "validate_only": true,
      "product_id": "<идентификатор_продукта>",
      "usage_records": [
        {
          "uuid": "<идентификатор_записи>",
          "sku_id": "<идентификатор_SKU>",
          "quantity": <количество_единиц>,
          "timestamp": "<временная_метка>"
        }
      ]
    }'
  ```

  Где:
  
  * `<IAM-токен>` — полученный перед началом работы IAM-токен.
  * `product_id` — идентификатор продукта.
  * `uuid` — уникальный идентификатор записи. Может быть сгенерирован с помощью [uuidgen](https://uuidgen.org/).
  * `sku_id` — идентификатор SKU.
  * `quantity` — количество потребленных единиц. Должно быть целое число больше `0`. Например, `1`.
  * `timestamp` — временная метка в формате [ISO 8601](https://ru.wikipedia.org/wiki/ISO_8601). Например, `2024-09-16T19:01:10.591128Z`.

- gRPC API {#grpc-api}

  ```bash
  grpcurl \
    -rpc-header "Authorization: Bearer <IAM-токен>" \
    -d '{
      "validate_only": true,
      "product_id": "<идентификатор_продукта>",
      "usage_records": [
        {
          "uuid": "<идентификатор_записи>",
          "sku_id": "<идентификатор_SKU>",
          "quantity": <количество_единиц>,
          "timestamp": <временная_метка>
        }
      ]
    }' \
    marketplace.api.cloud.yandex.net:443 yandex.cloud.marketplace.metering.v1.ImageProductUsageService/Write
  ```

  Где:
  
  * `<IAM-токен>` — полученный перед началом работы IAM-токен.
  * `product_id` — идентификатор продукта.
  * `uuid` — уникальный идентификатор записи. Может быть сгенерирован с помощью [uuidgen](https://uuidgen.org/).
  * `sku_id` — идентификатор SKU.
  * `quantity` — количество потребленных единиц. Должно быть целое число больше `0`. Например, `1`.
  * `timestamp` — временная метка в формате [ISO 8601](https://ru.wikipedia.org/wiki/ISO_8601). Например, `2024-09-16T19:01:10.591128Z`.

{% endlist %}

## Отправьте метрику {#send-metric}

Чтобы отправить метрику, выполните команду:

{% list tabs group=instructions %}

- REST API {#api}

  ```bash
  curl \
    --request POST \
    --url 'https://marketplace.api.cloud.yandex.net/marketplace/metering/v1/imageProductUsage/write' \
    --header 'Authorization: Bearer <IAM-токен>' \
    --header 'Content-Type: application/json' \
    --data '{
      "product_id": "<идентификатор_продукта>",
      "usage_records": [
        {
          "uuid": "<идентификатор_записи>",
          "sku_id": "<идентификатор_SKU>",
          "quantity": <количество_единиц>,
          "timestamp": "<временная_метка>"
        }
      ]
    }'
  ```

  Где:
  
  * `<IAM-токен>` — полученный перед началом работы IAM-токен.
  * `product_id` — идентификатор продукта.
  * `uuid` — уникальный идентификатор записи. Может быть сгенерирован с помощью [uuidgen](https://uuidgen.org/).
  * `sku_id` — идентификатор SKU.
  * `quantity` — количество потребленных единиц. Должно быть целое число больше `0`. Например, `1`.
  * `timestamp` — временная метка в формате [ISO 8601](https://ru.wikipedia.org/wiki/ISO_8601). Например, `2024-09-16T19:01:10.591128Z`.

- gRPC API {#grpc-api}

  ```bash
  grpcurl \
    -rpc-header "Authorization: Bearer <IAM-токен>" \
    -d '{
      "product_id": "<идентификатор_продукта>",
      "usage_records": [
        {
          "uuid": "<идентификатор_записи>",
          "sku_id": "<идентификатор_SKU>",
          "quantity": <количество_единиц>,
          "timestamp": "<временная_метка>"
        }
      ]
    }' \
    marketplace.api.cloud.yandex.net:443 yandex.cloud.marketplace.metering.v1.ImageProductUsageService/Write
  ```

  Где:
  
  * `<IAM-токен>` — полученный перед началом работы IAM-токен.
  * `product_id` — идентификатор продукта.
  * `uuid` — уникальный идентификатор записи. Может быть сгенерирован с помощью [uuidgen](https://uuidgen.org/).
  * `sku_id` — идентификатор SKU.
  * `quantity` — количество потребленных единиц. Должно быть целое число больше `0`. Например, `1`.
  * `timestamp` — временная метка в формате [ISO 8601](https://ru.wikipedia.org/wiki/ISO_8601). Например, `2024-09-16T19:01:10.591128Z`.

{% endlist %}

Результат:

```json
{
  "accepted": [
    {
      "uuid": "uu1dc02f-6785-47fc-945a-7b4d********",
      "sku_id": "dn21df4qvqhb********",
      "quantity": 1,
      "timestamp": "2024-09-16T19:01:10.591128Z"
    }
  ],
  "rejected": []
}
```

Если метрика не была принята, отобразится список отклоненных записей. Например:

```json
{
  "accepted": [],
  "rejected": [
    {
      "uuid": "uu1dc02f-6785-47fc-945a-7b4d********",
      "reason": "INVALID_ID"
    }
  ]
}
```

Где:

* `uuid` — уникальный идентификатор записи.
* `reason` — причина отклонения метрики. Возможные значения:

    * `DUPLICATE` — дубликат записи. Запись с таким идентификатором уже существует.
    * `EXPIRED` — просроченная запись. Нельзя отправлять метрики за потребление, которое произошло более часа назад.
    * `INVALID_TIMESTAMP` — неверная временная метка. Нельзя указывать будущее время.
    * `INVALID_SKU_ID` — неверный идентификатор SKU. SKU не найден.
    * `INVALID_PRODUCT_ID` — неверный идентификатор продукта. Продукт не найден.
    * `INVALID_QUANTITY` — неверное количество. Количество должно быть больше `0`.
    * `INVALID_ID` — неверный идентификатор записи. Идентификатор не является UUID.

Успешная проверка не гарантирует, что после реального запроса метрика будет принята. Например, если сервисный аккаунт потеряет права на отправку метрик, API вернет ошибку `403` и сообщение `Forbidden`. Это может произойти, если пользователь отозвал права доступа, либо платежный аккаунт перешел в [статус](../../billing/concepts/billing-account-statuses.md), в котором потребление невозможно. Чтобы избежать таких ошибок, делите работу на подзадачи и отправляйте метрики после каждой из них. Например, если приложение отправляет письма, то отправляйте метрику после каждого письма.

Вы можете группировать метрики в один запрос по разным SKU или за некоторое время. Это сократит количество запросов. Например, если приложение отправляет запросы с большим RPS, то отправляйте метрику раз в минуту с указанием количества успешных запросов в параметре `quantity`.