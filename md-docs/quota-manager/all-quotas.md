[Документация Yandex Cloud](../index.md) > [Yandex Cloud Quota Manager](index.md) > Справочник квот

# Квоты для сервисов Yandex Cloud

В этом разделе собраны квоты сервисов, доступных в Cloud Quota Manager. В таблицах приведены названия квот и идентификаторы для управления через CLI и API. Квоты без идентификатора недоступны для просмотра и изменения через Quota Manager.

Для квот приведены значения по умолчанию, которые совпадают с квотами на время [пробного периода](../getting-started/free-trial/concepts/quickstart.md). Ограничения действуют на ресурсы всего [облака](../resource-manager/concepts/resources-hierarchy.md#cloud), если не указано иное.

## Yandex API Gateway {#api-gw}

Для сервисов API Gateway, Cloud Functions и Serverless Containers действует общая квота — **Количество триггеров** (`serverless.triggers.count`) в одном облаке. Квота находится в списке квот сервиса [Cloud Functions](#sf).

## Yandex Application Load Balancer {#alb}

Сервис — `alb`, тип ресурса — `resource-manager.cloud`.

#### Квоты {#quotas}

#|
|| Вид ограничения | Значение ||
|| Количество [балансировщиков](../application-load-balancer/concepts/application-load-balancer.md)
`apploadbalancer.loadBalancers.count` | 4 ||
|| Количество [HTTP-роутеров](../application-load-balancer/concepts/http-router.md)
`apploadbalancer.httpRouters.count` | 16 ||
|| Количество [групп бэкендов](../application-load-balancer/concepts/backend-group.md)
`apploadbalancer.backendGroups.count` | 32 ||
|| Количество [целевых групп](../application-load-balancer/concepts/target-group.md)
`apploadbalancer.targetGroups.count` | 32 ||
|#

#### Лимиты {#limits}

Вид ограничения | Значение
----- | -----
Максимальное количество ресурсов в целевой группе | 256
Максимальное количество бэкендов в группе бэкендов | 8
Максимальное количество виртуальных хостов в HTTP-роутере | 64
Максимальное количество маршрутов в одном HTTP-роутере | 128
Максимальное количество обработчиков на один L7-балансировщик | 8
Максимальное количество обработчиков SNI на один L7-балансировщик | 32
Максимальное количество заголовков authority, которое можно указать в виртуальном хосте | 32

## Yandex Audit Trails {#at}

Сервис — `audit-trails`, тип ресурса — `resource-manager.cloud`.

#### Квоты {#audit-trails-quotas}

#|
|| Вид ограничения | Значение ||
|| Количество [трейлов](../audit-trails/concepts/trail.md)
`audit-trails.trails.count` | 3 ||
|#

## Yandex BareMetal {#baremetal}

Сервис — `baremetal`, тип ресурса — `resource-manager.cloud`.

#### Квоты {#baremetal-quotas}

#|
|| Вид ограничения | Значение ||
|| Количество [серверов](../baremetal/concepts/servers.md)
`baremetal.servers.count` для юридических лиц | 5 ||
|| Количество серверов
`baremetal.servers.count` для физических лиц^1^ | 2 ||
|| Количество [серверов своей конфигурации](../baremetal/concepts/server-custom-configurations.md) в процессе сборки в облаке
`baremetal.assemblingServers.count` | 0 ||
|| Количество [VRF](../baremetal/concepts/private-network.md#vrf-segment)
`baremetal.vrfs.count` | 20 ||
|| Количество загрузочных образов
`baremetal.images.count` | 10 ||
|| Количество [приватных подсетей](../baremetal/concepts/private-network.md#private-subnet)
`baremetal.privateSubnets.count` | 2 ||
|| Количество приватных подсетей на одном интерфейсе сервера
`baremetal.privateSubnetsPerServerInterface.count` | 1 ||
|| Количество [выделенных публичных подсетей](../baremetal/concepts/public-network.md#public-subnet)
`baremetal.dedicatedPublicSubnets.count` | 1 ||
|| Количество пулов в выделенных публичных подсетях
`baremetal.dedicatedPublicSubnetsHardwarePools.count` | 1 ||
|| Количество всех статических маршрутов в облаке
`baremetal.staticRoutes.count` | 10 ||
|#

^1^ Квота определяется автоматически. Для увеличения квоты обратитесь в [службу поддержки](https://center.yandex.cloud/support).

## Yandex Certificate Manager {#certificate-manager}

Сервис — `certificate-manager`, тип ресурса — `resource-manager.cloud`.

#### Квоты {#certificate-manager-quotas}

#|
|| Вид ограничения | Значение ||
|| Количество сертификатов в облаке
`certificate-manager.certificates.count` | 20 ||
|| Количество доменов в облаке
`certificate-manager.domains.count` | 10 ||
|#

#### Лимиты для сертификатов от Let's Encrypt® {#certificate-manager-limits}

Вид ограничения | Значение
----- | -----
Количество доменов в одном сертификате | 100
Количество сертификатов на один домен | 50 в неделю
Количество сертификатов на один набор доменов | 5 в неделю

#### Полезные ссылки {#certificate-manager-see-also}

[Документация Let's Encrypt. Ограничения](https://letsencrypt.org/ru/docs/rate-limits/)

## Yandex Cloud Backup {#backup}

Сервис — `backup`, тип ресурса — `resource-manager.cloud`.

#### Квоты {#backup-quotas}


#|
|| Вид ограничения | Значение ||
|| Количество виртуальных машин, подключенных к Cloud Backup, в одном облаке^1^ 
`backup.vms.count` | 50 ||
|| Количество серверов BareMetal, подключенных к Cloud Backup, в одном облаке^1^ 
`backup.bmservers.count` | 20 ||
|| Суммарный размер резервных копий в одном облаке 
`backup.storage.size` | 10 ТБ ||
|#

^1^ Виртуальная машина или сервер BareMetal считаются подключенными к Cloud Backup, если они привязаны хотя бы к одной [политике резервного копирования](../backup/concepts/policy.md). При превышении квоты вы не сможете привязывать новые ВМ и серверы BareMetal к политикам резервного копирования.

## Yandex Cloud CDN {#cdn}

Сервис — `cdn`, тип ресурса — `resource-manager.cloud`.

#### Квоты {#cdn-quotas}

#|
|| Вид ограничения | Значение ||
|| Количество [CDN-ресурсов](../cdn/concepts/resource.md) в одном облаке 
`cdn.resources.count` | 20 ||
|#


#### Лимиты {#cdn-limits}

| Вид ограничения | Значение |
| ----- | ----- |
| Количество запросов на [очистку кеша](../cdn/concepts/caching.md#purge) в минуту | 1 |
| Количество путей к файлам в одном запросе на очистку кеша | 10 |
| Количество запросов на [принудительное кеширование файлов](../cdn/concepts/caching.md#prefetch) в минуту | 1 |
| Количество путей к принудительно загружаемым в кеш файлам в одном запросе | 100 |
| Количество IP-адресов (префиксов подсети) в [списке](../cdn/concepts/ip-address-acl.md#ip-list) политики доступа по IP-адресам | 100 |
| Количество [выделенных IP-адресов](../cdn/concepts/dedicated-ip-addressing.md) для CDN-ресурсов на один [платежный аккаунт](../billing/concepts/billing-account.md) | 1 |

## Yandex Cloud DNS {#dns}

Сервис — `dns`, тип ресурса — `resource-manager.cloud`.

#### Квоты {#cloud-dns-quotas}

#|
|| Вид ограничения | Значение ||
|| Количество зон в одном облаке 
`dns.zones.count` | 100 ||
|| Количество наборов записей в одном облаке
`dns.recordSets.count` | 1 000 ||
|| Количество входящих DNS-подключений в одном облаке
`dns.endpoints.count` | 5 ||
|| Количество DNS-фильтров в одном облаке
`dns.firewalls.count` | 10 ||
|#

#### Лимиты {#cloud-dns-limits}

Вид ограничения | Значение
----- | -----
Максимальное количество записей в одном наборе записей | 100
Максимальное количество одновременно изменяемых наборов записей | 1000
Максимальное количество сетей в одной зоне | 128
Максимальное количество FQDN в белом списке одного DNS-фильтра | 255
Максимальное количество FQDN в черном списке одного DNS-фильтра | 255
Максимальное количество ресурсов, к которым подключен один DNS-фильтр | 100

## Yandex Cloud Functions {#sf}

Сервис — `serverless-functions`, тип ресурса — `resource-manager.cloud`.

#### Квоты {#functions-quotas}

#|
|| Вид ограничения | Значение ||
|| Количество [триггеров](../functions/concepts/trigger/index.md) в одном облаке^1^ 
`serverless.triggers.count` | 100 ||
|| Количество функций в одном облаке 
`serverless.functions.count` | 10 ||
|| Количество тегов одной функции 
`serverless.functionTags.count` | 10 ||
|| Количество одновременно выполняемых вызовов всех функций в каждой зоне доступности 
`serverless.request.count` | 10 ||
|| Количество экземпляров функций в каждой зоне доступности 
`serverless.workers.count` | 10 ||
|| Суммарный объем RAM для всех запущенных функций в каждой зоне доступности 
`serverless.memory.size` | 20 ГБ ||
|| Количество [подготовленных экземпляров](../functions/concepts/function.md#provisioned-instances) функций в одном облаке 
`serverless.workersProvisioned.count` | 2 ||
|| Количество одновременных операций над одной функцией и ее версиями 
`serverless.concurrentFunctionOperations.count` | 10 ||
|| Количество одновременных операций над всеми функциями и версиями в одном каталоге 
`serverless.concurrentFolderOperations.count` | 15 ||
|| Количество одновременных операций над всеми функциями и версиями в одном облаке 
`serverless.concurrentCloudOperations.count` | 20 ||
|| Количество [пользовательских сетей](../functions/concepts/networking.md#user-network) в одном облаке | 10 ||
|#

^1^ Квота `Количество триггеров в одном облаке` — общая для сервисов API Gateway, Cloud Functions и Serverless Containers. В [консоли управления](https://console.yandex.cloud/cloud?section=quotas) она отображается в списке квот сервиса Cloud Functions.

Взаимосвязь квот описана в разделе [Взаимосвязь квот](../functions/concepts/limits.md#related-quotas).

#### Лимиты {#functions-limits}

Вид ограничения | Значение
--- | ---
**Максимальный объем файла для загрузки** |
ZIP-архив через консоль управления | 3,5 МБ
ZIP-архив через S3 бакет | 128 МБ
Распакованный ZIP-архив через S3 бакет | 680 МБ
**Другие ограничения** |
Максимальный размер JSON-структуры [запроса](../functions/concepts/function-invoke.md#request) и [ответа](../functions/concepts/function-invoke.md#response) | 3,5 МБ
Максимальный объем [временных файлов](../functions/concepts/runtime/environment-variables.md#files) | 512 МБ
Максимальное время выполнения функции до [таймаута](../functions/operations/function/version-manage.md), включая начальную инициализацию при первом запуске^1^ | 1 час
Максимальный объем RAM для одного экземпляра функции | 8 ГБ
Максимальный объем переменных окружения, включая их имена^2^ | 4 КБ
Максимальное количество триггеров для одной [очереди сообщений](../message-queue/concepts/queue.md) | 1
Максимальное количество приемников у триггера ^3^ | 5
Максимальный размер сообщения для триггера^4^ | 230 КБ
Количество сетевых пакетов в секунду на экземпляр функции | 10 000 

^1^ Таймаут больше 10 минут доступен только для [долгоживущих функций](../functions/concepts/long-lived-functions.md).
^2^ Секреты Lockbox передаются через переменные окружения и также учитываются в этом лимите.
^3^ Лимит `Максимальное количество приемников у триггера` — общий для сервисов API Gateway, Cloud Functions и Serverless Containers.
^4^ В сообщение может быть добавлена служебная метаинформация — в таком случае максимальный размер сообщения уменьшится.


#### Прочие ограничения {#functions-other-restrictions}

В процессе установки зависимостей:
  * суммарное время установки зависимостей ограничено **5 минутами**, после чего сборка завершится с ошибкой.
  * на выполнение команды установки зависимостей выделяется **1 ГБ** RAM, из которых **700 МБ** выделены для временного файлового хранилища (tmpfs). Память расходуется на запущенные процессы и файлы, созданные и скачанные во время сборки.
  * доступно **50%** CPU.

  Если сборка длится дольше 5 минут или требует больше ресурсов, соберите зависимости самостоятельно и [загрузите функцию в ZIP-архиве](../functions/operations/function/version-manage.md).

## Yandex Cloud Interconnect {#interconnect}

Сервис — `interconnect`, тип ресурса — `organization-manager.organization`.

#### Квоты {#interconnect-quotas}

Вид ограничения | Значение
----- | -----
Количество транковых подключений в организации | 2
Количество приватных соединений в одном транковом подключении | 5
Количество публичных соединений в одном транковом подключении | 5
Количество статических маршрутов в одном приватном соединении | 100

#### Лимиты {#interconnect-limits}

Вид ограничения | Значение
----- | -----
Максимальное количество анонсируемых от клиента префиксов по протоколу BGP для одного приватного соединения | 500

## Yandex Cloud Logging {#logging}

Сервис — `logging`, тип ресурса — `resource-manager.cloud`.

#### Квоты {#logging-quotas}

#|
|| Вид ограничения | Значение ||
|| Количество пользовательских лог-групп в облаке
`logging.groups.count` | 10 ||
|| Максимальная скорость записи
`logging.write.rate` | 1 000 записей/с ||
|| Максимальный срок хранения записей
`logging.retentionDays.count` | 31 день ||
|#

Не гарантируется, что записи удаляются, когда истекает указанный срок хранения, — они могут удалиться позже.

#### Лимиты {#logging-limits}

Вид ограничения | Значение
----- | -----
**Добавление записей** |
Максимальное количество записей в запросе | 100
Максимальный размер записи | 1,6 МБ
Максимальный размер `message` | 0,8 МБ
Максимальный размер `json-payload` | 0,8 МБ
**Чтение записей** |
Максимальное количество запросов в секунду | 5
**Другие ограничения** |
Минимальный срок хранения записей | 1 час
Максимальная длина [фильтра](../logging/migration-to-monium.md) | 1000 символов


## Yandex Cloud Postbox {#postbox}

Сервис — `postbox`, тип ресурса — `resource-manager.cloud`.

#### Квоты {#postbox-quotas}

#|
|| Вид ограничения | Значение ||
|| Максимальное количество получателей, указанных в одном письме
`postbox.recipients_per_email.count` | 200 ||
|| Максимальный размер письма вместе с [вложениями](../postbox/concepts/restrictions.md)
`postbox.email.size` | 30 МБ ||
|| Максимальное количество [адресов](../postbox/concepts/glossary.md#address) 
`postbox.identities.count` | 10 ||
|| Максимальная скорость отправки писем 
`postbox.send.rate` | 1 письмо в секунду ||
|| Максимальная частота вызовов метода [SendBulkEmail](../postbox/operations/send-bulk-email.md) в одном облаке
`postbox.send_bulk.rate` | 1 запрос в секунду ||
|| Максимальное количество писем, которое можно [отправить](../postbox/operations/send-email.md#send-email) за интервал времени, равный 24 часам
`postbox.emailsSent.count` | 200 ||
|| Максимальное количество [конфигураций](../postbox/concepts/glossary.md#configuration)
`postbox.configurationSets.count` | 10 ||
|#

#### Лимиты {#postbox-limits}

Для метода [SendBulkEmail](../postbox/operations/send-bulk-email.md) действуют следующие лимиты:

#|
|| Вид ограничения | Значение ||
|| Максимальное количество элементов `BulkEmailEntries` в одном запросе | 50 ||
|| Максимальное суммарное количество получателей во всех элементах `BulkEmailEntries`^1^ | 500 ||
|| Максимальный суммарный размер темы и тела общего шаблона (`TemplateContent.Subject`, `TemplateContent.Text` и `TemplateContent.Html`) | 1 МБ ||
|| Максимальное количество переменных в общем шаблоне | 50 ||
|#

^1^ При подсчете получателей учитываются адреса из `ToAddresses`, `CcAddresses` и `BccAddresses`.

## Yandex Cloud Router {#cloud-router}

Сервис — `cloud-router`, тип ресурса — `organization-manager.organization`.

#### Квоты {#cloud-router-quotas}

Вид ограничения | Значение
----- | -----
Количество виртуальных маршрутизаторов в организации | 2
Количество облачных сетей, подключенных к одному виртуальному маршрутизатору | 5
Количество приватных соединений, подключенных к одному виртуальному маршрутизатору | 5
Количество IP-префиксов в одном виртуальном маршрутизаторе | 100

#### Лимиты {#cloud-router-limits}

Вид ограничения | Значение
----- | -----
Максимальное количество облачных сетей в одном виртуальном маршрутизаторе | 300
Максимальное количество облачных сетей в одном запросе создания или изменения виртуального маршрутизатора | 50

## Yandex Cloud Video {#video}

Сервис — `video`, тип ресурса — `organization-manager.organization`.

#### Квоты {#quotas}

#|
|| Вид ограничения | Значение ||
|| Максимальное количество [каналов](../video/concepts/index.md#channels) в одной организации
`video.channels.count` | 25 ||
|| Общее количество [видео](../video/concepts/videos.md) во всех каналах
`video.videos.count` | 5 000 ||
|| Количество [плейлистов](../video/concepts/playlists.md) во всех каналах
`video.playlists.count` | 500 ||
|| Количество одновременных процессов по транскодированию видео с нейросетевыми функциями: [суммаризация](../video/concepts/videos.md#summarization), [нейроперевод](../video/concepts/videos.md#stranslation) и генерация [субтитров](../video/concepts/videos.md#subtitles)
`video.transcodingsWithNeuroFeatures.rate` | 1 ||
|| Количество [трансляций](../video/concepts/streams.md) в одной организации
`video.streams.count` | 500 ||
|| Количество одновременных [трансляций](../video/concepts/streams.md#streams) в одной организации
`video.parallelStreams.count` | 1 ||
|| Количество [эпизодов](../video/concepts/streams.md#episodes) во всех трансляциях
`video.episodes.count` | 500 ||
|| Общее количество [обложек](../video/operations/video/add-thumbnail.md) к видео во всех каналах
`video.thumbnails.count` | 20 000 ||
|| Количество [шаблонов плеера](../video/concepts/presets.md) во всех каналах
`video.stylePresets.count` | 100 ||
|#

#### Лимиты {#limits}

**Вид ограничения** | **Значение**
----- | -----
Максимальное разрешение видео и трансляций | [1080p](https://en.wikipedia.org/wiki/1080p)
Максимальная длительность трансляции | 24 часа
Максимальная длительность видео для включения суммаризации, нейроперевода и генерации субтитров | 4 часа

## Yandex Compute Cloud {#compute}

Сервис — `compute`, тип ресурса — `resource-manager.cloud`.

## Квоты {#compute-quotas}

### Квоты на виртуальные машины и группы виртуальных машин {#vm-quotas}

#|
|| Вид ограничения | Значение ||
|| Количество [виртуальных машин](../compute/concepts/vm.md) в одном [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud)
`compute.instances.count` | 12 ||
|| Количество [групп виртуальных машин](../compute/concepts/instance-groups/index.md) в одном облаке
`compute.instanceGroups.count` | 10 ||
|| Количество [групп размещения](../compute/concepts/placement-groups.md) в одном облаке
`compute.placementGroups.count` | 2 ||
|| Общий объем RAM виртуальных машин в одной зоне доступности^1,2^
`compute.instanceMemory.size.ru-central1-*` | 16 ГБ ||
|| Максимальное количество ВМ в разделе группы размещения ВМ со стратегией [размещения разделами](../compute/concepts/placement-groups.md#partition) | 100 ||
|| Максимальное количество [групп безопасности](../vpc/concepts/security-groups.md) на один [сетевой интерфейс](../compute/concepts/network.md)

{% note warning %}

Увеличение данной квоты доступно только по согласованию с вашим аккаунт-менеджером.

{% endnote %}

| 5 ||
|#


### Квоты на vCPU {#vcpu-quotas}

#|
|| Вид ограничения | Значение ||
|| Количество [vCPU](../compute/concepts/performance-levels.md) виртуальных машин в одной зоне доступности^1,2^
`compute.instanceCores.count.ru-central1-*` | 2 ||
|| Количество vCPU виртуальных машин на платформах Compute Optimized в одной зоне доступности^1,2^
`compute.instanceHighFreqCores.count.ru-central1-*` | 0 ||
|#


### Квоты на GPU {#gpu-quotas}

#|
|| Вид ограничения | Значение ||
|| Количество [GPU](../compute/concepts/gpus.md) NVIDIA® Tesla® V100 в одном облаке^1^
`compute.instanceGpus.count` | 0 ||
|| Количество GPU NVIDIA® Ampere® A100 в одном облаке^1^
`compute.instanceA100Gpus.count` | 0 ||
|| Количество GPU на платформе AMD EPYC™ 9474F with Gen2 в одном облаке^1^
`compute.instanceV3IGpus.count` | 0 ||
|| Количество GPU NVIDIA® Tesla® T4 в одном облаке^1^
`compute.instanceT4Gpus.count` | 0 ||
|| Количество GPU на платформе Intel Ice Lake with T4i в одном облаке^1^
`compute.instanceT4IGpus.count` | 0 ||
|| Количество GPU NVIDIA® Tesla® T4 в зоне доступности ru-central1-d^1,2^
`compute.instanceT4Gpus.count` | 0 ||
|#


### Квоты на диски {#disk-quotas}

#|
|| Вид ограничения | Значение ||
|| Количество [дисков](../compute/concepts/disk.md) в одном облаке
`compute.disks.count` | 32 ||
|| Количество [групп размещения дисков](../compute/concepts/disk-placement-group.md) в одном облаке
`compute.diskPlacementGroups.count` | 5 ||
|| Общий объем [HDD-дисков](../compute/concepts/disk.md#disks-types) в одной зоне доступности^2^
`compute.hddDisks.size.ru-central1-*` | 20 ГБ ||
|| Общий объем SSD-дисков в одной зоне доступности^2^
`compute.ssdDisks.size.ru-central1-*` | 10 ГБ ||
|| Общий объем нереплицируемых SSD-дисков в одной зоне доступности^2^
`compute.ssdNonReplicatedDisks.size.ru-central1-*` | 0 ГБ ||
|| Общий объем высокопроизводительных SSD-дисков в одной зоне доступности^2^
`compute.ssdIOM3Disks.size.ru-central1-*` | 0 ГБ ||
|#


### Квоты на файловые хранилища {#fs-quotas}

#|
|| Вид ограничения | Значение ||
|| Количество [сетевых файловых хранилищ](../compute/concepts/filesystem.md) в одном облаке
`compute.filesystems.count` | 100 ||
|| Общий объем сетевых файловых HDD-хранилищ в одной зоне доступности^2^
`compute.hddFilesystems.size.ru-central1-*` | 0 ГБ ||
|| Общий объем сетевых файловых SSD-хранилищ в одной зоне доступности^2^
`compute.ssdFilesystems.size.ru-central1-*` | 0 ГБ ||
|#


### Квоты на образы {#image-quotas}

#|
|| Вид ограничения | Значение ||
|| Количество [образов](../compute/concepts/image.md) в одном облаке
`compute.images.count` | 32 ||
|| Общий объем образов в одном облаке
`compute.images.size` | 1 024 ГБ ||
|| Количество [образов, оптимизированных для развертывания](../compute/concepts/image.md#images-optimized-for-deployment), в одном облаке^3^
`compute.diskPools.count` | 0 ||
|#

{% note info %}

При развертывании оптимизированных образов учитываются также квоты на количество образов в одном облаке и на общий объем образов в одном облаке. При необходимости запросите их увеличение у [технической поддержки](https://center.yandex.cloud/support).

{% endnote %}


### Квоты на снимки дисков {#snapshot-quotas}

#|
|| Вид ограничения | Значение ||
|| Количество [снимков дисков](../compute/concepts/snapshot.md) в одном облаке
`compute.snapshots.count` | 32 ||
|| Общий объем снимков дисков в одном облаке
`compute.snapshots.size` | 400 ГБ ||
|| Количество [расписаний для снимков дисков](../compute/concepts/snapshot-schedule.md) в одном облаке
`compute.snapshotSchedules.count` | 32 ||
|#


### Квоты на выделенные хосты {#dedicated-host-quotas}

#|
|| Вид ограничения | Значение ||
|| Количество [выделенных хостов](../compute/concepts/dedicated-host.md) в одном облаке^3^
`compute.dedicatedHosts.count` | 0 ||
|| Количество групп выделенных хостов в одном облаке
`compute.hostGroups.count` | 6 ||
|#


### Другие квоты {#compute-other-quotas}

#|
|| Вид ограничения | Значение ||
|| Количество [пулов резервов виртуальных машин](../compute/concepts/reserved-pools.md) в одном облаке^3^
`compute.reservedInstancePools.count` | 1 ||
|| Количество одновременно выполняемых [операций](../api-design-guide/concepts/operation.md) в одном [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder) | 15 ||
|#

^1^ Квота включает в себя ресурсы свободных слотов в [пулах резервов ВМ](../compute/concepts/reserved-pools.md).


^2^ Идентификаторы зональных квот указаны с суффиксом `ru-central1-*`, где `*` — индекс зоны доступности. Например, `compute.instanceCores.count.ru-central1-d`.


^3^ Чтобы увеличить [квоты](https://console.yandex.cloud/cloud?section=quotas) на оптимизированные для развертывания образы, выделенные хосты или пулы резервов ВМ, обратитесь в [техническую поддержку](https://center.yandex.cloud/support).

## Лимиты {#compute-limits}

### Лимиты виртуальных машин {#compute-limits-vm}

Лимиты для одной ВМ зависят от ее [платформы](../compute/concepts/vm-platforms.md):

{% list tabs group=platforms %}

- Intel Broadwell {#broadwell}

  #|
  || **Вид ограничения** | > | > | **Значение** ||
  || Максимальное количество vCPU для одной ВМ | > | > | 32 ||
  || Максимальный объем виртуальной памяти для одной ВМ | > | Без GPU | 256 ГБ ||
  || ^ | > | С GPU | 384 ГБ ||
  || Максимальное количество GPU, подключенных к одной ВМ | > | > | 4 ||
  || Максимальное количество дисков и файловых хранилищ, подключенных к одной ВМ^4^ | [Топология шины](../compute/concepts/hardware-generations.md#configurations) `PCI_TOPOLOGY_V1` | Кол-во vCPU <= 18 | 8 ||
  || ^ | ^ | Кол-во vCPU > 18 | 16^5^ ||
  || ^ | Топология шины `PCI_TOPOLOGY_V2` | Кол-во vCPU <= 4 | 62 ||
  || ^ | ^ | Кол-во vCPU >= 6 | 80 ||
  || Максимальное количество [сетевых интерфейсов](../compute/concepts/network.md), подключенных к одной ВМ | Топология шины
  `PCI_TOPOLOGY_V1` | > | 8^5^ ||
  || ^ | Топология шины `PCI_TOPOLOGY_V2` | Кол-во vCPU <= 4 | 20 ||
  || ^ | ^ | Кол-во vCPU >= 6 | 32 ||
  || Максимальное количество ВМ в одной группе размещения ВМ со стратегией [распределенного размещения](../compute/concepts/placement-groups.md#spread) | > | > | 5 ||
  |#

- Intel Cascade Lake {#cascade}

  #|
  || **Вид ограничения** | > | > | **Значение** ||
  || Максимальное количество vCPU для одной ВМ | > | Без GPU | 80 ||
  || ^ | > | С GPU | 64 ||
  || Максимальный объем виртуальной памяти для одной ВМ | > | Без GPU | 1 280 ГБ ||
  || ^ | > | С GPU | 384 ГБ ||
  || Максимальное количество GPU, подключенных к одной ВМ | > | > | 8 ||
  || Максимальное количество дисков и файловых хранилищ, подключенных к одной ВМ^4^ | [Топология шины](../compute/concepts/hardware-generations.md#configurations) `PCI_TOPOLOGY_V1` | Кол-во vCPU <= 20 | 8 ||
  || ^ | ^ | Кол-во vCPU > 20 | 16^5^ ||
  || ^ | Топология шины `PCI_TOPOLOGY_V2` | Кол-во vCPU <= 4 | 62 ||
  || ^ | ^ | Кол-во vCPU >= 6 | 80 ||
  || Максимальное количество [сетевых интерфейсов](../compute/concepts/network.md), подключенных к одной ВМ | Топология шины
  `PCI_TOPOLOGY_V1` | > | 8^5^ ||
  || ^ | Топология шины `PCI_TOPOLOGY_V2` | Кол-во vCPU <= 4 | 20 ||
  || ^ | ^ | Кол-во vCPU >= 6 | 32 ||
  || Максимальное количество ВМ в одной группе размещения ВМ со стратегией [распределенного размещения](../compute/concepts/placement-groups.md#spread) | > | > | 5 ||
  |#

- Intel Ice Lake {#ice}

  #|
  || **Вид ограничения** | > | > | **Значение** ||
  || Максимальное количество vCPU для одной ВМ | > | > | 96 ||
  || Максимальный объем виртуальной памяти для одной ВМ | > | > | 640 ГБ ||
  || Максимальное количество дисков и файловых хранилищ, подключенных к одной ВМ^4^ | [Топология шины](../compute/concepts/hardware-generations.md#configurations) `PCI_TOPOLOGY_V1` | Кол-во vCPU <= 32 | 8 ||
  || ^ | ^ | Кол-во vCPU > 32 | 16^5^ ||
  || ^ | Топология шины `PCI_TOPOLOGY_V2` | Кол-во vCPU <= 4 | 62 ||
  || ^ | ^ | Кол-во vCPU >= 6 | 80 ||
  || Максимальное количество [сетевых интерфейсов](../compute/concepts/network.md), подключенных к одной ВМ | Топология шины
  `PCI_TOPOLOGY_V1` | > | 8^5^ ||
  || ^ | Топология шины `PCI_TOPOLOGY_V2` | Кол-во vCPU <= 4 | 20 ||
  || ^ | ^ | Кол-во vCPU >= 6 | 32 ||
  || Максимальное количество ВМ в одной группе размещения ВМ со стратегией [распределенного размещения](../compute/concepts/placement-groups.md#spread) | > | > | 5 ||
  |#

- Intel Ice Lake (Compute Optimized) {#optimized}

  #|
  || **Вид ограничения** | > | > | **Значение** ||
  || Максимальное количество vCPU для одной ВМ | > | > | 56 ||
  || Максимальный объем виртуальной памяти для одной ВМ | > | > | 448 ГБ ||
  || Максимальное количество дисков и файловых хранилищ, подключенных к одной ВМ^4^ | [Топология шины](../compute/concepts/hardware-generations.md#configurations) `PCI_TOPOLOGY_V1` | Кол-во vCPU <= 32 | 8 ||
  || ^ | ^ | Кол-во vCPU > 32 | 16^5^ ||
  || ^ | Топология шины `PCI_TOPOLOGY_V2` | Кол-во vCPU <= 4 | 62 ||
  || ^ | ^ | Кол-во vCPU >= 6 | 80 ||
  || Максимальное количество [сетевых интерфейсов](../compute/concepts/network.md), подключенных к одной ВМ | Топология шины
  `PCI_TOPOLOGY_V1` | > | 8^5^ ||
  || ^ | Топология шины `PCI_TOPOLOGY_V2` | Кол-во vCPU <= 4 | 20 ||
  || ^ | ^ | Кол-во vCPU >= 6 | 32 ||
  || Максимальное количество ВМ в одной группе размещения ВМ со стратегией [распределенного размещения](../compute/concepts/placement-groups.md#spread) | > | > | 5 ||
  |#

{% endlist %}

^4^ Включая загрузочный диск.

^5^ На старте к ВМ может быть подключено не более 14 устройств, включая загрузочный диск и сетевую карту. Остальные устройства требуется подключать к уже запущенной ВМ. Обратите внимание, если вы перезапустите ВМ, к которой подключено более 14 устройств, она не сможет загрузиться.

{% note warning %}

Чтобы гарантировать работоспособность и производительность ВМ с большим числом дисковых устройств и сетевых интерфейсов, такое количество устройств и интерфейсов должно поддерживаться не только поколением оборудования ВМ, но и операционной системой, а также обеспечиваться достаточным количеством vCPU и объемом RAM.

{% endnote %}

### Лимиты виртуальных машин на работу с дисками {#compute-limits-vm-disks}

Указанные ниже значения — это ограничения со стороны ВМ. Они масштабируются вместе с количеством vCPU: значение в строке умножается на количество vCPU и задает верхнюю границу суммарной нагрузки на все диски, подключенные к ВМ. Например, для ВМ с 4 vCPU и сетевым SSD-диском суммарный максимальный IOPS не может превышать _4 × 3 500 = 14 000_.

Фактическая производительность отдельного диска ограничена также его [собственными лимитами](../compute/concepts/limits.md#compute-limits-disks). Итоговое значение определяется как минимум из лимита ВМ и лимита диска.

{% note info %}

Лимиты на IOPS и пропускную способность отдельного диска зависят от количества [блоков размещения](../compute/concepts/storage-read-write.md). Подробнее в разделе [Производительность дисков и файловых хранилищ](../compute/concepts/storage-read-write.md#performance).

{% endnote %}

{% list tabs group=disks %}

- Сетевой SSD-диск {#net-ssd}

  Вид ограничения | Значение
  --- | ---
  Максимальный^6^ [IOPS](../compute/concepts/storage-read-write.md) на каждый vCPU ВМ | 3 500
  Максимальная^7^ [пропускная способность](../compute/concepts/storage-read-write.md) на каждый vCPU ВМ | 45 МБ/с

- Сетевой HDD-диск {#net-hdd}

  Вид ограничения | Значение
  --- | ---
  Максимальный^6^ [IOPS](../compute/concepts/storage-read-write.md) на каждый vCPU ВМ | 3 500
  Максимальная^7^ [пропускная способность](../compute/concepts/storage-read-write.md) на каждый vCPU ВМ | 45 МБ/с

- Нереплицируемый SSD-диск {#non-replicated-ssd}

  Вид ограничения | Значение
  --- | ---
  Суммарное количество нереплицируемых SSD-дисков в одной группе размещения | 8
  Максимальный^6^ [IOPS](../compute/concepts/storage-read-write.md) на каждый vCPU ВМ | 10 000
  Максимальный^6^ IOPS для одной ВМ | 100 000
  Максимальная^7^ [пропускная способность](../compute/concepts/storage-read-write.md) на каждый vCPU ВМ | 100 МБ/с
  Максимальная^7^ пропускная способность для одной ВМ | 1 ГБ/с

- Сверхбыстрое сетевое хранилище с тремя репликами (SSD) {#high-perf-ssd}

  Вид ограничения | Значение
  --- | ---
  Максимальный^6^ [IOPS](../compute/concepts/storage-read-write.md) на каждый vCPU ВМ | 10 000
  Максимальный^6^ IOPS для одной ВМ | 100 000
  Максимальная^7^ [пропускная способность](../compute/concepts/storage-read-write.md) на каждый vCPU ВМ | 100 МБ/с
  Максимальная^7^ пропускная способность для одной ВМ | 1 ГБ/с

{% endlist %}

### Лимиты дисков и файловых хранилищ {#compute-limits-disks}

{% list tabs group=disks %}

- Сетевой SSD-диск {#net-ssd}

  Вид ограничения | Значение
  --- | ---
  Максимальный размер диска | 256 ТБ
  Размер [блока размещения](../compute/concepts/storage-read-write.md) | 32 ГБ
  Максимальный^6^ IOPS на запись, на 1 диск | 40 000
  Максимальный^6^ IOPS на запись, на блок размещения | 1 000
  Максимальная^7^ пропускная способность на запись, на 1 диск | 450 МБ/с
  Максимальная^7^ пропускная способность на запись, на блок размещения | 15 МБ/с
  Максимальный^6^ IOPS на чтение, на 1 диск | 20 000
  Максимальный^6^ IOPS на чтение, на блок размещения | 1 000
  Максимальная^7^ пропускная способность на чтение, на 1 диск | 450 МБ/с
  Максимальная^7^ пропускная способность на чтение, на блок размещения | 15 МБ/с

- Сетевой HDD-диск {#net-hdd}

  Вид ограничения | Значение
  --- | ---
  Максимальный размер диска | 256 ТБ
  Размер [блока размещения](../compute/concepts/storage-read-write.md) | 256 ГБ
  Максимальный^6^ IOPS на запись, на 1 диск | 11 000
  Максимальный^6^ IOPS на запись, на блок размещения | 300
  Максимальная^7^ пропускная способность на запись, на 1 диск | 240 МБ/с
  Максимальная^7^ пропускная способность на запись, на блок размещения | 30 МБ/с
  Максимальный^6^ IOPS на чтение, на 1 диск | 2 000
  Максимальный^6^ IOPS на чтение, на блок размещения | 300
  Максимальная^7^ пропускная способность на чтение, на 1 диск | 240 МБ/с
  Максимальная^7^ пропускная способность на чтение, на блок размещения | 30 МБ/с

- Нереплицируемый SSD-диск {#non-replicated-ssd}

  Вид ограничения | Значение
  --- | ---
  Минимальный размер нереплицируемого диска | 93 ГБ
  Размер [блока размещения](../compute/concepts/storage-read-write.md) | 93 ГБ
  Максимальный^6^ IOPS на запись, на 1 диск | 75 000
  Максимальный^6^ IOPS на запись, на блок размещения | 5 600
  Максимальная^7^ пропускная способность на запись, на 1 диск | 1 ГБ/с
  Максимальная^7^ пропускная способность на запись, на блок размещения | 82 МБ/с
  Максимальный^6^ IOPS на чтение, на 1 диск | 75 000
  Максимальный^6^ IOPS на чтение, на блок размещения | 28 000
  Максимальная^7^ пропускная способность на чтение, на 1 диск | 1 ГБ/с
  Максимальная^7^ пропускная способность на чтение, на блок размещения | 110 МБ/с

- Сверхбыстрое сетевое хранилище с тремя репликами (SSD) {#high-perf-ssd}

  Вид ограничения | Значение
  --- | ---
  Минимальный размер сверхбыстрого сетевого хранилища с тремя репликами (SSD) | 93 ГБ
  Размер [блока размещения](../compute/concepts/storage-read-write.md) | 93 ГБ
  Максимальный^6^ IOPS на запись, на 1 диск | 40 000
  Максимальный^6^ IOPS на запись, на блок размещения | 5 600
  Максимальная^7^ пропускная способность на запись, на 1 диск | 1 ГБ/с
  Максимальная^7^ пропускная способность на запись, на блок размещения | 82 МБ/с
  Максимальный^6^ IOPS на чтение, на 1 диск | 75 000
  Максимальный^6^ IOPS на чтение, на блок размещения | 28 000
  Максимальная^7^ пропускная способность на чтение, на 1 диск | 1 ГБ/с
  Максимальная^7^ пропускная способность на чтение, на блок размещения | 110 МБ/с

{% endlist %}

{% list tabs group=storages %}

- SSD-хранилище {#ssd}

  Вид ограничения | Значение
  --- | ---
  Максимальный размер хранилища | 8 ТБ
  Размер блока размещения | 32 ГБ
  Максимальное количество файлов в хранилище | 1 000 000
  Максимальный размер одного файла в хранилище | 300 ГБ

- HDD-хранилище {#hdd}

  Вид ограничения | Значение
  --- | ---
  Максимальный размер хранилища | 8 ТБ
  Размер блока размещения | 256 ГБ
  Максимальное количество файлов в хранилище | 1 000 000
  Максимальный размер одного файла в хранилище | 300 ГБ

{% endlist %}

Операции чтения и записи потребляют один и тот же дисковый ресурс — чем больше производится операций чтения, тем меньше операций записи, и наоборот. Подробнее читайте в разделе [Операции чтения и записи](../compute/concepts/storage-read-write.md).

^6^ Для получения максимального значения IOPS рекомендуется делать операции чтения и записи, по объему близкие к размеру блока диска (по умолчанию — 4 КБ).

^7^ Для получения максимального значения пропускной способности рекомендуется делать чтения и записи размером 4 МБ.

### Лимиты расписаний для снимков дисков {#compute-limits-snapshot-schedule}

Вид ограничения | Значение
--- | ---
Количество дисков, добавленных в расписание | 1 000
Количество расписаний, в которые добавлен диск | 1 000

### Прочие лимиты {#compute-other-limits}

Вид ограничения | Значение
--- | ---
Время на завершение процессов при остановке ВМ^8^ | 30 секунд

^8^ При остановке ВМ [гипервизор](../glossary/virtualization.md) посылает операционной системе ВМ сигнал о завершении работы. В течение 30 секунд ОС должна мягко завершить текущие процессы, чтобы избежать потери данных. По истечении этого времени процесс ВМ принудительно останавливается.

## Yandex Container Registry {#container-registry}

Сервис — `container-registry`, тип ресурса — `resource-manager.cloud`.

#### Квоты {#container-registry-quotas}

#|
|| Вид ограничения | Значение ||
|| Максимальное количество [реестров](../container-registry/concepts/registry.md) в одном [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) 
`container-registry.registries.count` | 10 ||
|| Количество одновременных запусков [сканирования](../container-registry/concepts/vulnerability-scanner.md) [Docker-образа](../container-registry/concepts/docker-image.md) в одном облаке 
`container-registry.parallelScans.count` | 10 ||
|#


#### Лимиты {#container-registry-limits}

Вид ограничения | Значение
--- | ---
Максимальный размер одного слоя Docker-образа | 150 ГБ
Максимальное количество слоев в сканируемом Docker-образе | 127
Максимальное количество Docker-образов в одном [репозитории](../container-registry/concepts/repository.md), которое может проверить тестовый запуск [политики автоматического удаления Docker-образов](../container-registry/concepts/lifecycle-policy.md) | 50 000
Максимальный размер Docker-образа для сканирования | 4 ГБ
Максимальное количество Docker-образов, которое можно [сканировать](../container-registry/operations/scanning-docker-image.md) за один запрос | 10 000

## Yandex Data Processing {#dataproc}

#### Квоты {#dataproc-quotas}

Виртуальные машины, из которых состоят кластеры сервиса Yandex Data Processing, расходуют [квоты](https://console.yandex.cloud/cloud?section=quotas) вашего облака для сервиса Yandex Compute Cloud.

#### Лимиты {#dataproc-limits}

Вид ограничения | Значение
--- | ---
Минимальная конфигурация хоста | b2.medium (2 × [50%](../compute/concepts/performance-levels.md) vCPU Intel Cascade Lake, 4 ГБ RAM)
Максимальная конфигурация хоста | m4a-c224-m1792 (224 vCPU AMD Zen 4, 1792 ГБ RAM)
Максимальное общее количество подкластеров | 12
Максимальное количество хостов в одном подкластере | 32
Максимальный объем хранилища для одного хоста на сетевых HDD- (`network-hdd`) или SSD-дисках (`network-ssd`) | 4096 ГБ
Максимальный объем хранилища для одного хоста на сетевых нереплицируемых дисках (`network-ssd-nonreplicated`) | 262 074 ГБ

## Yandex Data Transfer {#data-transfer}

Сервис — `data-transfer`, тип ресурса — `resource-manager.cloud`.

#### Квоты {#dataproc-quotas}

#|
|| Вид ограничения | Значение ||
|| Количество эндпоинтов 
`datatransfer.total_endpoints.count` | 100 ||
|| Количество трансферов 
`datatransfer.total_transfers.count` | 50 ||
|| Количество запущенных трансферов 
`datatransfer.running_transfers.count` | 10 ||
|#


#### Лимиты {#dataproc-limits}

| Вид ограничения                                | Значение |
|------------------------------------------------|---------:|
| Количество эндпоинтов                          |      400 |
| Количество трансферов                          |      200 |
| Количество запущенных трансферов               |       50 |

## Yandex Identity and Access Management {#iam}

Сервис — `iam`, тип ресурса — `resource-manager.cloud` или `organization-manager.organization`.

#### Квоты {#iam-quotas}

#|
|| Вид ограничения | Значение ||
|| Суммарное количество [привязок](../iam/concepts/access-control/index.md#access-bindings) прав доступа в облаке^1^
`iam.accessBindings.count` | 1 000 ||
|| Суммарное количество [привязок](../iam/concepts/access-control/index.md#access-bindings) прав доступа в организации^1^
`iam.accessBindings.count` | 2 000 ||
|| Количество назначенных [политик авторизации](../iam/concepts/access-control/access-policies.md) в облаке
`iam.accessPolicyBindings.count` | 100 ||
|| Количество назначенных [политик авторизации](../iam/concepts/access-control/access-policies.md) в организации
`iam.accessPolicyBindings.count` | 200 ||
|| Количество федераций сервисных аккаунтов
`iam.oidcWLIFederations.count` | 50 ||
|| Количество сервисных аккаунтов, привязанных к федерациям
`iam.saFederatedCredentials.count` | 200 ||
|| Количество сервисных аккаунтов в одном облаке
`iam.serviceAccounts.count` | 100 ||
|| Количество API-ключей  в одном облаке
`iam.apiKeys.count` | 1 000 ||
|| Количество авторизованных ключей  в одном облаке
`iam.authorizedKeys.count` | 1 000 ||
|| Количество статических ключей  в одном облаке
`iam.accessKeys.count` | 1 000 ||
|#

^1^ Квота учитывает не только привязки на само облако или организацию, но и все привязки на вложенные в них ресурсы, поэтому квота организации всегда не меньше квоты облака.


#### Лимиты {#iam-limits}

Лимиты для сервиса Identity and Access Management не определены.

## Yandex Identity Hub {#organization}

Сервис — `organization-manager`, тип ресурса — `organization-manager.organization`.

#### Квоты {#organization-quotas}

#|
|| Вид ограничения | Значение ||
|| Максимальное количество субъектов в организации 
`organization-manager.memberships.count` | 10 000 ||
|| Максимальное количество организаций, в которых может присутствовать субъект (квота на субъекта) | 100 ||
|| Максимальное количество приглашений в организации 
`organization-manager.invites.count` | 100 ||
|| Максимальное количество организаций, которые может создать субъект | 10 ||
|| Максимальное количество федераций в организации 
`organization-manager.federations.count` | 10 ||
|| Количество правил в политиках аутентификации в организации
`organization-manager.authenticationPolicyRules.count` | 10 ||
|| Количество SAML-сертификатов для федераций
`organization-manager.federationCertificates.count` | 100 ||
|| Количество пользователей во всех федерациях в организации
`organization-manager.federationUsers.count` | 1 000 ||
|| Количество приложений-ссылок в организации
`organization-manager.linkedApplications.count` | 100 ||
|| Максимальное количество сертификатов в федерации | 100 ||
|| Максимальное количество субъектов в федерации | 10 000 ||
|| Максимальное количество облаков в организации | 5 ||
|| Максимальное количество назначений прав доступа на организацию | 2 000 ||
|| Максимальное количество профилей OS Login в организации | 4 000 ||
|| Максимальное количество групп в организации | 100 ||
|| Максимальное количество членов в группе | 1 000 ||
|| Максимальное количество групп, в которых может состоять пользователь | 1 000 ||
|#

#### Лимиты {#organization-limits}

Лимиты для сервиса Yandex Identity Hub не определены.

## Yandex Key Management Service {#kms}

Сервис — `kms`, тип ресурса — `resource-manager.cloud`.

#### Квоты {#kms-quotas}

#|
|| Вид ограничения | Значение ||
|| Количество [симметричных ключей](../kms/concepts/key.md)
`kms.keys.count` | 100 ||
|| Количество [асимметричных ключей шифрования](../kms/concepts/asymmetric-encryption-key.md)
`kms.asymmetricEncryptionKeys.count` | 100 ||
|| Количество [асимметричных ключей подписи](../kms/concepts/asymmetric-signature-key.md)
`kms.asymmetricSignatureKeys.count` | 100 ||
|#


#### Лимиты {#kms-limits}

Вид ограничения | Значение
----- | -----
Количество версий у одного ключа | 100
Максимальный объем данных для шифрования [encrypt](../kms/api-ref/SymmetricCrypto/encrypt.md)-операцией | 32 КБ

## Yandex Lockbox {#lockbox}

Сервис — `lockbox`, тип ресурса — `resource-manager.cloud`.

#### Квоты {#quotas}

#|
|| Вид ограничения | Значение ||
|| Количество [секретов](../lockbox/concepts/secret.md#secret)
`lockbox.secrets.count` | 10 000 ||
|| Количество [версий](../lockbox/concepts/secret.md#version) одного секрета
`lockbox.versions.count` | 1 000 ||
|#

#### Лимиты {#limits}

Вид ограничения | Значение
----- | -----
Максимальный суммарный размер значений из пар ключей-значений в версии секрета | 64 КБ
Максимальное количество версий одного секрета ^*^ | 1000

\* Удаленные версии не учитываются.

## Yandex Managed Service for Apache Airflow™ {#airflow}

Сервис — `managed-airflow`, тип ресурса — `resource-manager.cloud`.

#### Квоты {#quotas}

#|
|| Вид ограничения | Значение ||
|| Количество кластеров в одном облаке 
`managed-airflow.clusters.count` | 5 ||
|| Суммарное количество ядер процессора для всех компонентов кластеров в одном облаке 
`managed-airflow.cpu.count` | 128 ||
|| Суммарный объем виртуальной памяти для всех компонентов кластеров в одном облаке 
`managed-airflow.memory.size` | 256 ГБ ||
|#

#### Лимиты {#limits}

Вид ограничения | Максимальное значение
--- | ---
Суммарное количество ядер процессора для всех компонентов кластера | 104
Суммарный объем виртуальной памяти для всех компонентов кластера | 416 ГБ
Суммарный объем данных в хранилище метаданных кластера | 50 ГБ

## Yandex Managed Service for Apache Kafka® {#mkf}

Сервис — `mdb`, тип ресурса — `resource-manager.cloud`.

#### Квоты {#mkf-quotas}

#|
|| Вид ограничения | Значение ||
|| Количество кластеров в одном облаке 
`mdb.clusters.count` | 16 ||
|| Суммарное количество ядер процессора для всех хостов баз данных в одном облаке 
`mdb.cpu.count` | 64 ||
|| Суммарный объем виртуальной памяти для всех хостов баз данных в одном облаке 
`mdb.memory.size` | 512 ГБ ||
|| Суммарный объем хранилищ для всех кластеров в одном облаке 
`mdb.ssd.size` | 4 096 ГБ ||
|| Количество GPU 
`mdb.gpu.count` | 0 ||
|#


#### Лимиты {#mkf-limits}

| Вид ограничения                                                                                                      | Минимальное значение                                                                                  | Максимальное значение                            |
|:---------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------|:-------------------------------------------------|
| Класс хоста                                                                                                          | b2.medium (2 × [50%](../compute/concepts/performance-levels.md) vCPU Intel Cascade Lake, 4 ГБ RAM) | m4a-c224-m1792 (224 vCPU AMD Zen 4, 1792 ГБ RAM) |
| Количество брокеров в кластере при использовании хранилища на сетевых HDD- или SSD-дисках либо при использовании сверхбыстрого сетевого хранилища с тремя репликами (SSD) | 1                                                                                                     | 32                                               |
| Количество брокеров в кластере при использовании хранилища на нереплицируемых SSD-дисках или на локальных SSD-дисках | 1                                                                                                     | 32                                               |
| Объем данных на брокере при использовании хранилища на сетевых SSD-дисках                                            | 10 ГБ                                                                                                 | 32768 ГБ                                          |
| Объем данных на брокере при использовании хранилища на сетевых HDD-дисках                                            | 10 ГБ                                                                                                 | 2048 ГБ                                          |
| Объем данных на брокере при использовании хранилища на нереплицируемых SSD-дисках либо при использовании сверхбыстрого сетевого хранилища с тремя репликами (SSD) | 93 ГБ                                                                                                 | 8184 ГБ                                          |
| Объем данных на брокере при использовании хранилища на локальных SSD-дисках (для платформы Intel Cascade Lake)       | 100 ГБ                                                                                                | 1500 ГБ                                          |
| Объем данных на брокере при использовании хранилища на локальных SSD-дисках (для платформ Intel Ice Lake и AMD Zen 4)           | 368 ГБ                                                                               | 5888 ГБ                           |

## Yandex Managed Service for Apache Spark™ {#msp}

Сервис — `managed-spark`, тип ресурса — `resource-manager.cloud`.

#### Квоты {#quotas}

#|
|| Вид ограничения | Значение ||
|| Количество кластеров в одном облаке
`managed-spark.clusters.count` | 2 ||
|| Количество пользовательских окружений в одном облаке
`managed-spark.environments.count` | 50 ||
|| Суммарное количество ядер процессора для всех хостов под драйверы и исполнители в одном облаке
`managed-spark.cpu.count` | 128 ||
|| Суммарный объем виртуальной памяти для всех хостов под драйверы и исполнители в одном облаке
`managed-spark.memory.size` | 256 ГБ ||
|#

#### Лимиты {#limits}

| Вид ограничения                               | Минимальное значение     | Максимальное значение          |
|:----------------------------------------------|:-------------------------|:-------------------------------|
| Класс хоста                                   | c2-m8 (2 vCPU, 8 ГБ RAM) | c32-m256 (32 vCPU, 256 ГБ RAM) |
| Количество хостов для драйверов в кластере    | 0                        | 100                            |
| Количество хостов для исполнителей в кластере | 0                        | 100                            |

## Yandex Managed Service for ClickHouse® {#mch}

Сервис — `mdb`, тип ресурса — `resource-manager.cloud`.

#### Квоты {#mch-quotas}

#|
|| **Вид ограничения** | **Значение** ||
|| Количество кластеров в одном облаке 
`mdb.clusters.count` | 16 ||
|| Суммарное количество ядер процессора для всех хостов баз данных в одном облаке 
`mdb.cpu.count` | 64 ||
|| Суммарный объем виртуальной памяти для всех хостов баз данных в одном облаке 
`mdb.memory.size` | 512 ГБ ||
|| Суммарный объем хранилищ для всех кластеров в одном облаке 
`mdb.ssd.size` | 4 096 ГБ ||
|| Количество GPU 
`mdb.gpu.count` | 0 ||
|#

#### Лимиты {#mch-limits}

#|
|| **Вид ограничения** | **Минимальное значение** | **Максимальное значение** ||
|| Класс хоста | b2.medium (2 × [50%](../compute/concepts/performance-levels.md) vCPU Intel Cascade Lake, 4 ГБ RAM) | m4a-c224-m1792 (224 vCPU AMD Zen 4, 1792 ГБ RAM) ||
|| Количество хостов ClickHouse® в нешардированном кластере при использовании хранилища на сетевых HDD- или SSD-дисках либо при использовании сверхбыстрого сетевого хранилища с тремя репликами (SSD) | 1 | 7 ||
|| Количество хостов ClickHouse® в нешардированном кластере при использовании хранилища на нереплицируемых SSD-дисках | 3 | 7 ||
|| Количество хостов ClickHouse® в нешардированном кластере при использовании хранилища на локальных SSD-дисках | 2 | 7 ||
|| Количество шардов в шардированном кластере | 1 | 100 ||
|| Количество хостов в шарде при использовании хранилища на сетевых HDD- или SSD-дисках либо при использовании сверхбыстрого сетевого хранилища с тремя репликами (SSD) | 1 | 7 ||
|| Количество хостов в шарде при использовании хранилища на нереплицируемых SSD-дисках | 3 | 7 ||
|| Количество хостов в шарде при использовании хранилища на локальных SSD-дисках | 2 | 7 ||
|| Общее количество хостов в одном кластере | 1 | 355 (50 шардов × 7 хостов + 5 хостов ClickHouse® Keeper) ||
|| Объем данных на хосте при использовании хранилища на сетевых HDD-дисках или на сетевых SSD-дисках (для платформы Intel Cascade Lake) | 10 ГБ | 4096 ГБ ||
|| Объем данных на хосте при использовании хранилища на сетевых HDD-дисках или на сетевых SSD-дисках (для платформы Intel Ice Lake) | 10 ГБ | 8192 ГБ ||
|| Объем данных на хосте при использовании хранилища на нереплицируемых SSD-дисках либо при использовании сверхбыстрого сетевого хранилища с тремя репликами (SSD) | 93 ГБ | 16 368 ГБ ||
|| Объем данных на хосте при использовании хранилища на локальных SSD-дисках (для платформы Intel Cascade Lake) | 100 ГБ | 1500 ГБ ||
|| Объем данных на хосте при использовании хранилища на локальных SSD-дисках (для платформ Intel Ice Lake и AMD Zen 4) | 368 ГБ | 5888 ГБ ||
|| Количество баз данных в одном кластере | 1 | 1000 ||
|#

#### Лимиты на максимальное количество объектов {#mch-objects-limits}

Лимиты на максимальное количество объектов в кластере имеют 2 пороговых значения:

* _Soft limit_ — при достижении этого значения в [системной таблице](https://clickhouse.com/docs/ru/operations/system-tables/system_warnings) `system.warnings` появляется предупреждение о достижении лимита.

* _Hard limit_ — при достижении этого значения создание новых объектов данного типа завершается сообщением об ошибке.

    {% note info "Примечание" %}

    Пороговое значение Hard limit работает только в версиях ClickHouse® 25.2 и выше.

    {% endnote %}

#|
|| **Вид ограничения** | **Soft limit** | **Hard limit** ||
|| Количество баз данных | 500 | 1 000 ||
|| Количество таблиц | 5 000 | 10 000 ||
|| Количество представлений | 5 000 | 10 000 ||
|| Количество внешних словарей | 500 | 1 000 ||
|#

Все ограничения реализованы на основе [серверных настроек ClickHouse®](https://clickhouse.com/docs/ru/operations/server-configuration-parameters/settings), изменить их нельзя.

## Yandex Managed Service for GitLab {#mgl}

Сервис — `managed-gitlab`, тип ресурса — `resource-manager.cloud`.

#### Квоты {#quotas}

#|
|| Вид ограничения | Значение ||
|| Количество инстансов в одном облаке 
`managed-gitlab.instances.count` | 5 ||
|| Размер диска | 500 ГБ ||
|| Количество управляемых раннеров в одном облаке
`managed-gitlab.runners.count` | 5 ||
|| Количество управляемых воркеров в одном облаке
`managed-gitlab.workers.count` | 10 ||
|#


#### Лимиты {#limits}

Вид ограничения | Минимальное значение | Максимальное значение
--- | --- | ---
Класс хоста | s2.micro (2 vCPU, 8 ГБ RAM) | s2.large (16 vCPU, 64 ГБ RAM)
Размер диска | 30 ГБ | 500 ГБ


## Yandex MPP Analytics for PostgreSQL {#mgp}

Сервис — `mdb`, тип ресурса — `resource-manager.cloud`.

#### Квоты {#quotas}

#|
|| Вид ограничения | Значение ||
|| Количество кластеров в одном облаке 
`mdb.clusters.count` | 16 ||
|| Суммарное количество ядер процессора для всех хостов баз данных в одном облаке 
`mdb.cpu.count` | 64 ||
|| Суммарный объем виртуальной памяти для всех хостов баз данных в одном облаке 
`mdb.memory.size` | 512 ГБ ||
|| Суммарный объем хранилищ для всех кластеров в одном облаке 
`mdb.ssd.size` | 4 096 ГБ ||
|| Количество GPU 
`mdb.gpu.count` | 0 ||
|#


#### Лимиты {#limits}

| Вид ограничения                                                                                               | Минимальное значение                             | Максимальное значение                            |
|:--------------------------------------------------------------------------------------------------------------|:-------------------------------------------------|:-------------------------------------------------|
| Класс хоста                                                                                                   | s2.medium (8 vCPU Intel Cascade Lake, 32 ГБ RAM) | m4a-c224-m1792 (224 vCPU AMD Zen 4, 1792 ГБ RAM) |
| Количество хостов-мастеров в кластере                                                                         | 2                                                | 2                                                |
| Количество хостов-сегментов в кластере                                                                        | 2                                                | 32                                               |
| Количество сегментов на хост                                                                                  | 1                                                | 16                                               |
| Объем данных на хосте при использовании хранилища на сетевых HDD-дисках                                       | 10 ГБ                                            | 2048 ГБ                                          |
| Объем данных на хосте при использовании хранилища на сетевых SSD-дисках                                       | 10 ГБ                                            | 8192 ГБ                                          |
| Объем данных на хосте при использовании хранилища на нереплицируемых SSD-дисках либо при использовании сверхбыстрого сетевого хранилища с тремя репликами (SSD) | 93 ГБ                                            | 8184 ГБ                                          |
| Объем данных на хосте при использовании хранилища на локальных SSD-дисках (для платформы Intel Cascade Lake)  | 100 ГБ                                           | 1500 ГБ                                          |
| Объем данных на хосте при использовании хранилища на локальных SSD-дисках (для платформ Intel Ice Lake и AMD Zen 4)      | 368 ГБ                          | 5888 ГБ                           |


## Yandex Managed Service for Kubernetes {#managed-k8s}

Сервис — `managed-kubernetes`, тип ресурса — `resource-manager.cloud`.

#### Квоты {#managed-k8s-quotas}

#|
|| **Вид ограничения** | **Значение** ||
|| Суммарное количество vCPU для всех мастеров в одном облаке
`managed-kubernetes.masterCores.count` | 60 ||
|| Суммарный объем RAM для всех мастеров в одном облаке
`managed-kubernetes.masterMemory.size` | 240 ГБ ||
|| Суммарное количество vCPU для всех узлов в одном облаке
`managed-kubernetes.cores.count` | 240 ||
|| Суммарный объем RAM для всех узлов в одном облаке
`managed-kubernetes.memory.size` | 960 ГБ ||
|| Суммарный объем дисков для всех узлов в одном облаке
`managed-kubernetes.disk.size` | 30 000 ГБ ||
|| Максимальное количество кластеров Kubernetes в одном облаке
`managed-kubernetes.clusters.count` | 10 ||
|| Максимальное количество групп узлов в одном облаке
`managed-kubernetes.nodeGroups.count` | 160 ||
|| Максимальное количество узлов в одном облаке
`managed-kubernetes.nodes.count` | 160 ||
|| Максимальное количество групп узлов в одном кластере Kubernetes
`managed-kubernetes.clusterNodeGroups.count` | 32 ||
|| Максимальное количество узлов в одной группе узлов
`managed-kubernetes.groupNodes.count` | 100 ||
|| Максимальное количество узлов в одном кластере Kubernetes
`managed-kubernetes.clusterNodes.count` | 200 ||
|#

#### Лимиты {#managed-k8s-limits}

#|
|| **Вид ограничения** | **Значение** ||
|| Максимальное количество диапазонов в [кластере с несколькими диапазонами IP-адресов подов](../managed-kubernetes/concepts/cluster-multi-cidr.md) | 8 ||
|| Максимальное количество [томов](../managed-kubernetes/concepts/volume.md), подключенных к одному узлу | 56 ||
|#

## Yandex Managed Service for MySQL® {#mmy}

Сервис — `mdb`, тип ресурса — `resource-manager.cloud`.

#### Квоты {#mmy-quotas}

#|
|| Вид ограничения | Значение ||
|| Количество кластеров в одном облаке 
`mdb.clusters.count` | 16 ||
|| Суммарное количество ядер процессора для всех хостов баз данных в одном облаке 
`mdb.cpu.count` | 64 ||
|| Суммарный объем виртуальной памяти для всех хостов баз данных в одном облаке 
`mdb.memory.size` | 512 ГБ ||
|| Суммарный объем хранилищ для всех кластеров в одном облаке 
`mdb.ssd.size` | 4 096 ГБ ||
|| Количество GPU 
`mdb.gpu.count` | 0 ||
|#

#### Лимиты {#mmy-limits}

| Вид ограничения                                                                                                               | Минимальное значение                                                                               | Максимальное значение                                |
|:------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------|:-----------------------------------------------------|
| Класс хоста                                                                                                                   | b2.medium (2 × [50%](../compute/concepts/performance-levels.md) vCPU Intel Cascade Lake, 4 ГБ RAM) | m4a-c224-m1792 (224 vCPU AMD Zen 4, 1792 ГБ RAM) |
| Количество хостов в кластере при использовании хранилища на сетевых HDD- или SSD-дисках либо при использовании сверхбыстрого сетевого хранилища с тремя репликами (SSD) | 1                                                                                                  | 7                                                    |
| Количество хостов в кластере при использовании хранилища на нереплицируемых SSD-дисках или на локальных SSD-дисках            | 3                                                                                                  | 7                                                    |
| Объем данных на хосте при использовании хранилища на сетевых SSD-дисках                                                       | 10 ГБ                                                                                              | 6 144 ГБ                                              |
| Объем данных на хосте при использовании хранилища на сетевых HDD-дисках                                                       | 10 ГБ                                                                                              | 2 048 ГБ                                              |
| Объем данных на хосте при использовании хранилища на нереплицируемых SSD-дисках либо при использовании сверхбыстрого сетевого хранилища с тремя репликами (SSD) | 93 ГБ                                                                                              | 8 184 ГБ                                              |
| Объем данных на хосте при использовании хранилища на локальных SSD-дисках (для платформы Intel Cascade Lake) | 100 ГБ                                                                                             | 1 500 ГБ                                              |
| Объем данных на хосте при использовании хранилища на локальных SSD-дисках (для платформ Intel Ice Lake и AMD Zen 4)                      | 368 ГБ                                                                            | 5888 ГБ                               |

## Yandex Managed Service for OpenSearch {#mos}

Сервис — `mdb`, тип ресурса — `resource-manager.cloud`.

#### Квоты {#quotas}

#|
|| Вид ограничения | Значение ||
|| Количество кластеров в одном облаке 
`mdb.clusters.count` | 16 ||
|| Суммарное количество ядер процессора для всех хостов в одном облаке 
`mdb.cpu.count` | 64 ||
|| Суммарный объем виртуальной памяти для всех хостов в одном облаке 
`mdb.memory.size` | 512 ГБ ||
|| Суммарный объем хранилищ для всех кластеров в одном облаке 
`mdb.ssd.size` | 4 096 ГБ ||
|| Количество GPU 
`mdb.gpu.count` | 0 ||
|#

#### Лимиты {#limits}

| Вид ограничения                                                                                                                                                                         | Минимальное значение                                      | Максимальное значение                                       |
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------|:------------------------------------------------------------|
| Класс хоста                                                                                                                                                                             | b2.medium (2 vCPU Intel Cascade Lake, 4 ГБ RAM, 50% vCPU) | m4a-c224-m1792 (224 vCPU AMD Zen 4, 1792 ГБ RAM, 100% vCPU) |
| Количество групп хостов типа `OPENSEARCH`                                                                                                                                               | 1                                                         | 10                                                          |
| Количество хостов в группе типа `OPENSEARCH` при использовании хранилища на сетевых HDD- или SSD-дисках либо при использовании сверхбыстрого сетевого хранилища с тремя репликами (SSD) | 1                                                         | 10                                                          |
| Количество хостов в группе типа `OPENSEARCH` при использовании хранилища на нереплицируемых SSD-дисках или на локальных SSD-дисках                                                      | 3                                                         | 10                                                          |
| Количество групп хостов типа `DASHBOARDS`                                                                                                                                               | 1                                                         | 1                                                           |
| Количество хостов в группе типа `DASHBOARDS`                                                                                                                                            | 1                                                         | 2                                                           |
| Объем данных на хосте при использовании хранилища на сетевых HDD-дисках или на сетевых SSD-дисках                                                                                       | 16 ГБ                                                     | 4096 ГБ                                                     |
| Объем данных на хосте при использовании хранилища на нереплицируемых SSD-дисках либо при использовании сверхбыстрого сетевого хранилища с тремя репликами (SSD)              | 93 ГБ                                                     | 8184 ГБ                                                     |
| Объем данных на хосте при использовании хранилища на локальных SSD-дисках (для платформы Intel Cascade Lake)                                                                            | 100 ГБ                                                    | 1500 ГБ                                                     |
| Объем данных на хосте при использовании хранилища на локальных SSD-дисках (для платформ Intel Ice Lake и AMD Zen 4)                                                                                | 368 ГБ                                   | 5888 ГБ                                      |

## Yandex Managed Service for PostgreSQL {#mpg}

Сервис — `mdb`, тип ресурса — `resource-manager.cloud`.

#### Квоты {#mpg-quotas}

#|
|| Вид ограничения | Значение ||
|| Количество кластеров в одном облаке 
`mdb.clusters.count` | 16 ||
|| Суммарное количество ядер процессора для всех хостов баз данных в одном облаке 
`mdb.cpu.count` | 64 ||
|| Суммарный объем виртуальной памяти для всех хостов баз данных в одном облаке 
`mdb.memory.size` | 512 ГБ ||
|| Суммарный объем хранилищ для всех кластеров в одном облаке 
`mdb.ssd.size` | 4 096 ГБ ||
|| Количество GPU 
`mdb.gpu.count` | 0 ||
|#

#### Лимиты {#mpg-limits}

| Вид ограничения                                                                                                               | Минимальное значение                                                                            | Максимальное значение                            |
|:------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------|:-------------------------------------------------|
| Класс хоста                                                                                                                   | b2.medium (2 × [50%](../compute/concepts/performance-levels.md) vCPU Intel Cascade Lake, 4 ГБ RAM) | m4a-c224-m1792 (224 vCPU AMD Zen 4, 1792 ГБ RAM) |
| Количество хостов в кластере при использовании хранилища на сетевых HDD- или SSD-дисках либо при использовании сверхбыстрого сетевого хранилища с тремя репликами (SSD) | 1                                                                                               | 16                                               |
| Количество хостов в кластере при использовании хранилища на нереплицируемых SSD-дисках или на локальных SSD-дисках            | 3                                                                                               | 16                                               |
| Объем данных на хосте при использовании хранилища на сетевых SSD-дисках                     | 10 ГБ                                                                                           | 8192 ГБ                                          |
| Объем данных на хосте при использовании хранилища на сетевых HDD-дисках  (для платформы Intel Ice Lake)                                       | 10 ГБ                                                                                           | 2048 ГБ                                          |
| Объем данных на хосте при использовании хранилища на нереплицируемых SSD-дисках либо при использовании сверхбыстрого сетевого хранилища с тремя репликами (SSD) (для платформы AMD Zen 4) | 93 ГБ                                                                                           | 16368 ГБ                                         |
| Объем данных на хосте при использовании хранилища на локальных SSD-дисках (для платформы Intel Cascade Lake) | 100 ГБ                                                                                          | 1500 ГБ                                          |
| Объем данных на хосте при использовании хранилища на локальных SSD-дисках (для платформ Intel Ice Lake и AMD Zen 4)                      | 368 ГБ                                                                         | 5888 ГБ                           |
| Количество подключений на пользователя                                                                                        | 1                                                                                               | 15985                                            |
| Количество баз данных в одном кластере                                                                                        | 1                                                                                               | 1000                                             |

## Yandex Managed Service for Trino {#mtr}

Сервис — `managed-trino`, тип ресурса — `resource-manager.cloud`.

#### Квоты {#quotas}

#|
|| Вид ограничения | Значение ||
|| Количество кластеров в одном облаке
`managed-trino.clusters.count` | 10 ||
|| Суммарное количество ядер процессора для всех компонентов кластера в одном облаке
`managed-trino.cpu.count` | 120 ||
|| Суммарный объем виртуальной памяти для всех компонентов кластера в одном облаке
`managed-trino.memory.size` | 480 ГБ ||
|#

#### Лимиты {#limits}

#|
|| Вид ограничения | Минимальное значение | Максимальное значение ||
|| Класс хоста | `c4-m16` (4 vCPU, 16 ГБ RAM) | `v4a-c64-m512` (64 vCPU, 512 ГБ RAM) ||
|| Количество воркеров при фиксированном масштабировании | 1 | 64 ||
|| Количество воркеров при автоматическом масштабировании | 0 | 64 ||
|#

Доступные классы хостов и их характеристики приведены в разделе [Классы хостов](../managed-trino/concepts/instance-types.md).

## Yandex Managed Service for Valkey™ {#mrd}

Сервис — `mdb`, тип ресурса — `resource-manager.cloud`.

#### Квоты {#mrd-quotas}

#|
|| **Вид ограничения** | **Значение** ||
|| Количество кластеров в одном облаке 
`mdb.clusters.count` | 16 ||
|| Суммарное количество ядер процессора для всех хостов баз данных в одном облаке 
`mdb.cpu.count` | 64 ||
|| Суммарный объем виртуальной памяти для всех хостов баз данных в одном облаке 
`mdb.memory.size` | 512 ГБ ||
|| Суммарный объем хранилищ для всех кластеров в одном облаке 
`mdb.ssd.size` | 4 096 ГБ ||
|| Количество GPU 
`mdb.gpu.count` | 0 ||
|#

#### Лимиты {#mrd-limits}

#|
|| **Вид ограничения** | **Минимальное значение** | **Максимальное значение** ||
|| Класс хоста | b2.medium (`burstable` с 4 ГБ RAM) | m4a-c224-m1792 (224 vCPU AMD Zen 4, 1792 ГБ RAM) ||
|| Количество хостов в нешардированном кластере | 1 или 3 в зависимости от [типа диска](../managed-valkey/concepts/storage.md#storage-type-selection) | 7 ||
|| Количество шардов в шардированном кластере | 1 | 10 ||
|| Количество хостов в шарде при использовании хранилища на сетевых SSD-дисках либо при использовании сверхбыстрого сетевого хранилища с тремя репликами (SSD) | 1 | 7 ||
|| Количество хостов в шарде при использовании хранилища на локальных SSD-дисках^*^ | 2 | 7 ||
|| Количество хостов в шарде при использовании хранилища на нереплицируемых SSD-дисках^*^ | 3 | 7 ||
|| Количество хостов в шардированном кластере | 1, 2 или 3 хоста в зависимости от [типа диска](../managed-valkey/concepts/storage.md#storage-type-selection) | 70 (10 шардов × 7 хостов) ||
|| Объем данных на хосте при использовании хранилища на сетевых SSD-дисках | в 2 раза больше выбранного объема RAM | 4 096 ГБ ||
|| Объем данных на хосте при использовании хранилища на нереплицируемых SSD-дисках^*^ либо при использовании сверхбыстрого сетевого хранилища с тремя репликами (SSD) | в 2 раза больше выбранного объема RAM, но не менее 93 ГБ | 8 184 ГБ ||
|| Объем данных на хосте при использовании хранилища на локальных SSD-дисках (для платформы Intel Cascade Lake) | в 2 раза больше выбранного объема RAM, но не менее 100 ГБ | 1 536 ГБ ||
|| Объем данных на хосте при использовании хранилища на локальных SSD-дисках (для платформ Intel Ice Lake и AMD Zen 4) | в 2 раза больше выбранного объема RAM, но не менее 368 ГБ | 5888 ГБ ||
|| Количество подключений к кластеру | — | 65 000 ||
|#

^*^ Эти типы дисков доступны только для определенных платформ, подробнее в разделе [Хранилище в Yandex Managed Service for Valkey™](../managed-valkey/concepts/storage.md).

## Yandex Managed Service for YDB {#ydb}

Сервис — `ydb`, тип ресурса — `resource-manager.cloud`.

#### Квоты {#ydb-quotas}

**Режим работы с выделенными инстансами**

#|
|| Вид ограничения | Значение по умолчанию ||
|| Суммарное количество ядер процессора для всех хостов баз данных в одном облаке
`ydb.dedicatedComputeCores.count` | 64 ||
|| Суммарный объем виртуальной памяти для всех хостов баз данных в одном облаке
`ydb.dedicatedComputeMemory.size` | 256 ГБ ||
|| Максимальное количество хостов в одном облаке
`ydb.dedicatedComputeNodes.count` | 8 ||
|| Максимальное количество баз данных в одном облаке
`ydb.dedicatedDatabases.count` | 4 ||
|| Максимальное количество групп хранения в одном облаке
`ydb.dedicatedStorageGroups.count` | 8 ||
|#

**Бессерверный режим работы**

#|
|| Вид ограничения | Значение по умолчанию ||
|| Максимальное количество баз данных
`ydb.serverlessDatabases.count` | 10 ||
|| Максимальное количество запросов в бессерверном режиме в секунду в одном облаке
`ydb.serverlessRequestUnitsPerSecond.count` | 1 000 RU ||
|| Максимальное количество схемных операций^*^ в день в одной бессерверной базе данных
`ydb.schemaOperationsPerDay.count` | 1 000 ||
|| Максимальное количество схемных операций^*^ в минуту в одной бессерверной базе данных
`ydb.schemaOperationsPerMinute.count` | 30 ||
|| Суммарный объем хранилища бессерверных баз данных
`ydb.serverlessStorage.size` | 300 ГБ ||
|| Количество сегментов Data Streams в бессерверной базе данных
`ydb.dataStreamShards.count` | 100 ||
|| Количество оплачиваемых единиц запроса в секунду в бессерверном режиме
`ydb.serverlessProvisionedCapacity.count` | 1 000 ||
|#

^*^ Квотируемые операции: создание, изменение и удаление схем таблиц, получение описания таблицы, получение списка таблиц, создание и удаление директорий.

## Yandex Managed Service for YTsaurus {#myt}

Сервис — `managed-ytsaurus`, тип ресурса — `resource-manager.cloud`.

#### Квоты {#quotas}

#|
|| Вид ограничения | Значение ||
|| Количество кластеров в одном облаке
`managed-ytsaurus.clusters.count` | 5 ||
|| Суммарное количество ядер процессора для всех компонентов кластера в одном облаке
`managed-ytsaurus.cores.count` | 300 ||
|| Общий объем HDD-хранилищ
`managed-ytsaurus.hdd.size` | 18 432 ГБ ||
|| Суммарный объем виртуальной памяти для всех компонентов кластера в одном облаке
`managed-ytsaurus.memory.size` | 762 ГБ ||
|| Общий объем нереплицируемых SSD-хранилищ
`managed-ytsaurus.nrdssd.size` | 5 022 ГБ ||
|| Общий объем SSD-хранилищ
`managed-ytsaurus.ssd.size` | 5 022 ГБ ||
|| Суммарное количество [GPU](../compute/concepts/gpus.md) NVIDIA® Ampere® A100 для всех компонентов кластера в одном облаке 
`managed-ytsaurus.a100-gpus.count` | 0 ||
|| Суммарное количество GPU на платформе Intel Ice Lake with T4i для всех компонентов кластера в одном облаке
`managed-ytsaurus.t4i-gpus.count` | 0 ||
|| Суммарное количество GPU NVIDIA® Tesla® V100 для всех компонентов кластера в одном облаке
`managed-ytsaurus.v100-gpus.count` | 0 ||
|#

#### Лимиты {#limits}

##### Лимиты конфигураций компонентов {#config-limits}

**Exec-ноды**

| Вид ограничения                | Минимальное значение       | Максимальное значение      |
|:-------------------------------|:---------------------------|:---------------------------|
| Количество exec-нод в кластере | 1                          | 1000                         |
| Класс exec-ноды                | c8-m32 (8 vCPU, 32 ГБ RAM) | gpu-v3-g4 (112 vCPU, 476 ГБ RAM, 4 GPU) |
| Размер HDD-хранилища | 10 ГБ | 102 400 ГБ |
| Размер SSD-хранилища | 10 ГБ | 102 400 ГБ |
| Размер нереплицируемого SSD-хранилища | 93 ГБ | 102 393 ГБ |

**Tablet-ноды**

| Вид ограничения                | Минимальное значение       | Максимальное значение      |
|:-------------------------------|:---------------------------|:---------------------------|
| Количество tablet-нод в кластере | 0 | 1000 |
| Класс tablet-ноды              | c6-m12 (6 vCPU, 12 ГБ RAM) | c32-m64 (32 vCPU, 64 ГБ RAM) |
  
**HTTP-прокси**

| Вид ограничения                | Минимальное значение       | Максимальное значение      |
|:-------------------------------|:---------------------------|:---------------------------|
| Количество HTTP-прокси | 1 | 10 |

**RPC-прокси**

| Вид ограничения                | Минимальное значение       | Максимальное значение      |
|:-------------------------------|:---------------------------|:---------------------------|
| Количество RPC-прокси | 1 | 10 |

##### Лимиты хранилищ {#storage-limits}

**HDD-хранилище**

| Вид ограничения                | Минимальное значение       | Максимальное значение      |
|:-------------------------------|:---------------------------|:---------------------------|
| Количество дисков | 3 | 600 |
| Размер диска | 10 ГБ | 102 400 ГБ |

**SSD-хранилище**
  
| Вид ограничения                | Минимальное значение       | Максимальное значение      |
|:-------------------------------|:---------------------------|:---------------------------|
| Количество дисков | 3 | 600 |
| Размер диска | 10 ГБ | 102 400 ГБ |

**Нереплицируемое SSD-хранилище**

| Вид ограничения                | Минимальное значение       | Максимальное значение      |
|:-------------------------------|:---------------------------|:---------------------------|
| Количество дисков | 3 | 600 |
| Размер диска | 93 ГБ | 102 393 ГБ |

## Yandex MetaData Hub {#metadata-hub}

Сервис — `metadata-hub`, тип ресурса — `resource-manager.cloud`.

### Connection Manager {#connection-manager-quota}

#|
|| Квота | Значение ||
|| Общее количество подключений в облаке 
`connection-manager.totalConnections.count` | 1 000 ||
|#

### Schema Registry {#schema-registry-quota}

#|
|| Квота | Значение ||
|| Общее количество пространств имен в облаке 
`schema-registry.namespaces.count` | 32 ||
|| Общее количество схем в облаке 
`schema-registry.schemas.count` | 10 240 ||
|#

### Apache Hive™ Metastore {#metastore-quota}

Сервис — `managed-metastore`, тип ресурса — `resource-manager.cloud`.

#|
|| Вид ограничения | Значение ||
|| Количество кластеров в облаке
`managed-metastore.clusters.count` | 10 ||
|| Суммарное количество vCPU для всех кластеров в облаке
`managed-metastore.cpu.count` | 30 ||
|| Суммарный объем RAM для всех кластеров в облаке
`managed-metastore.memory.size` | 60 ГБ ||
|#

## Yandex Monium {#monitoring}

Сервис — `monitoring`, тип ресурса — `resource-manager.cloud`.

#### Квоты {#monitoring-quotas}

#|
|| Вид ограничения | Значение ||
|| Количество алертов в облаке
`monitoring.alerts.count` | 30 000 ||
|| Количество метрик одного сервиса в каталоге | 1 000 000 ||
|#

#### Общие лимиты {#monitoring-common-limits}
Вид ограничения | Значение
----- | -----
Количество меток для одной метрики<br/>(включая обязательные) | 16
Количество значений одной метки | 1 000

#### Лимиты API {#monitoring-api-limits}
Вид ограничения | Значение
----- | -----
Максимальное количество метрик, возвращаемое в API-запросе на выгрузку данных | 500
Максимальное количество метрик, передаваемое в API-запросе на загрузку данных | 10 000
Минимальное количество точек, возвращаемое в API-запросе на выгрузку данных | 10
Максимальное количество точек, возвращаемое в API-запросе на выгрузку данных | 10 000
Минимальный интервал времени, за который возможно выгрузить метрики | 1 секунда

#### Лимиты алертинга {#monitoring-alerting-limits}
Вид ограничения | Значение
----- | -----
Количество метрик для одного алерта | 1 000
Количество SMS на один номер в сутки | 100

## Yandex Network Load Balancer {#load-balancer}

Сервис — `ylb`, тип ресурса — `resource-manager.cloud`.

#### Квоты {#load-balancer-quotas}

#|
|| Вид ограничения | Значение ||
|| Количество балансировщиков в одном облаке
`ylb.networkLoadBalancers.count` | 2 ||
|| Количество целевых групп в одном облаке
`ylb.targetGroups.count` | 100 ||
|#

#### Лимиты {#load-balancer-limits}

Вид ограничения | Значение
----- | -----
Количество ресурсов в целевой группе | 254
Количество портов обработчика | 10
Количество проверок состояния на подключенную целевую группу | 1
Протокол проверок состояния | TCP, HTTP

#### Прочие ограничения {#load-balancer-other-restrictions}

В одной целевой группе могут находиться целевые ресурсы только из одной облачной сети. 

В пределах одной [зоны доступности](../overview/concepts/geo-scope.md) в целевую группу могут входить ресурсы, подключенные к одной подсети.

Ресурс не будет доступен напрямую по целевому порту, если добавить его в целевую группу внутреннего балансировщика.

Можно создать балансировщик без обработчика.

Проверки состояния передаются из диапазона адресов `198.18.235.0/24` и `198.18.248.0/24`.

При подключении ресурсов к балансировщику учитывайте [лимит](../vpc/concepts/limits.md#vpc-limits) на максимальное количество одновременно установленных TCP/UDP-соединений для одной виртуальной машины.

## Yandex Object Storage {#storage}

Сервис — `storage`, тип ресурса — `resource-manager.cloud`.

#### Квоты {#storage-quotas}

#|
|| Вид ограничения | Значение ||
|| Объем хранилища в одном облаке 
`storage.volume.size` | 1 024 ГБ ||
|| Количество бакетов в одном облаке 
`storage.buckets.count` | 25 ||
|#


#### Лимиты {#storage-limits}

Вид ограничения | Значение
--- | ---
Максимальный размер объекта | 5 ТБ
Общий размер заголовков для 1 запроса к HTTP API | 8 КБ
Размер пользовательских метаданных объекта | 2 КБ
Максимальное количество правил для [условной переадресации запросов](../storage/operations/hosting/setup.md#redirects-on-conditions) для сайта | 50
Максимальный размер данных для загрузки за 1 запрос | 5 ГБ
Минимальный размер части данных для составной загрузки, кроме последнего | 5 МБ
Максимальное количество частей в составной загрузке | 10 000
Максимальный размер политики доступа к бакету | 20 КБ

## Yandex Resource Manager {#resource-manager}

Сервис — `resource-manager`, тип ресурса — `organization-manager.organization`.

#### Квоты {#resmgr-quotas}


#|
|| Вид ограничения | Значение ||
|| Максимальное количество облаков в организации 
`resource-manager.clouds.count` | 5 ||
|| Максимальное количество каталогов в облаке 
`resource-manager.folders.count` | 50 ||
|#




#### Лимиты {#resmgr-limits}

Лимиты для сервиса Resource Manager не определены.

## Yandex Serverless Containers {#serverless-containers}

Сервис — `serverless-containers`, тип ресурса — `resource-manager.cloud`.

#### Квоты {#serverless-containers-quotas}

#|
|| Вид ограничения | Значение ||
|| Количество контейнеров в облаке 
`serverless.containers.count` | 10 ||
|| Количество [триггеров](../serverless-containers/concepts/trigger/index.md) в одном облаке^1^ 
`serverless.triggers.count` | 100 ||
|| Суммарный объем Docker-образов, которые используются в активных ревизиях контейнеров 
`serverless.containers.size` | 20 ГБ ||
|| Количество экземпляров контейнеров в каждой зоне доступности 
`serverless.containersInstances.count` | 10 ||
|| Количество одновременных запросов к контейнерам в каждой зоне доступности 
`serverless.containersRequest.count` | 10 ||
|| Суммарный объем RAM для всех запущенных экземпляров контейнеров в каждой зоне доступности 
`serverless.containersMemory.size` | 20 ГБ ||
|| Суммарное количество CPU всех запущенных экземпляров контейнеров в каждой зоне доступности 
`serverless.containersCpu.count` | 10 ||
|| Количество [подготовленных экземпляров](../serverless-containers/concepts/container.md#provisioned-instances) контейнеров в одном облаке 
`serverless.containersWorkersProvisioned.count` | 2 ||
|| Количество [пользовательских сетей](../serverless-containers/concepts/networking.md#user-network) в одном облаке | 10 ||
|#

^1^ Квота `Количество триггеров в одном облаке` — общая для сервисов API Gateway, Cloud Functions и Serverless Containers. В [консоли управления](https://console.yandex.cloud/cloud?section=quotas) она отображается в списке квот сервиса Cloud Functions.

#### Лимиты {#serverless-containers-limits}

Вид ограничения | Значение
----- | -----
Максимальный объем образа контейнера | 10 ГБ
Максимальный объем RAM для одного экземпляра контейнера | 8 ГБ
Максимальный объем [эфемерного диска](../serverless-containers/concepts/mounting.md#mount-ephemeral-storage) для одного экземпляра контейнера | 10 ГБ 
Максимальный размер HTTP-запроса к контейнеру, включая HTTP-заголовки и тело запроса | 3.5 МБ
Максимальный размер HTTP-ответа контейнера, включая HTTP-заголовки и тело ответа | 3.5 МБ
Максимальный объем временных файлов | 512 МБ
Максимальное время обработки запроса контейнером до таймаута, включая начальную инициализацию при первом запуске^1^ | 1 час
Максимальный объем переменных окружения, включая их имена^2^ | 4 КБ
Максимальное количество триггеров для одной [очереди сообщений](../message-queue/concepts/queue.md) | 1
Максимальное количество приемников у триггера ^3^ | 5
Максимальный размер сообщения для триггера^4^ | 230 КБ

^1^ Таймаут больше 10 минут доступен только для [долгоживущих контейнеров](../serverless-containers/concepts/long-lived-containers.md).
^2^ Секреты Lockbox передаются через переменные окружения и также учитываются в этом лимите.
^3^ Лимит `Максимальное количество приемников у триггера` — общий для сервисов API Gateway, Cloud Functions и Serverless Containers.
^4^ В сообщение может быть добавлена служебная метаинформация — в таком случае максимальный размер сообщения уменьшится.

## Yandex SmartCaptcha {#captcha}

Сервис — `smartcaptcha`, тип ресурса — `resource-manager.cloud`.

#### Квоты {#quotas}

#|
|| Вид ограничения | Значение ||
|| Максимальное количество капч на облако 
`smart-captcha.captchas.count` | 10 ||
|| Максимальное количество [вариантов заданий](../smartcaptcha/concepts/captcha-variants.md) на облако | 32 ||
|| Максимальное количество [правил показа](../smartcaptcha/concepts/captcha-variants.md#captcha-view-rules) на облако | 250 ||
|#


#### Лимиты {#limits}

Лимиты для сервиса SmartCaptcha не определены.

## Yandex Smart Web Security {#sws}

Сервис — `smartwebsecurity`, тип ресурса — `resource-manager.cloud`.

#### Квоты {#quotas}

#|
|| Вид ограничения | Значение по умолчанию ||
|| Количество [профилей безопасности](../smartwebsecurity/concepts/profiles.md)
`smart-web-security.securityProfiles.count` | 20 ||
|| Количество [профилей ARL](../smartwebsecurity/concepts/arl.md)
`smart-web-security.advancedRateLimiterProfiles.count` | 15 ||
|| Количество [профилей WAF](../smartwebsecurity/concepts/waf.md)
`smart-web-security.wafProfiles.count` | 20 ||
|| Количество [профилей SolidWall WAF](../smartwebsecurity/concepts/solidwall-waf.md#resources)
`smart-web-security.solidWafProfiles.count` | 1 ||
|| Суммарное количество [правил профилей безопасности](../smartwebsecurity/concepts/rules.md)
`smart-web-security.securityProfileRules.count` | 250 ||
|| Суммарное количество [правил-исключений WAF](../smartwebsecurity/concepts/waf.md#exclusion-rules)
`smart-web-security.wafProfileExclusionRules.count` | 250 ||
|| Суммарное количество [правил в профилях ARL](../smartwebsecurity/concepts/rules.md#arl-rules)
`smart-web-security.advancedRateLimiterProfileRules.count` | 250 ||
|| Суммарное количество [условий](../smartwebsecurity/concepts/conditions.md) для сопоставления IP-адресов
`smart-web-security.ipMatchers.count` | 2 500 ||
|| Количество [списков IP-адресов](../smartwebsecurity/concepts/lists.md#user-rules)
`smart-web-security.ipMatchLists.count` | 20 ||
|| Количество [списков ASN](../smartwebsecurity/concepts/lists.md#user-rules)
`smart-web-security.asnMatchLists.count` | 20 ||
|| Количество [строковых списков](../smartwebsecurity/concepts/lists.md#user-rules)
`smart-web-security.strMatchLists.count` | 20 ||
|| Количество [списков регулярных выражений](../smartwebsecurity/concepts/lists.md#user-rules)
`smart-web-security.regExpMatchLists.count` | 2 ||
|| Количество уникальных [списков IP-адресов](../smartwebsecurity/concepts/lists.md#user-rules) в одном профиле
`smart-web-security.uniqueIPMatchListsPerProfile.count` | 40 ||
|| Суммарное количество [списков IP-адресов](../smartwebsecurity/concepts/lists.md#user-rules) в одном профиле (с учетом повторений)
`smart-web-security.ipMatchListsPerProfile.count` | 100 ||
|| Количество уникальных [списков ASN](../smartwebsecurity/concepts/lists.md#user-rules) в одном профиле
`smart-web-security.uniqueAsnMatchListsPerProfile.count` | 40 ||
|| Суммарное количество [списков ASN](../smartwebsecurity/concepts/lists.md#user-rules) в одном профиле (с учетом повторений)
`smart-web-security.asnMatchListsPerProfile.count` | 100 ||
|| Количество уникальных [строковых списков](../smartwebsecurity/concepts/lists.md#user-rules) в одном профиле
`smart-web-security.uniqueStrMatchListsPerProfile.count` | 40 ||
|| Суммарное количество [строковых списков](../smartwebsecurity/concepts/lists.md#user-rules) в одном профиле (с учетом повторений)
`smart-web-security.strMatchListsPerProfile.count` | 100 ||
|| Количество уникальных [списков регулярных выражений](../smartwebsecurity/concepts/lists.md#user-rules) в одном профиле
`smart-web-security.uniqueRegExpMatchListsPerProfile.count` | 10 ||
|| Суммарное количество [списков регулярных выражений](../smartwebsecurity/concepts/lists.md#user-rules) в одном профиле (с учетом повторений)
`smart-web-security.regExpMatchListsPerProfile.count` | 10 ||
|| Количество [элементов](../smartwebsecurity/concepts/lists.md#list-item-types) в списке IP-адресов
`smart-web-security.ipMatchListItems.count` | 10 000 ||
|| Количество [элементов](../smartwebsecurity/concepts/lists.md#list-item-types) в списке ASN
`smart-web-security.asnMatchListItems.count` | 200 ||
|| Количество [элементов](../smartwebsecurity/concepts/lists.md#list-item-types) в строковом списке
`smart-web-security.strMatchListItems.count` | 100 ||
|| Количество [элементов](../smartwebsecurity/concepts/lists.md#list-item-types) в списке регулярных выражений
`smart-web-security.regExpMatchListItems.count` | 10 ||
|| Суммарное количество [прокси-серверов](../smartwebsecurity/concepts/domain-protect.md#proxy)
`smart-web-security.loadBalancers.count` | 8 ||
|| Суммарное количество [доменов](../smartwebsecurity/concepts/domain-protect.md#domain) на всех [прокси-серверах](../smartwebsecurity/concepts/domain-protect.md#proxy)
`smart-web-security.loadBalancerDomains.count` | 60 ||
|| Количество [доменов](../smartwebsecurity/concepts/domain-protect.md#domain) на одном [прокси-сервере](../smartwebsecurity/concepts/domain-protect.md#proxy)
`smart-web-security.loadBalancerDomainsPerBalancer.count` | 30 ||
|| Суммарное количество [шаблонов ответа](../smartwebsecurity/concepts/response-templates.md)
`smart-web-security.customPages.count` | 20 ||
|#

#### Лимиты {#limits}

**Вид ограничения** | **Значение**
----- | -----
Количество условий `HTTP header` в одном правиле | 20
Количество условий `Query Match` в одном правиле | 20
Количество IP-адресов, префиксов или диапазонов адресов в одном условии | 10 000
Количество условий `HTTP method` в одном правиле | 20
Количество условий `Host` в одном правиле | 20
Длина строки регулярного выражения | 255 символов
Количество запросов в секунду (RPS) суммарно на все [виртуальные хосты](../application-load-balancer/concepts/http-router.md#virtual-host)<br/> балансировщика, подключенные к одному профилю безопасности^1^ | 20 000
Максимальное количество доменов на одном прокси-сервере | 50
Количество IP-адресов целевых ресурсов для одного домена | 20
Количество элементов в списке IP-адресов | 100 000
Количество элементов в списке ASN | 2 000
Количество элементов в строковом списке | 2 000
Количество элементов в списке регулярных выражений | 100

^1^ Если вы ожидаете большее количество запросов в секунду, обратитесь к вашему аккаунт-менеджеру Yandex Cloud.

#### Лимиты SolidWall WAF {#solidwall-waf-limits}

#|
|| **Лимит** | **Значение** ||
|| Запросы с одного IP-адреса на профиль SolidWall WAF | 1 000 запросов в секунду ||
|| Запросы на виртуальный хост или маршрут на профиль SolidWall WAF | 20 000 запросов в секунду ||
|| Размер анализируемого тела запроса или ответа | 64 КБ ||
|| Размер загружаемого файла | 1 ГБ ||
|#

Увеличить лимиты можно через службу поддержки.

## Yandex StoreDoc {#mmg}

Сервис — `mdb`, тип ресурса — `resource-manager.cloud`.

#### Квоты {#mmg-quotas}

#|
|| Вид ограничения | Значение ||
|| Количество кластеров в одном облаке 
`mdb.clusters.count` | 16 ||
|| Суммарное количество ядер процессора для всех хостов баз данных в одном облаке 
`mdb.cpu.count` | 64 ||
|| Суммарный объем виртуальной памяти для всех хостов баз данных в одном облаке 
`mdb.memory.size` | 512 ГБ ||
|| Суммарный объем хранилищ для всех кластеров в одном облаке 
`mdb.ssd.size` | 4 096 ГБ ||
|| Количество GPU 
`mdb.gpu.count` | 0 ||
|#

#### Лимиты {#mmg-limits}

| Вид ограничения                                                                                                  | Минимальное значение                                                                             | Максимальное значение                            |
|:-----------------------------------------------------------------------------------------------------------------|:-------------------------------------------------------------------------------------------------|:-------------------------------------------------|
| Класс хоста                                                                                                      | b2.medium (2 × [50%](../compute/concepts/performance-levels.md) vCPU Intel Cascade Lake, 4 ГБ RAM) | m4a-c224-m1792 (224 vCPU AMD Zen 4, 1792 ГБ RAM) |
| Количество шардов в кластере                                                                                     | 1                                                                                          | 10                                               |
| Количество хостов в шарде при использовании хранилища на сетевых HDD- или SSD-дисках либо при использовании сверхбыстрого сетевого хранилища с тремя репликами (SSD) | 1                                                                                          | 7                                                |
| Количество хостов в шарде при использовании хранилища на нереплицируемых SSD-дисках или на локальных SSD-дисках^*^  | 3                                                                                          | 7                                                |
| Количество хостов в одном кластере                                                                               | 1 или 3 хоста в зависимости от [типа диска](../storedoc/concepts/storage.md#storage-type-selection), кластер [создается](../storedoc/operations/cluster-create.md) нешардированным | 70 (10 шардов × 7 хостов)                        |
| Объем данных на хосте при использовании хранилища на сетевых HDD-дисках или на сетевых SSD-дисках                | 10 ГБ                                                                                      | 2048 ГБ                                        |
| Объем данных на хосте при использовании хранилища на нереплицируемых SSD-дисках либо при использовании сверхбыстрого сетевого хранилища с тремя репликами (SSD) | 93 ГБ                                                                                      | 2232 ГБ                                        |
| Объем данных на хосте при использовании хранилища на локальных SSD-дисках (для платформы Intel Cascade Lake)                            | 100 ГБ                                                                                     | 1500 ГБ                                        |
| Объем данных на хосте при использовании хранилища на локальных SSD-дисках (для платформ Intel Ice Lake и AMD Zen 4) | 368 ГБ                                                                                     | 5888 ГБ                                        |
| Количество баз данных в одном кластере                                                                           | 1                                                                                          | 1000                                           |

^*^ Этот тип дисков доступен только для определенных платформ, подробнее читайте в разделе [Хранилище в Yandex StoreDoc](../storedoc/concepts/storage.md).

Максимальное доступное количество одновременных подключений к отдельному хосту кластера Yandex StoreDoc зависит от объема оперативной памяти этого хоста:

| Объем оперативной памяти | Максимальное количество подключений |
| ------------------------:| -----------------------------------:|
| 2 ГБ | 2048 |
| 4 ГБ | 4096 |
| 8 ГБ | 8192 |
| 16 ГБ и выше | 16 384 |

## Yandex Virtual Private Cloud {#vpc}

Сервис — `vpc`, тип ресурса — `resource-manager.cloud`.

#### Квоты {#vpc-quotas}

#|
|| Вид ограничения | Значение ||
|| Количество облачных сетей в одном облаке
`vpc.networks.count` | 2 ||
|| Количество подсетей в одном облаке
`vpc.subnets.count` | 12 ||
|| Количество всех публичных IP-адресов в одном облаке
`vpc.externalAddresses.count` | 8 ||
|| Количество статических публичных IP-адресов в одном облаке^1^
`vpc.externalStaticAddresses.count` | 2 ||
|| Количество таблиц маршрутизации в одном облаке
`vpc.routeTables.count` | 8 ||
|| Количество статических маршрутов в одном облаке
`vpc.staticRoutes.count` | 256 ||
|| Максимальное количество групп безопасности
`vpc.securityGroups.count` | 10 ||
|| Максимальное количество групп безопасности на один интерфейс | 5 ||
|| Максимальное количество сервисных подключений в одном облаке 
`vpc.privateEndpoints.count` | 2 ||
|#

^1^ Квота `vpc.externalAddresses.count` ограничивает количество внешних IP-адресов, включая зарезервированные. Значение квоты `vpc.externalStaticAddresses.count` не может превышать значение квоты `vpc.externalAddresses.count`.

#### Лимиты {#vpc-limits}
Вид ограничения | Значение
----- | -----
Минимальный размер CIDR для подсети | /28
Максимальный размер CIDR для подсети | /16
Максимальное количество соединений с ВМ при использовании пользовательских групп безопасности^1^ ^2^ | 350 000
Поддерживаемые протоколы сетевого и транспортного уровней | IP, ICMP, TCP, UDP, GRE, ESP, AH
Максимальное количество правил в одной группе безопасности | 50
Максимальное количество CIDR в одном правиле | 50
Длина списка адресов DNS-серверов | 100 символов
Максимальное количество DNS-запросов к серверу DNS (второй адрес [в подсети](../vpc/concepts/network.md#subnet)) | 1000 запросов в секунду
Максимальное количество NAT-шлюзов | 20
Максимальная нагрузка на одно сервисное подключение^3^ | 10 Гбит/с

^1^ Учитываются все соединения протоколов TCP и UDP, которые открыты и полуоткрыты в течение 180 секунд. Если за это время в соединении не было данных или keep-alive пакетов, то оно принудительно закрывается.
^2^ В старой сетевой схеме ограничение составляло 50 000 соединений.
^3^ При превышении установленных лимитов платформа вправе ограничить работу сервисного подключения. При необходимости использовать сервисные подключения выше указанного лимита, обращайтесь в [техническую поддержку](../support/overview.md).

#### Фильтрация исходящего трафика {#vpc-egress-traffic-filter}

Yandex Cloud автоматически блокирует трафик, который отправляется с публичных IP-адресов Virtual Private Cloud на TCP-порт 25 любых серверов в интернете и виртуальных машин Yandex Compute Cloud. Исключение — трафик, отправляемый на почтовые серверы Яндекс Почты. Он разрешен и не блокируется.

Для отправки электронной почты рекомендуем использовать [Yandex Cloud Postbox](../postbox/index.md). При возникновении трудностей обратитесь в [техническую поддержку](../support/overview.md).