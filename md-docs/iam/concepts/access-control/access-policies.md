[Документация Yandex Cloud](../../../index.md) > [Yandex Identity and Access Management](../../index.md) > [Концепции](../index.md) > [Как устроено управление доступом](index.md) > Политики авторизации

# Политики авторизации

_Политики авторизации_ (политики) — это механизм контроля доступа Yandex Identity and Access Management, который позволяет управлять разрешениями на выполнение определенных операций с [ресурсами Yandex Cloud](../../../overview/roles-and-resources.md). Политики дополняют систему [ролей](roles.md) и позволяют сделать [управление доступом](index.md) более гибким.

Политики авторизации создаются для [ресурсов](#resources) на основе [шаблонов](#supported-policies) политик авторизации.

## Взаимосвязь политик авторизации и ролей {#policy-role-interrelation}

[Роли](roles.md) определяют, какие операции разрешены пользователю. Политика авторизации может явно запретить операцию или задать _обязательство_ (obligation) — требование, которое сервис должен выполнить при обработке запроса.

При проверке прав доступа действуют следующие правила:

* Чтобы операция могла быть выполнена, она должна быть одновременно разрешена ролью и не запрещена политикой авторизации. При этом проверка прав доступа выполняется в следующей последовательности:

    1. Система проверяет наличие роли, необходимой для выполнения операции. Если такая роль отсутствует, то операция блокируется, а дальнейшие проверки не выполняются.
    1. Если необходимая роль найдена, то проверяется наличие явного запрета на выполнение операции в политиках авторизации. Если запрет найден, то операция блокируется, в противном случае — выполняется.
* Политики авторизации не заменяют роли, а дополняют их. Независимо от заданных политик авторизации, для выполнения операций требуются соответствующие роли.
* Управлять политиками авторизации может пользователь, которому назначена одна из следующих ролей:
  
  * [`resource-manager.admin`](../../../resource-manager/security/index.md#resource-manager-admin) или [`admin`](../../roles-reference.md#admin) на [каталог](../../../resource-manager/concepts/resources-hierarchy.md#folder) или [облако](../../../resource-manager/concepts/resources-hierarchy.md#cloud), чтобы управлять политиками авторизации соответственно на уровне каталога или облака;
  * [`organization-manager.admin`](../../../organization/security/index.md#organization-manager-admin) или [`admin`](../../roles-reference.md#admin) на [организацию](../../../organization/concepts/organization.md), чтобы управлять политиками авторизации на уровне организации.

## Ресурсы, для которых создаются политики авторизации {#resources}

Политики авторизации можно [создать](../../operations/access-policies/assign.md) для следующих ресурсов:

* [организация](../../../organization/concepts/organization.md) — политика применяется к ресурсам во всех облаках и каталогах в пределах организации;
* [облако](../../../resource-manager/concepts/resources-hierarchy.md#cloud) — политика применяется к ресурсам во всех каталогах в пределах облака;
* [каталог](../../../resource-manager/concepts/resources-hierarchy.md#folder) — политика применяется только к ресурсам в определенном каталоге.

Политики авторизации, созданные на верхних уровнях [иерархии ресурсов Yandex Cloud](../../../resource-manager/concepts/resources-hierarchy.md), [наследуются](../../../resource-manager/concepts/resources-hierarchy.md#access-rights-inheritance) нижестоящими уровнями.

Для одного ресурса можно создать одновременно несколько политик.

## Шаблоны политик авторизации {#supported-policies}

Одни шаблоны политик авторизации при их назначении на ресурс требуют указания параметров, другие — не требуют.

### Шаблоны без параметров {#fixed}

Чтобы [создать политику авторизации](../../operations/access-policies/assign.md) без параметров, выберите один из следующих шаблонов:

* [aistudio.foundationModels.disableDataLogging](#aistudio-foundationModels-disableDataLogging)
* [backup.denyActivation](#backup-denyActivation)
* [backup.denyRemoveProtection](#backup-denyRemoveProtection)
* [compute.denyMultipleNic](#compute-denyMultipleNic)
* [compute.denyPublicIpAssigning](#compute-denyPublicIpAssigning)
* [compute.denySerialPortEnabling](#compute-denySerialPortEnabling)
* [iam.denyServiceAccountAccessKeysCreation](#iam-denyServiceAccountAccessKeysCreation)
* [iam.denyServiceAccountApiKeysCreation](#iam-denyServiceAccountApiKeysCreation)
* [iam.denyServiceAccountAuthorizedKeysCreation](#iam-denyServiceAccountAuthorizedKeysCreation)
* [iam.denyServiceAccountCreation](#iam-denyServiceAccountCreation)
* [iam.denyServiceAccountCredentialsCreation](#iam-denyServiceAccountCredentialsCreation)
* [iam.denyServiceAccountFederatedCredentialsCreation](#iam-denyServiceAccountFederatedCredentialsCreation)
* [iam.denyServiceAccountImpersonation](#iam-denyServiceAccountImpersonation)
* [organization.denyMemberInvitation](#organization-denyMemberInvitation)
* [organization.denyUserListing](#organization-denyUserListing)
* [resourceManager.denyCloudRemoval](#resourceManager-denyCloudRemoval)
* [resourceManager.denyFolderRemoval](#resourceManager-denyFolderRemoval)


#### aistudio.foundationModels.disableDataLogging {#aistudio-foundationModels-disableDataLogging}

Политика обязывает Yandex AI Studio отключить [логирование запросов к моделям для улучшения качества сервиса](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/security/data-storage#request-logging). Права пользователей на отправку запросов к моделям не меняются.

#### backup.denyActivation {#backup-denyActivation}

Политика запрещает подключать [защищаемые ресурсы](../../../backup/concepts/index.md) к сервису Yandex Cloud Backup, а также привязывать и отвязывать их от [политик резервного копирования](../../../backup/concepts/policy.md).

#### backup.denyRemoveProtection {#backup-denyRemoveProtection}

Политика запрещает изменять и удалять [политики резервного копирования](../../../backup/concepts/policy.md) Yandex Cloud Backup, отвязывать [защищаемые ресурсы](../../../backup/concepts/index.md) от таких политик, а также удалять [резервные копии](../../../backup/concepts/backup.md) защищаемых ресурсов.

#### compute.denyMultipleNic {#compute-denyMultipleNic}

Политика запрещает создавать виртуальные машины Yandex Compute Cloud с несколькими [сетевыми интерфейсами](../../../compute/concepts/network.md), а также добавлять дополнительные сетевые интерфейсы на существующие ВМ.

Политика не применяется, когда [Instance Groups](../../../compute/concepts/instance-groups/index.md) создает ВМ в составе группы.

#### compute.denyPublicIpAssigning {#compute-denyPublicIpAssigning}

Политика запрещает создавать виртуальные машины с [публичными IP-адресами](../../../vpc/concepts/address.md#public-addresses) или привязывать публичные IP-адреса к [сетевым интерфейсам](../../../compute/concepts/network.md) существующих виртуальных машин Yandex Compute Cloud.

Политика не применяется, когда [Instance Groups](../../../compute/concepts/instance-groups/index.md) создает ВМ в составе группы.

#### compute.denySerialPortEnabling {#compute-denySerialPortEnabling}

Политика запрещает включать доступ к [серийной консоли](../../../compute/concepts/serial-console.md) виртуальных машин Yandex Compute Cloud.

Политика не применяется, когда [Instance Groups](../../../compute/concepts/instance-groups/index.md) создает ВМ в составе группы.

#### iam.denyServiceAccountAccessKeysCreation {#iam-denyServiceAccountAccessKeysCreation}

Политика запрещает создавать [статические ключи доступа](../authorization/access-key.md) сервисных аккаунтов.

#### iam.denyServiceAccountApiKeysCreation {#iam-denyServiceAccountApiKeysCreation}

Политика запрещает создавать [API-ключи](../authorization/api-key.md) сервисных аккаунтов.

#### iam.denyServiceAccountAuthorizedKeysCreation {#iam-denyServiceAccountAuthorizedKeysCreation}

Политика запрещает создавать [авторизованные ключи](../authorization/key.md) сервисных аккаунтов.

#### iam.denyServiceAccountCreation {#iam-denyServiceAccountCreation}

Политика запрещает создавать [сервисные аккаунты](../users/service-accounts.md).

#### iam.denyServiceAccountCredentialsCreation {#iam-denyServiceAccountCredentialsCreation}

Политика запрещает:

* создавать любые [аутентификационные данные](../authorization/index.md) для сервисных аккаунтов (кроме [IAM-токена](../authorization/iam-token.md));
* привязывать сервисные аккаунты к [федерациям сервисных аккаунтов](../workload-identity.md).

#### iam.denyServiceAccountFederatedCredentialsCreation {#iam-denyServiceAccountFederatedCredentialsCreation}

Политика запрещает привязывать сервисные аккаунты к [федерациям сервисных аккаунтов](../workload-identity.md).

#### iam.denyServiceAccountImpersonation {#iam-denyServiceAccountImpersonation}

Политика запрещает использовать [имперсонацию](impersonation.md).

#### organization.denyMemberInvitation {#organization-denyMemberInvitation}

Политика запрещает отправлять новым пользователям с [аккаунтом](../users/accounts.md#passport) на Яндексе [приглашения в организацию](../../../organization/operations/add-account.md#useraccount). Политика может быть создана только для [организации](../../../organization/concepts/organization.md).

#### organization.denyUserListing {#organization-denyUserListing}

Политика запрещает просматривать список пользователей [организации](../../../organization/concepts/organization.md). Политика может быть создана только для организации.

#### resourceManager.denyCloudRemoval {#resourceManager-denyCloudRemoval}

Политика запрещает удалять [облака](../../../resource-manager/concepts/resources-hierarchy.md#cloud) в Yandex Cloud:

* если политика создана для [организации](../../../organization/concepts/organization.md), запрет относится ко всем облакам в этой организации;
* если политика создана для облака, запрет относится только к этому облаку;
* если политика создана для [каталога](../../../resource-manager/concepts/resources-hierarchy.md#folder), запрет не будет установлен.

#### resourceManager.denyFolderRemoval {#resourceManager-denyFolderRemoval}

Политика запрещает удалять [каталоги](../../../resource-manager/concepts/resources-hierarchy.md#folder) в Yandex Cloud:

* если политика создана для [организации](../../../organization/concepts/organization.md), запрет относится ко всем каталогам во всех облаках этой организации;
* если политика создана для облака, запрет относится ко всем каталогам в этом облаке;
* если политика создана для каталога, запрет относится только к этому каталогу.

{% note info %}

Если политика авторизации `resourceManager.denyFolderRemoval` создана для облака или хотя бы одного из каталогов в облаке, удалить такое облако не получится. Если политика создана для организации, в этой организации не удастся удалить ни одно облако.

Чтобы удалить облако, предварительно удалите политику авторизации `resourceManager.denyFolderRemoval` у организации, этого облака и/или всех его каталогов.

{% endnote %}

### Шаблоны с параметрами {#customizable}

Следующие шаблоны политик авторизации позволяют настраивать вводимые ограничения с помощью параметров:

{% note tip %}

Подробнее о том, как создавать политики авторизации на основе шаблонов с параметрами, читайте в разделе [Создание политики авторизации для ресурса](../../operations/access-policies/assign.md#examples).

{% endnote %}

* [aistudio.responses.restrictNetworkAccess](#aistudio-responses-restrictNetworkAccess)
* [compute.restrictImage](#compute-restrictImage)
* [postbox.identities.restrictNetworkAccess](#postbox-identities-restrictNetworkAccess)
* [serverless.containers.restrictNetworkAccess](#serverless-containers-restrictNetworkAccess)
* [serverless.containers.restrictResourceVPCNetwork](#serverless-containers-restrictResourceVPCNetwork)
* [serverless.functions.restrictNetworkAccess](#serverless-functions-restrictNetworkAccess)
* [serverless.functions.restrictResourceVPCNetwork](#serverless-functions-restrictResourceVPCNetwork)
* [serverless.mcpGateways.restrictNetworkAccess](#serverless-mcpGateways-restrictNetworkAccess)
* [serverless.mcpGateways.restrictResourceVPCNetwork](#serverless-mcpGateways-restrictResourceVPCNetwork)
* [serverless.responses.restrictNetworkAccess](#serverless-responses-restrictNetworkAccess)
* [serverless.workflows.restrictNetworkAccess](#serverless-workflows-restrictNetworkAccess)
* [serverless.workflows.restrictResourceVPCNetwork](#serverless-workflows-restrictResourceVPCNetwork)

#### aistudio.responses.restrictNetworkAccess {#aistudio-responses-restrictNetworkAccess}

Политика запрещает отправку запросов [Responses API](https://aistudio.yandex.ru/docs/ru/ai-studio/api/Responses/) в Yandex AI Studio и управление ими с любых адресов, за исключением заданных явно IP-адресов или [облачных сетей](../../../vpc/concepts/network.md#network) Yandex Virtual Private Cloud.

Настраиваемые параметры (применяются с логикой `ИЛИ`):

* `allowed_src_ips` — список IP-адресов или диапазонов IP-адресов в нотации [CIDR](https://ru.wikipedia.org/wiki/Бесклассовая_адресация), с которых разрешен вызов функций и управление ими.
* `allowed_vpc_network_ids` — список идентификаторов облачных сетей, в которых разрешен вызов функций и управление ими через настроенное [сервисное подключение](../../../vpc/concepts/private-endpoint.md).

#### compute.restrictImage {#compute-restrictImage}

Политика позволяет задать список [образов](../../../compute/concepts/image.md) Yandex Compute Cloud, разрешенных для использования при создании виртуальных машин, и запрещает создавать виртуальные машины из любых образов, не входящих в этот список.

Настраиваемый параметр:

* `allowed_image_ids` — список идентификаторов образов, из которых разрешено создавать виртуальные машины.

{% note info %}

Политика не применяется, когда [Instance Groups](../../../compute/concepts/instance-groups/index.md) создает ВМ в составе группы.

Политика также не ограничивает выбор готового загрузочного диска. Вы можете создать загрузочный диск из образа, которого нет в списке разрешенных, и выбрать этот диск при создании ВМ.

{% endnote %}

#### postbox.identities.restrictNetworkAccess {#postbox-identities-restrictNetworkAccess}

Политика позволяет задать список IP-адресов и диапазонов IP-адресов, с которых разрешено [отправлять письма](../../../postbox/operations/send-email.md) через Yandex Cloud Postbox, и запрещает отправлять письма с любых IP-адресов, не входящих в этот список.

Настраиваемый параметр:

* `allowed_src_ips` — список IP-адресов или диапазонов IP-адресов в нотации [CIDR](https://ru.wikipedia.org/wiki/Бесклассовая_адресация), с которых разрешена отправка писем.

#### serverless.containers.restrictNetworkAccess {#serverless-containers-restrictNetworkAccess}

Политика запрещает вызов [контейнеров](../../../serverless-containers/concepts/container.md) Yandex Serverless Containers и управление ими с любых адресов, за исключением заданных явно IP-адресов или [облачных сетей](../../../vpc/concepts/network.md#network) Yandex Virtual Private Cloud.

Настраиваемые параметры (применяются с логикой `ИЛИ`):

* `allowed_src_ips` — список IP-адресов или диапазонов IP-адресов в нотации [CIDR](https://ru.wikipedia.org/wiki/Бесклассовая_адресация), с которых разрешен вызов контейнеров и управление ими.
* `allowed_vpc_network_ids` — список идентификаторов облачных сетей, в которых разрешен вызов контейнеров и управление ими через настроенное [сервисное подключение](../../../vpc/concepts/private-endpoint.md).

#### serverless.containers.restrictResourceVPCNetwork {#serverless-containers-restrictResourceVPCNetwork}

Политика запрещает привязку к [контейнерам](../../../serverless-containers/concepts/container.md) Yandex Serverless Containers любых [облачных сетей](../../../vpc/concepts/network.md#network) за исключением заданных явно.

Настраиваемый параметр:

* `allowed_vpc_network_ids` — список идентификаторов облачных сетей, которые можно привязывать к контейнерам.

#### serverless.functions.restrictNetworkAccess {#serverless-functions-restrictNetworkAccess}

Политика запрещает вызов [функций](../../../functions/concepts/function.md) Yandex Cloud Functions и управление ими с любых адресов, за исключением заданных явно IP-адресов или [облачных сетей](../../../vpc/concepts/network.md#network) Yandex Virtual Private Cloud.

Настраиваемые параметры (применяются с логикой `ИЛИ`):

* `allowed_src_ips` — список IP-адресов или диапазонов IP-адресов в нотации [CIDR](https://ru.wikipedia.org/wiki/Бесклассовая_адресация), с которых разрешен вызов функций и управление ими.
* `allowed_vpc_network_ids` — список идентификаторов облачных сетей, в которых разрешен вызов функций и управление ими через настроенное [сервисное подключение](../../../vpc/concepts/private-endpoint.md).

#### serverless.functions.restrictResourceVPCNetwork {#serverless-functions-restrictResourceVPCNetwork}

Политика запрещает привязку к [функциям](../../../functions/concepts/function.md) Yandex Cloud Functions любых [облачных сетей](../../../vpc/concepts/network.md#network) за исключением заданных явно.

Настраиваемый параметр:

* `allowed_vpc_network_ids` — список идентификаторов облачных сетей, которые можно привязывать к функциям.

#### serverless.mcpGateways.restrictNetworkAccess {#serverless-mcpGateways-restrictNetworkAccess}

Политика запрещает вызов [MCP-серверов](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/mcp-hub/#servers) MCP Hub и управление ими с любых адресов, за исключением заданных явно IP-адресов или [облачных сетей](../../../vpc/concepts/network.md#network) Yandex Virtual Private Cloud.

Настраиваемые параметры (применяются с логикой `ИЛИ`):

* `allowed_src_ips` — список IP-адресов или диапазонов IP-адресов в нотации [CIDR](https://ru.wikipedia.org/wiki/Бесклассовая_адресация), с которых разрешен вызов MCP-серверов и управление ими.
* `allowed_vpc_network_ids` — список идентификаторов облачных сетей, в которых разрешен вызов MCP-серверов и управление ими через настроенное [сервисное подключение](../../../vpc/concepts/private-endpoint.md).

#### serverless.mcpGateways.restrictResourceVPCNetwork {#serverless-mcpGateways-restrictResourceVPCNetwork}

Политика запрещает привязку к [MCP-серверам](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/mcp-hub/#servers) MCP Hub любых [облачных сетей](../../../vpc/concepts/network.md#network) за исключением заданных явно.

Настраиваемый параметр:

* `allowed_vpc_network_ids` — список идентификаторов облачных сетей, которые можно привязывать к MCP-серверам.

#### serverless.responses.restrictNetworkAccess {#serverless-responses-restrictNetworkAccess}

Политика запрещает вызов методов [Responses API](https://aistudio.yandex.ru/docs/ru/ai-studio/responses/) Yandex AI Studio с любых адресов, за исключением заданных явно IP-адресов или [облачных сетей](../../../vpc/concepts/network.md#network) Yandex Virtual Private Cloud.

Настраиваемые параметры (применяются с логикой `ИЛИ`):

* `allowed_src_ips` — список IP-адресов или диапазонов IP-адресов в нотации [CIDR](https://ru.wikipedia.org/wiki/Бесклассовая_адресация), с которых разрешен вызов методов Responses API.
* `allowed_vpc_network_ids` — список идентификаторов облачных сетей, в которых разрешен вызов методов Responses API через настроенное [сервисное подключение](../../../vpc/concepts/private-endpoint.md).

#### serverless.workflows.restrictNetworkAccess {#serverless-workflows-restrictNetworkAccess}

Политика запрещает запуск [рабочих процессов](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/workflows/workflow) Yandex AI Studio и управление ими с любых адресов, за исключением заданных явно IP-адресов или [облачных сетей](../../../vpc/concepts/network.md#network) Yandex Virtual Private Cloud.

Настраиваемые параметры (применяются с логикой `ИЛИ`):

* `allowed_src_ips` — список IP-адресов или диапазонов IP-адресов в нотации [CIDR](https://ru.wikipedia.org/wiki/Бесклассовая_адресация), с которых разрешен запуск рабочих процессов и управление ими.
* `allowed_vpc_network_ids` — список идентификаторов облачных сетей, в которых разрешен запуск рабочих процессов и управление ими через настроенное [сервисное подключение](../../../vpc/concepts/private-endpoint.md).

#### serverless.workflows.restrictResourceVPCNetwork {#serverless-workflows-restrictResourceVPCNetwork}

Политика запрещает привязку к [рабочим процессам](https://aistudio.yandex.ru/docs/ru/ai-studio/concepts/workflows/workflow) Yandex AI Studio любых [облачных сетей](../../../vpc/concepts/network.md#network) за исключением заданных явно.

Настраиваемый параметр:

* `allowed_vpc_network_ids` — список идентификаторов облачных сетей, которые можно привязывать к рабочим процессам.

#### Полезные ссылки {#see-also}

* [Роли](roles.md)
* [Получение списка поддерживаемых шаблонов политик авторизации](../../operations/access-policies/list.md)
* [Создание политики авторизации для ресурса](../../operations/access-policies/assign.md)
* [Просмотр политик авторизации, созданных для ресурса](../../operations/access-policies/view-assigned.md)
* [Удаление политики авторизации](../../operations/access-policies/revoke.md)