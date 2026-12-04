[Документация Yandex Cloud](../index.md) > Yandex Cloud Postbox > Cloud Postbox

# Yandex Cloud Postbox

Yandex Cloud Postbox — сервис отправки почтовых сообщений.

Cloud Postbox позволяет не тратить бюджет и время на управление сервером, настройку сети и мониторинг репутации IP-адресов. Сервис предоставляет: <ul><li>Готовую инфраструктуру, которой Яндекс пользуется для своих задач.</li> <li>Мониторинг отправки и доставки писем в <a href="metrics.md">Monium Metrics</a> и запись логов в <a href="../logging/migration-to-monium.md">Yandex Cloud Logging</a>.</li> <li>Соответствие требованиям международных и национальных стандартов.</li> <li>Упрощенную интеграцию с другими сервисами Yandex Cloud и вашими приложениями.</li></ul>

Для сервиса действует <a href="https://yandex.ru/legal/cloud_sla">соглашение об уровне обслуживания</a>.

Уровень обслуживания сервиса определен в документе <a href="https://yandex.ru/legal/cloud_sla_postbox/ru/">Уровень обслуживания Yandex Cloud Postbox</a>.

# Yandex Cloud Postbox

 - [Начало работы](quickstart.md)

## Пошаговые инструкции

 - [Все инструкции](operations/index.md)

 - [Создание адреса](operations/create-address.md)

 - [Проверка владения доменом](operations/check-domain.md)

 - [Настройка DMARC-политики](operations/setup-dmarc.md)

### Отправка письма

 - [Отправить письмо](operations/send-email.md)

 - [Отправить тестовое письмо](operations/send-test-email.md)

 - [Шаблонизация письма](operations/send-templated-email.md)

 - [Массовая отправка писем](operations/send-bulk-email.md)

 - [Создание конфигурации](operations/create-configuration.md)

 - [Привязка конфигурации к адресу](operations/bind-configuration.md)

 - [Управление пользовательским стоп-листом](operations/manage-suppression-list.md)

 - [Управление выделенными IP-адресами](operations/manage-dedicated-ip.md)

 - [Ограничение списка отправителей](operations/restrict-senders.md)

 - [Запись логов](operations/logs-write.md)

 - [Просмотр информации об отправленных письмах](operations/messages.md)

## Концепции

 - [Обзор](concepts/index.md)

 - [DNS-записи](concepts/dns-records.md)

 - [Конфигурации](concepts/configuration.md)

 - [Стоп-листы](concepts/suppression-list.md)

 - [Выделенные IP-адреса](concepts/dedicated-ip.md)

 - [Уведомления об операциях с письмами](concepts/notification.md)

 - [Симулятор доставки писем](concepts/mail-simulator.md)

 - [Отслеживание открытия писем](concepts/mail-opened.md)

 - [Отслеживание переходов по ссылкам в письмах](concepts/click-tracking.md)

 - [Механизм отписки от рассылок](concepts/unsubscribe.md)

 - [Термины и определения](concepts/glossary.md)

 - [Статистика](concepts/statistics.md)

 - [Ограничения на вложения в письмах](concepts/restrictions.md)

 - [Квоты и лимиты](concepts/limits.md)

## Практические руководства

 - [Все практические руководства](tutorials/index.md)

 - [Передача событий Yandex Cloud Postbox в Yandex Data Streams и их анализ с помощью Yandex DataLens](tutorials/events-from-postbox-to-yds.md)

 - [Создание адреса Yandex Cloud Postbox и проверка владения доменом с помощью Terraform](tutorials/domain-identity-creating.md)

 - [Интеграция Yandex Cloud Postbox с внешними системами через вебхуки](tutorials/postbox-webhook.md)

### Отправка писем с помощью AWS SDK

 - [.NET Core](tutorials/send-emails-aws-sdk-csharp.md)

 - [Go](tutorials/send-emails-aws-sdk-go.md)

 - [JavaScript](tutorials/send-emails-aws-sdk-js.md)

 - [Python](tutorials/send-emails-aws-sdk-python.md)

### Интеграция с почтовыми серверами

 - [Postfix](tutorials/postfix-integration.md)

## Инструменты

 - [AWS CLI](tools/aws-cli.md)

 - [Управление доступом](security/index.md)

 - [Правила тарификации](pricing.md)

## Справочник API

 - [Аутентификация в API](api-ref/authentication.md)

 - [Как пользоваться API](aws-compatible-api/index.md)

 - [Подписывание запросов](aws-compatible-api/signing-requests.md)

### REST

 - [Все методы](aws-compatible-api/api-ref/index.md)

 - [Отправка писем](aws-compatible-api/api-ref/send-email.md)

 - [Массовая отправка писем](aws-compatible-api/api-ref/send-bulk-email.md)

#### Адреса

 - [Метод ListDomainIdentities](aws-compatible-api/api-ref/list-domain-identities.md)

 - [Метод GetDomainIdentity](aws-compatible-api/api-ref/get-domain-identity.md)

 - [Метод CreateDomainIdentity](aws-compatible-api/api-ref/create-domain-identity.md)

 - [Метод PutDomainIdentityDkimAttributes](aws-compatible-api/api-ref/put-domain-identity-dkim-attributes.md)

 - [Метод PutEmailIdentityDkimSigningAttributes](aws-compatible-api/api-ref/put-email-identity-dkim-signing-attributes.md)

 - [Метод DeleteDomainIdentity](aws-compatible-api/api-ref/delete-domain-identity.md)

#### Конфигурации

 - [Метод ListConfigurationSets](aws-compatible-api/api-ref/list-configuration-sets.md)

 - [Метод GetConfigurationSet](aws-compatible-api/api-ref/get-configuration-sets.md)

 - [Метод CreateConfigurationSet](aws-compatible-api/api-ref/create-configuration-set.md)

 - [Метод PutDomainIdentityConfigurationSetAttributes](aws-compatible-api/api-ref/put-domain-identity-configuration-set-attributes.md)

 - [Метод DeleteConfigurationSet](aws-compatible-api/api-ref/delete-configuration-set.md)

 - [Метод PutConfigurationSetDeliveryOptions](aws-compatible-api/api-ref/put-configuration-set-delivery-options.md)

 - [Метод PutConfigurationSetSuppressionOptions](aws-compatible-api/api-ref/put-configuration-set-suppression-options.md)

 - [Метод PutConfigurationSetVdmOptions](aws-compatible-api/api-ref/put-configuration-set-vdm-options.md)

#### Стоп-лист

 - [Метод ListSuppressedDestinations](aws-compatible-api/api-ref/list-suppressed-destinations.md)

 - [Метод GetSuppressedDestination](aws-compatible-api/api-ref/get-suppressed-destination.md)

 - [Метод PutSuppressedDestination](aws-compatible-api/api-ref/put-suppressed-destination.md)

 - [Метод DeleteSuppressedDestination](aws-compatible-api/api-ref/delete-suppressed-destination.md)

#### Выделенные IP-адреса

 - [Метод ListDedicatedIpPools](aws-compatible-api/api-ref/list-dedicated-ip-pools.md)

 - [Метод GetDedicatedIpPool](aws-compatible-api/api-ref/get-dedicated-ip-pool.md)

 - [Метод CreateDedicatedIpPool](aws-compatible-api/api-ref/create-dedicated-ip-pool.md)

 - [Метод DeleteDedicatedIpPool](aws-compatible-api/api-ref/delete-dedicated-ip-pool.md)

 - [Метод GetDedicatedIps](aws-compatible-api/api-ref/get-dedicated-ips.md)

 - [Метод GetDedicatedIp](aws-compatible-api/api-ref/get-dedicated-ip.md)

 - [Метод PutDedicatedIpInPool](aws-compatible-api/api-ref/put-dedicated-ip-in-pool.md)

#### Подписки

 - [Метод GetConfigurationSetEventDestinations](aws-compatible-api/api-ref/get-configuration-set-event-destinations.md)

 - [Метод CreateConfigurationSetEventDestination](aws-compatible-api/api-ref/create-configuration-set-event-destinations.md)

 - [Метод UpdateConfigurationSetEventDestination](aws-compatible-api/api-ref/update-configuration-set-event-destination.md)

 - [Метод DeleteConfigurationSetEventDestination](aws-compatible-api/api-ref/delete-configuration-set-event-destination.md)

#### Метки

 - [Метод ListTagsForResource](aws-compatible-api/api-ref/list-tags-for-resource.md)

 - [Метод TagResource](aws-compatible-api/api-ref/tag-resource.md)

 - [Метод UntagResource](aws-compatible-api/api-ref/untag-resource.md)

 - [Заголовки запросов](aws-compatible-api/api-ref/request-headers.md)

### SMTP

 - [Ответы SMTP](api-ref/smtp-errors.md)

 - [Справочник метрик](metrics.md)

 - [Аудитные логи Audit Trails](at-ref.md)

 - [Публичные материалы](public-talks.md)

 - [История изменений](release-notes.md)

 - [Вопросы и ответы](qa/index.md)