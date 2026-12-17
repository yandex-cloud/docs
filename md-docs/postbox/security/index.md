[Документация Yandex Cloud](../../index.md) > [Yandex Cloud Postbox](../index.md) > Управление доступом

# Управление доступом в Yandex Cloud Postbox

Пользователь Yandex Cloud может выполнять только те операции над ресурсами, которые разрешены назначенными ему [ролями](../../iam/concepts/access-control/roles.md). Пока у пользователя нет никаких ролей, почти все операции ему запрещены.

Чтобы разрешить доступ к ресурсам сервиса Yandex Cloud Postbox, назначьте аккаунту на Яндексе, [сервисному аккаунту](../../iam/concepts/users/service-accounts.md), [федеративным](../../iam/concepts/users/accounts.md#saml-federation) или [локальным](../../iam/concepts/users/accounts.md#local) пользователям, [группе пользователей](../../organization/operations/manage-groups.md), [системной группе](../../iam/concepts/access-control/system-group.md) или [публичной группе](../../iam/concepts/access-control/public-group.md) нужные роли из приведенного ниже списка. На данный момент роль может быть назначена только на родительский ресурс (каталог или облако), роли которого наследуются вложенными ресурсами.

Подробнее о наследовании ролей читайте в разделе [Наследование прав доступа](../../resource-manager/concepts/resources-hierarchy.md#access-rights-inheritance) документации сервиса Resource Manager.

С помощью [политики авторизации](../../iam/concepts/access-control/access-policies.md#postbox-identities-restrictNetworkAccess) `postbox.identities.restrictNetworkAccess` вы можете разрешить [отправку писем](../operations/send-email.md) только с определенных, заданных явно IP-адресов. Политика авторизации создается на уровне [каталога](*folders), [облака](*clouds) или [организации](*organizations) и запрещает отправку писем с любых IP-адресов, не входящих в заданный список. Подробнее читайте в разделе [Политики авторизации](../../iam/concepts/access-control/access-policies.md).

## Какие роли действуют в сервисе {#roles-list}

Для управления правами доступа в Yandex Cloud Postbox можно использовать как сервисные, так и примитивные роли.

```mermaid
---
config:
  flowchart:
    defaultRenderer: elk
---
flowchart BT
    postbox.editor --> postbox.admin
    postbox.viewer --> postbox.editor
    postbox.sender --> postbox.editor
    postbox.auditor --> postbox.viewer
    postbox.messages.reader --> postbox.admin
    postbox.statistics.reader --> postbox.admin
    postbox.suppressedDestinations.moderator --> postbox.admin
```

### Сервисные роли {#service-roles}

#### postbox.sender {#postbox-sender}

Роль `postbox.sender` позволяет отправлять письма из Yandex Cloud Postbox.

#### postbox.auditor {#postbox-auditor}

Роль `postbox.auditor` позволяет просматривать информацию об адресах Yandex Cloud Postbox.

Пользователи с этой ролью могут:
* просматривать информацию об [адресах](../concepts/glossary.md#address) и их [конфигурациях](../concepts/glossary.md#configuration);
* получать списки адресов и их конфигураций;
* просматривать информацию о [выделенных IP-адресах](../concepts/glossary.md#dedicated-ip) и их [пулах](../concepts/glossary.md#dedicated-ip-pool), а также получать их списки.

#### postbox.viewer {#postbox-viewer}

Роль `postbox.viewer` позволяет просматривать информацию об адресах Yandex Cloud Postbox и пользовательский стоп-лист.

Пользователи с этой ролью могут:
* просматривать информацию об [адресах](../concepts/glossary.md#address) и их [конфигурациях](../concepts/glossary.md#configuration);
* получать списки адресов и их конфигураций;
* просматривать информацию о [выделенных IP-адресах](../concepts/glossary.md#dedicated-ip) и их [пулах](../concepts/glossary.md#dedicated-ip-pool), а также получать их списки;
* просматривать [пользовательский стоп-лист](../concepts/suppression-list.md#user).

Включает разрешения, предоставляемые ролью `postbox.auditor`.

#### postbox.editor {#postbox-editor}

Роль `postbox.editor` позволяет управлять адресами Yandex Cloud Postbox и отправлять письма.

Пользователи с этой ролью могут:
* создавать, изменять и удалять [адреса](../concepts/glossary.md#address) и их [конфигурации](../concepts/glossary.md#configuration);
* просматривать информацию об адресах и их конфигурациях;
* получать список адресов и их конфигураций;
* создавать и удалять [пулы выделенных IP-адресов](../concepts/glossary.md#dedicated-ip-pool), а также перемещать [выделенные IP-адреса](../concepts/glossary.md#dedicated-ip) между пулами;
* просматривать информацию о выделенных IP-адресах и их пулах, а также получать их списки;
* просматривать [пользовательский стоп-лист](../concepts/suppression-list.md#user);
* отправлять письма.

Включает разрешения, предоставляемые ролью `postbox.viewer`.

#### postbox.messages.reader {#postbox-messages-reader}

Роль `postbox.messages.reader` позволяет просматривать в разделе **Отправленные письма** [консоли управления](https://console.yandex.cloud) информацию об отправленных письмах, включая сведения об отправителе, получателях, теме, дате отправки, а также о [метриках](../concepts/statistics.md#metrics) доставки и вовлеченности, жалобах и отписках.

#### postbox.statistics.reader {#postbox-statistics-reader}

Роль `postbox.statistics.reader` позволяет просматривать [статистику](../concepts/statistics.md) по отправленным письмам в разделе **Статистика** [консоли управления](https://console.yandex.cloud).

#### postbox.suppressedDestinations.moderator {#postbox-suppressedDestinations-moderator}

Роль `postbox.suppressedDestinations.moderator` позволяет просматривать [пользовательский стоп-лист](../concepts/suppression-list.md#user) Yandex Cloud Postbox, а также добавлять в него адреса и удалять их.

#### postbox.admin {#postbox-admin}

Роль `postbox.admin` позволяет управлять адресами и пользовательским стоп-листом Yandex Cloud Postbox, отправлять письма, а также просматривать информацию об отправленных письмах и статистику по ним.

Пользователи с этой ролью могут:
* создавать, изменять и удалять [адреса](../concepts/glossary.md#address) и их [конфигурации](../concepts/glossary.md#configuration);
* просматривать информацию об адресах и их конфигурациях;
* получать список адресов и их конфигураций;
* создавать и удалять [пулы выделенных IP-адресов](../concepts/glossary.md#dedicated-ip-pool), а также перемещать [выделенные IP-адреса](../concepts/glossary.md#dedicated-ip) между пулами;
* просматривать информацию о выделенных IP-адресах и их пулах, а также получать их списки;
* отправлять письма;
* просматривать [пользовательский стоп-лист](../concepts/suppression-list.md#user), а также добавлять в него адреса и удалять их;
* просматривать [статистику](../concepts/statistics.md) по отправленным письмам в разделе **Статистика** [консоли управления](https://console.yandex.cloud);
* просматривать в разделе **Отправленные письма** консоли управления информацию об отправленных письмах, включая сведения об отправителе, получателях, теме, дате отправки, а также о [метриках](../concepts/statistics.md#metrics) доставки и вовлеченности, жалобах и отписках.

Включает разрешения, предоставляемые ролями `postbox.editor`, `postbox.messages.reader`, `postbox.statistics.reader` и `postbox.suppressedDestinations.moderator`.

### Примитивные роли {#primitive-roles}

Примитивные роли позволяют пользователям совершать действия во [всех сервисах](../../overview/concepts/services.md) Yandex Cloud.

#### auditor {#auditor}

Роль `auditor` предоставляет разрешения на чтение конфигурации и метаданных любых ресурсов Yandex Cloud без возможности доступа к данным.

Например, пользователи с этой ролью могут:
* просматривать информацию о [ресурсе](../../resource-manager/concepts/resources-hierarchy.md);
* просматривать метаданные ресурса;
* просматривать список операций с ресурсом.

Роль `auditor` — наиболее безопасная роль, исключающая доступ к данным [сервисов](../../overview/concepts/services.md). Роль подходит для пользователей, которым необходим минимальный уровень доступа к ресурсам Yandex Cloud.

#### viewer {#viewer}

Роль `viewer` предоставляет разрешения на чтение информации о любых [ресурсах](../../resource-manager/concepts/resources-hierarchy.md) Yandex Cloud.

Включает разрешения, предоставляемые ролью `auditor`.

В отличие от роли `auditor`, роль `viewer` предоставляет доступ к данным [сервисов](../../overview/concepts/services.md) в режиме чтения.

#### editor {#editor}

Роль `editor` предоставляет разрешения на управление любыми [ресурсами](../../resource-manager/concepts/resources-hierarchy.md) Yandex Cloud, кроме назначения ролей другим пользователям, передачи прав владения [организацией](../../organization/concepts/organization.md) и ее удаления, а также удаления [ключей шифрования](../../kms/concepts/index.md) Key Management Service.

Например, пользователи с этой ролью могут создавать, изменять и удалять ресурсы.

Включает разрешения, предоставляемые ролью `viewer`.

#### admin {#admin}

Роль `admin` позволяет назначать любые роли, кроме `resource-manager.clouds.owner` и `organization-manager.organizations.owner`, а также предоставляет разрешения на управление любыми [ресурсами](../../resource-manager/concepts/resources-hierarchy.md) Yandex Cloud, кроме передачи прав владения [организацией](../../organization/concepts/organization.md) и ее удаления.

Прежде чем назначить роль `admin` на организацию, [облако](../../resource-manager/concepts/resources-hierarchy.md#cloud) или [платежный аккаунт](../../billing/concepts/billing-account.md), ознакомьтесь с информацией о защите [привилегированных аккаунтов](../../security/standard/all.md#privileged-users).


Включает разрешения, предоставляемые ролью `editor`.

Вместо примитивных ролей мы рекомендуем использовать роли сервисов. Такой подход позволит более гранулярно управлять доступом и обеспечить соблюдение [принципа минимальных привилегий](../../security/standard/all.md#min-privileges).

Подробнее о примитивных ролях в [справочнике ролей Yandex Cloud](../../iam/roles-reference.md#primitive-roles).

## Полезные ссылки {#see-also}

[Структура ресурсов Yandex Cloud](../../resource-manager/concepts/resources-hierarchy.md)

[*folders]: Каталог — это логическое пространство, в котором создаются и группируются ресурсы Yandex Cloud. Как и каталоги в файловой системе, каталоги в Yandex Cloud упрощают управление ресурсами. Подробнее читайте в разделе [Каталог](../../resource-manager/concepts/resources-hierarchy.md#folder).

[*clouds]: Облако — это изолированное логическое пространство, в котором создаются каталоги и другие ресурсы Yandex Cloud. Переносить ресурсы между облаками нельзя. Подробнее читайте в разделе [Облако](../../resource-manager/concepts/resources-hierarchy.md#cloud).

[*organizations]: _Организация_ — это высший ресурс в иерархии ресурсной модели Yandex Cloud, который объединяет ресурсы всех остальных сервисов, а также используется для управления пользователями и параметрами их аутентификации и авторизации. Подробнее читайте в разделе [Организация](../../organization/concepts/organization.md).