[Документация Yandex Cloud](../../../index.md) > [Практические руководства](../../index.md) > Прикладные решения > Создание сайта > [Статический сайт в Object Storage](index.md) > Консоль управления

# Статический сайт в Yandex Object Storage с помощью консоли управления

Чтобы разместить [статический сайт в Object Storage](index.md) с помощью консоли управления Yandex Cloud:

1. [Подготовьте облако к работе](#before-you-begin).
1. [Создайте публичный бакет](#create-public-bucket).
1. [Включите веб-сайт для бакета](#turn-on-hosting).
1. [Настройте DNS](#configure-dns).
1. [Загрузите файлы сайта](#upload-files).
1. [Проверьте работу сайта](#test-site).

Если созданные ресурсы вам больше не нужны, [удалите их](#clear-out).

## Подготовьте облако к работе {#before-you-begin}

Зарегистрируйтесь в Yandex Cloud и создайте [платежный аккаунт](../../../billing/concepts/billing-account.md):
1. Перейдите в [консоль управления](https://console.yandex.cloud), затем войдите в Yandex Cloud или зарегистрируйтесь.
1. На странице **[Yandex Cloud Billing](https://center.yandex.cloud/billing/accounts)** убедитесь, что у вас подключен платежный аккаунт, и он находится в [статусе](../../../billing/concepts/billing-account-statuses.md) `ACTIVE` или `TRIAL_ACTIVE`. Если платежного аккаунта нет, [создайте его](../../../billing/quickstart/index.md) и [привяжите](../../../billing/operations/pin-cloud.md) к нему облако.

Если у вас есть активный платежный аккаунт, вы можете создать или выбрать [каталог](../../../resource-manager/concepts/resources-hierarchy.md#folder), в котором будет работать ваша инфраструктура, на [странице облака](https://console.yandex.cloud/cloud).

[Подробнее об облаках и каталогах](../../../resource-manager/concepts/resources-hierarchy.md).

### Необходимые платные ресурсы {#paid-resources}

В стоимость поддержки статического сайта входит:
* плата за хранение данных статического сайта ([тарифы Object Storage](../../../storage/pricing.md#prices-storage));
* плата за операции с данными ([тарифы Object Storage](../../../storage/pricing.md#prices-operations));
* плата за исходящий трафик из Yandex Cloud в интернет ([тарифы Object Storage](../../../storage/pricing.md#prices-traffic));
* плата за публичные DNS-запросы и [зоны](../../../dns/concepts/dns-zone.md) ([тарифы Yandex Cloud DNS](../../../dns/pricing.md)).

## Создайте публичный бакет {#create-public-bucket}

Чтобы создать бакет для файлов статического сайта:

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления](https://console.yandex.cloud) Yandex Cloud выберите [каталог](../../../resource-manager/concepts/resources-hierarchy.md#folder), в котором будете создавать бакет.
  1. На странице каталога нажмите кнопку ![image](../../../_assets/console-icons/plus.svg) **Создать ресурс** и выберите ![image](../../../_assets/bucket-icon.svg) **Бакет**.
  1. В поле **Имя** введите имя бакета. После настройки бакет будет доступен по двум адресам:

     * `http(s)://<имя_бакета>.website.yandexcloud.net`
     * `http(s)://website.yandexcloud.net/<имя_бакета>`

     Имя должно удовлетворять требованиям:

     * Длина имени должна быть от 3 до 63 символов.
     * Имя может содержать строчные буквы латинского алфавита, цифры, дефисы и точки.
     * Первый и последний символы должны быть буквами или цифрами.
     * Символы справа и слева от точки должны быть буквами или цифрами. 
     * Имя не должно иметь вид IP-адреса (например `10.1.3.9`).

     Если у вас есть зарегистрированное доменное имя (например `example.com`), и вы хотите, чтобы ваш сайт был доступен по адресу `example.com`, в качестве имени бакета укажите `example.com`.

     {% note info %}

     Если вы планируете использовать собственный домен для сайта, имя бакета должно в точности совпадать с именем вашего домена, а домен должен быть второго и более уровня. Подробнее в разделе [Поддержать собственный домен](../../../storage/operations/hosting/own-domain.md).

     {% endnote %}

  1. В поле **Чтение объектов** укажите `Для всех`.
  1. Нажмите кнопку **Создать бакет**.

{% endlist %}

## Включите веб-сайт для бакета {#turn-on-hosting}

1. Загрузите и настройте главную страницу и страницу обработки ошибок будущего сайта. Для этого создайте на вашем компьютере файлы:

    * `index.html` с текстом `Hello, world!`. Содержимое файла будет отображаться при обращении к главной странице сайта.
    * `error.html` с текстом `Error!`. Содержимое файла будет отображаться при ответах сайта с ошибками `4xx`.

1. Загрузите созданные файлы в бакет:

    {% list tabs group=instructions %}

    - Консоль управления {#console}

      1. В [консоли управления](https://console.yandex.cloud) выберите [каталог](../../../resource-manager/concepts/resources-hierarchy.md#folder), в котором расположен бакет.
      1. [Перейдите](https://console.yandex.cloud/link/storage) в сервис **Object Storage** и на открывшейся странице выберите созданный ранее бакет.
      1. Вверху нажмите кнопку ![arrow-up-from-line](../../../_assets/console-icons/arrow-up-from-line.svg) **Загрузить**. В открывшемся окне выберите созданные файлы и подтвердите загрузку.
      1. Перейдите на вкладку **Настройки** → **Веб-сайт**. На открывшейся странице:

          1. Выберите режим `Хостинг`.
          1. В поле **Главная страница** укажите `index.html`.
          1. В поле **Страница ошибки** укажите `error.html`.
          1. Нажмите кнопку **Сохранить**.

    {% endlist %}

1. Убедитесь, что главная страница сайта открывается. Для этого подключитесь к сайту через браузер по ссылке вида `http://<имя_бакета>.website.yandexcloud.net`.
1. Убедитесь, что страница ошибки открывается. Для этого подключитесь к сайту через браузер по ссылке вида `http://<имя_бакета>.website.yandexcloud.net/error-check`.

По умолчанию сайт доступен только по протоколу HTTP, например `http://example.com.website.yandexcloud.net`. Чтобы поддержать для сайта протокол HTTPS:

1. В Yandex Certificate Manager [загрузите собственный сертификат](../../../certificate-manager/operations/import/cert-create.md) или [запросите новый сертификат](../../../certificate-manager/operations/managed/cert-create.md) у Let's Encrypt или [НУЦ Минцифры](../../../certificate-manager/concepts/managed-certificate.md#providers).
1. [Настройте](../../../storage/operations/hosting/certificate.md) поддержку HTTPS для бакета. После этого сайт будет доступен по протоколу HTTPS `https://example.com.website.yandexcloud.net`.

    {% note info %}
    
    При использовании URL в формате `http(s)://<имя_бакета>.storage.yandexcloud.net` протокол HTTPS доступен для бакета только в том случае, если имя бакета не содержит точек. Например:
    
    * `https://example.storage.yandexcloud.net` — для этого бакета протокол HTTPS доступен.
    * `http://example.ru.storage.yandexcloud.net` — для этого бакета HTTPS недоступен.
    
    Это связано с тем, что в Object Storage используются [сертификаты Wildcard](https://en.wikipedia.org/wiki/Wildcard_certificate), которые поддерживают только один уровень поддоменов.
    
    Чтобы поддержать для бакета с точкой в имени протокол HTTPS, [загрузите собственный сертификат безопасности](../../../storage/operations/hosting/certificate.md) в Object Storage.
    
    {% endnote %}

1. Чтобы настроить доступ к сайту по короткому доменному имени `example.com`, [настройте DNS](#configure-dns).

## Настройте DNS {#configure-dns}

Если у вас есть зарегистрированное доменное имя, назначьте его бакету. Для этого создайте в [DNS-запись](../../../dns/concepts/resource-record.md) [типа ANAME](../../../dns/concepts/resource-record.md#cname).

Вы можете воспользоваться сервисом Cloud DNS для управления доменом.

{% note info %}

Имя бакета должно в точности совпадать с именем вашего домена, а домен должен быть второго и более уровня. Подробнее в разделе [Поддержать собственный домен](../../../storage/operations/hosting/own-domain.md).

{% endnote %}

В инструкции ниже описана настройка DNS для домена второго уровня `example.com`.

### Добавьте зону {#create-dns-zone}

Чтобы создать публичную зону DNS:

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления](https://console.yandex.cloud) выберите каталог, в котором хотите создать публичную зону.
  1. [Перейдите](https://console.yandex.cloud/link/dns) в сервис **Cloud DNS**.
  1. Нажмите кнопку **Создать зону** и на открывшейся странице задайте настройки зоны DNS:

      * **Зона** — укажите ваше зарегистрированное доменное имя. Например: `example.com.`. Значение поля должно заканчиваться точкой.
      * **Тип** — `Публичная`.
      * **Имя** — `example-zone-1`.

  1. Нажмите кнопку **Создать**.

{% endlist %}

### Добавьте ресурсную запись типа ANAME {#create-cname-record}

Создайте в публичной зоне DNS ресурсную запись типа [ANAME](../../../dns/concepts/resource-record.md#aname):

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления](https://console.yandex.cloud) выберите каталог, в котором находится публичная зона DNS.
  1. [Перейдите](https://console.yandex.cloud/link/dns) в сервис **Cloud DNS** и выберите созданную ранее зону DNS. 
  1. Нажмите кнопку **Создать запись** и в открывшемся окне задайте параметры записи:

      * В поле **Имя** выберите `Совпадает с именем зоны (@)`.
      * В поле **Тип** выберите `ANAME`.
      * В поле **Значение** укажите значение ресурсной записи. Например: `example.com.website.yandexcloud.net`, где `example.com` — имя созданного ранее публичного бакета.

  1. Нажмите кнопку **Создать**.

{% endlist %}

Имя домена в ANAME-записи должно соответствовать имени бакета. Например, если вы создаете ANAME-запись с именем `example.com`, ваш бакет должен иметь имя `example.com`.

### Делегируйте доменное имя {#delegate-domain}

Делегирование — это перенос ответственности с серверов регистратора на ваши серверы. Для домена создаются ресурсные записи [типа NS](../../../dns/concepts/resource-record.md#ns) (`ns1.yandexcloud.net` и `ns2.yandexcloud.net`).

Чтобы делегировать домен, укажите для него DNS-серверы в личном кабинете регистратора.

Делегирование происходит не сразу. Серверы интернет-провайдеров обычно обновляют записи до 24 часов (86400 секунд). Это обусловлено значением [TTL](https://ru.wikipedia.org/wiki/Time_to_live), в течение которого кешируются записи для доменов.

Проверить делегирование домена можно с помощью [сервиса Whois](https://www.reg.ru/whois/check_site) или утилиты `dig`:

```bash
dig +short NS example.com
```

Результат:

```text
ns2.yandexcloud.net.
ns1.yandexcloud.net.
```

## Загрузите файлы сайта {#upload-files}

После настройки и проверки доступности загрузите в бакет остальные файлы, необходимые для работы сайта. Используйте для этого [консоль управления](https://console.yandex.cloud), [S3 API](../../../storage/s3/api-ref/object/upload.md), [Terraform](../../infrastructure-management/terraform-quickstart.md) или другие [инструменты для работы с Object Storage](../../../storage/tools/index.md).

## Проверьте работу сайта {#test-site}

Чтобы проверить работу сайта, используйте один из стандартных адресов Object Storage:
* `http://<имя_бакета>.website.yandexcloud.net`
* `http://website.yandexcloud.net/<имя_бакета>`

Если вы настроили для сайта собственный домен, используйте его адрес, например `example.com`.

## Как удалить созданные ресурсы {#clear-out}

Чтобы перестать платить за ресурсы:

1. [Удалите загруженные файлы](../../../storage/operations/objects/delete.md).
1. [Удалите бакет](../../../storage/operations/buckets/delete.md).
1. [Удалите зону DNS](../../../dns/operations/zone-delete.md).

#### Полезные ссылки {#see-also}

* [Статический сайт в Yandex Object Storage с помощью Terraform](terraform.md)