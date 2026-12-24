[Документация Yandex Cloud](../index.md) > Yandex Cloud Registry > Cloud Registry

# Yandex Cloud Registry

Yandex Cloud Registry — сервис для безопасного хранения <a href="concepts/artifacts/index.md">артефактов</a> программного обеспечения, которые используются при разработке и развертывании приложений. Храните артефакты, управляйте ими и защищайте их. Артефактами могут быть пакеты программного обеспечения и другие файлы, которые используются в процессе разработки и развертывания приложений.

<ul><li>Создайте безопасное хранилище для артефактов всего за несколько минут. Управляйте доступом и операциями с помощью ролей и разрешений, предоставляемых через сервис <a href="../iam/security/index.md">Identity and Access Management<a/>.</li> <li>Все ваши артефакты будут надежно защищены от несанкционированного доступа и угроз, поскольку хранятся в зашифрованном виде.</li> <li>Cloud Registry масштабируется под задачи без необходимости подключения нового оборудования и потери производительности.</li> <li>С помощью Cloud Registry вы можете создавать реестр для хранения артефактов и управлять им через API и консоль управления Yandex Cloud.</li> <li>Мы полностью берем на себя обслуживание инфраструктуры вашего реестра и гарантируем ее безопасность в соответствии с отраслевыми стандартами. Вы платите только за фактически используемое пространство для хранения артефактов.</li></ul>

Инфраструктура Yandex Cloud <a href="https://yandex.cloud/ru//security/standards/152-fz#security-compliance-152fz-form">защищена</a> в соответствии с Федеральным законом Российской Федерации «О персональных данных» № 152-ФЗ и отвечает требованиям международных и национальных стандартов ISO, GDPR, PCI DSS и ГОСТ Р 57580.

# Yandex Cloud Registry

 - [Начало работы](quickstart/docker.md)

## Пошаговые инструкции

 - [Все инструкции](operations/index.md)

### Управление реестром

#### Создание реестра

 - [Обзор](operations/registry/create.md)

 - [Локальный](operations/registry/local.md)

 - [Удаленный](operations/registry/remote.md)

 - [Виртуальный](operations/registry/virtual.md)

#### Управление правами доступа к реестру

 - [Посмотреть роли, назначенные на реестр](operations/registry/list-role.md)

 - [Назначить роль](operations/registry/add-role.md)

 - [Отозвать роль](operations/registry/remove-role.md)

#### Политика доступа для IP-адресов

 - [Получить информацию о политике доступа](operations/registry/list-access-policy.md)

 - [Настроить политику доступа](operations/registry/create-access-policy.md)

 - [Удалить политику доступа](operations/registry/remove-access-policy.md)

 - [Политика жизненного цикла](operations/lifecycle-policy/create.md)

 - [Сканирование реестра](operations/registry/scanning.md)

### Управление артефактами

#### Docker-образ

 - [Установить и настроить Docker](operations/docker/installation.md)

 - [Аутентифицироваться в Cloud Registry](operations/docker/authentication.md)

 - [Создать Docker-образ](operations/docker/create.md)

 - [Загрузить Docker-образ в реестр](operations/docker/push.md)

 - [Скачать Docker-образ из реестра](operations/docker/pull.md)

#### Helm-чарт

 - [Получить информацию об имеющихся Helm-чартах](operations/helm/list.md)

 - [Загрузить Helm-чарт в реестр](operations/helm/push.md)

 - [Скачать Helm-чарт из реестра](operations/helm/pull.md)

 - [Удалить Helm-чарт из реестра](operations/helm/delete.md)

#### Java-артефакт

 - [Настроить Maven](operations/maven/installation.md)

#### Node.js-артефакт

 - [Настроить npm](operations/npm/installation.md)

#### NuGet-артефакт

 - [Настроить NuGet](operations/nuget/installation.md)

#### Python-артефакт

 - [Настроить PyPI](operations/pypi/installation.md)

 - [Создать Python-пакет](operations/pypi/create.md)

 - [Загрузить Python-пакет в реестр](operations/pypi/push.md)

 - [Скачать Python-пакет из реестра](operations/pypi/pull.md)

 - [Примеры работы с PyPI-реестрами](operations/pypi/examples.md)

#### Binary-артефакт

 - [Загрузить binary-артефакт в реестр](operations/binary/push.md)

 - [Скачать binary-артефакт из реестра](operations/binary/pull.md)

#### Go-артефакт

 - [Создать Go-модуль](operations/go/create.md)

 - [Загрузить Go-модуль в реестр](operations/go/push.md)

 - [Скачать Go-модуль из реестра](operations/go/pull.md)

#### Debian-артефакт

 - [Настроить APT](operations/debian/installation.md)

 - [Загрузить Debian-пакет в реестр](operations/debian/push.md)

 - [Скачать Debian-пакет из реестра](operations/debian/pull.md)

 - [Удалить артефакт из реестра](operations/artifacts/delete.md)

## Практические руководства

 - [Все руководства](tutorials/index.md)

 - [Запуск Docker-образа на виртуальной машине с помощью Cloud Registry](tutorials/docker-cloud-registry.md)

 - [Настройка политик жизненного цикла](tutorials/lifecycle-policy-examples.md)

### Подключение к Cloud Registry из сети Virtual Private Cloud без доступа в интернет

 - [Обзор](tutorials/cloud-registry-via-pe/index.md)

 - [Консоль управления, CLI, API](tutorials/cloud-registry-via-pe/console.md)

 - [Terraform](tutorials/cloud-registry-via-pe/terraform.md)

## Концепции

 - [Обзор](concepts/index.md)

 - [Реестр](concepts/registry.md)

### Артефакты

 - [Обзор](concepts/artifacts/index.md)

 - [Docker-образ](concepts/artifacts/docker.md)

 - [Java-артефакт](concepts/artifacts/java.md)

 - [Node.js-артефакт](concepts/artifacts/nodejs.md)

 - [NuGet-артефакт](concepts/artifacts/nuget.md)

 - [Python-артефакт](concepts/artifacts/python.md)

 - [Binary-артефакт](concepts/artifacts/binary.md)

 - [Go-артефакт](concepts/artifacts/go.md)

 - [Debian-артефакт](concepts/artifacts/debian.md)

 - [Политика жизненного цикла](concepts/lifecycle-policy.md)

 - [Паттерны фильтрации](concepts/filtering-patterns.md)

 - [Квоты и лимиты](concepts/limits.md)

 - [Управление доступом](security/index.md)

 - [Правила тарификации](pricing.md)

## Справочник CLI (англ.)

 - [Overview](cli-ref/index.md)

### v0

 - [Overview](cli-ref/v0/index.md)

#### artifact

 - [Overview](cli-ref/v0/artifact/index.md)

 - [add-access-binding](cli-ref/v0/artifact/add-access-binding.md)

 - [delete](cli-ref/v0/artifact/delete.md)

 - [get](cli-ref/v0/artifact/get.md)

 - [get-by-path](cli-ref/v0/artifact/get-by-path.md)

 - [list](cli-ref/v0/artifact/list.md)

 - [list-access-bindings](cli-ref/v0/artifact/list-access-bindings.md)

 - [remove-access-binding](cli-ref/v0/artifact/remove-access-binding.md)

##### scanner

 - [Overview](cli-ref/v0/artifact/scanner/index.md)

 - [get-last-scan-result](cli-ref/v0/artifact/scanner/get-last-scan-result.md)

 - [get-scan-result](cli-ref/v0/artifact/scanner/get-scan-result.md)

 - [list-scan-results](cli-ref/v0/artifact/scanner/list-scan-results.md)

 - [list-vulnerabilities](cli-ref/v0/artifact/scanner/list-vulnerabilities.md)

 - [scan](cli-ref/v0/artifact/scanner/scan.md)

 - [set-access-bindings](cli-ref/v0/artifact/set-access-bindings.md)

 - [upsert](cli-ref/v0/artifact/upsert.md)

 - [configure-docker](cli-ref/v0/configure-docker.md)

#### registry

 - [Overview](cli-ref/v0/registry/index.md)

 - [add-access-binding](cli-ref/v0/registry/add-access-binding.md)

 - [add-ip-permissions](cli-ref/v0/registry/add-ip-permissions.md)

 - [create](cli-ref/v0/registry/create.md)

 - [delete](cli-ref/v0/registry/delete.md)

 - [force-delete](cli-ref/v0/registry/force-delete.md)

 - [get](cli-ref/v0/registry/get.md)

##### lifecycle-policy

 - [Overview](cli-ref/v0/registry/lifecycle-policy/index.md)

 - [change-state](cli-ref/v0/registry/lifecycle-policy/change-state.md)

 - [create](cli-ref/v0/registry/lifecycle-policy/create.md)

 - [delete](cli-ref/v0/registry/lifecycle-policy/delete.md)

 - [dry-run](cli-ref/v0/registry/lifecycle-policy/dry-run.md)

 - [get](cli-ref/v0/registry/lifecycle-policy/get.md)

 - [list](cli-ref/v0/registry/lifecycle-policy/list.md)

 - [update](cli-ref/v0/registry/lifecycle-policy/update.md)

 - [list](cli-ref/v0/registry/list.md)

 - [list-access-bindings](cli-ref/v0/registry/list-access-bindings.md)

 - [list-artifacts](cli-ref/v0/registry/list-artifacts.md)

 - [list-ip-permissions](cli-ref/v0/registry/list-ip-permissions.md)

 - [remove-access-binding](cli-ref/v0/registry/remove-access-binding.md)

 - [remove-ip-permissions](cli-ref/v0/registry/remove-ip-permissions.md)

##### scan-policy

 - [Overview](cli-ref/v0/registry/scan-policy/index.md)

 - [create](cli-ref/v0/registry/scan-policy/create.md)

 - [delete](cli-ref/v0/registry/scan-policy/delete.md)

 - [get](cli-ref/v0/registry/scan-policy/get.md)

 - [get-by-registry](cli-ref/v0/registry/scan-policy/get-by-registry.md)

 - [update](cli-ref/v0/registry/scan-policy/update.md)

 - [set-access-bindings](cli-ref/v0/registry/set-access-bindings.md)

 - [set-ip-permissions](cli-ref/v0/registry/set-ip-permissions.md)

 - [update](cli-ref/v0/registry/update.md)

#### tools

 - [Overview](cli-ref/v0/tools/index.md)

##### debian

 - [Overview](cli-ref/v0/tools/debian/index.md)

 - [reindex-packages](cli-ref/v0/tools/debian/reindex-packages.md)

### v1

 - [Overview](cli-ref/v1/index.md)

#### artifact

 - [Overview](cli-ref/v1/artifact/index.md)

 - [add-access-binding](cli-ref/v1/artifact/add-access-binding.md)

 - [delete](cli-ref/v1/artifact/delete.md)

 - [get](cli-ref/v1/artifact/get.md)

 - [get-by-path](cli-ref/v1/artifact/get-by-path.md)

 - [list](cli-ref/v1/artifact/list.md)

 - [list-access-bindings](cli-ref/v1/artifact/list-access-bindings.md)

 - [remove-access-binding](cli-ref/v1/artifact/remove-access-binding.md)

##### scanner

 - [Overview](cli-ref/v1/artifact/scanner/index.md)

 - [get-last-scan-result](cli-ref/v1/artifact/scanner/get-last-scan-result.md)

 - [get-scan-result](cli-ref/v1/artifact/scanner/get-scan-result.md)

 - [list-scan-results](cli-ref/v1/artifact/scanner/list-scan-results.md)

 - [list-vulnerabilities](cli-ref/v1/artifact/scanner/list-vulnerabilities.md)

 - [scan](cli-ref/v1/artifact/scanner/scan.md)

 - [set-access-bindings](cli-ref/v1/artifact/set-access-bindings.md)

 - [update-access-bindings](cli-ref/v1/artifact/update-access-bindings.md)

 - [upsert](cli-ref/v1/artifact/upsert.md)

 - [configure-docker](cli-ref/v1/configure-docker.md)

 - [create-long-token](cli-ref/v1/create-long-token.md)

#### migration

 - [Overview](cli-ref/v1/migration/index.md)

 - [get-cloud-migration-status-dashboard](cli-ref/v1/migration/get-cloud-migration-status-dashboard.md)

 - [get-folder-migration-status-dashboard](cli-ref/v1/migration/get-folder-migration-status-dashboard.md)

 - [start-cloud](cli-ref/v1/migration/start-cloud.md)

 - [start-folder](cli-ref/v1/migration/start-folder.md)

 - [toggle-cloud-redirects](cli-ref/v1/migration/toggle-cloud-redirects.md)

 - [toggle-folder-redirects](cli-ref/v1/migration/toggle-folder-redirects.md)

 - [toggle-registry-redirects](cli-ref/v1/migration/toggle-registry-redirects.md)

#### registry

 - [Overview](cli-ref/v1/registry/index.md)

 - [add-access-binding](cli-ref/v1/registry/add-access-binding.md)

 - [add-ip-permissions](cli-ref/v1/registry/add-ip-permissions.md)

 - [create](cli-ref/v1/registry/create.md)

 - [delete](cli-ref/v1/registry/delete.md)

 - [force-delete](cli-ref/v1/registry/force-delete.md)

 - [get](cli-ref/v1/registry/get.md)

##### lifecycle-policy

 - [Overview](cli-ref/v1/registry/lifecycle-policy/index.md)

 - [change-state](cli-ref/v1/registry/lifecycle-policy/change-state.md)

 - [create](cli-ref/v1/registry/lifecycle-policy/create.md)

 - [delete](cli-ref/v1/registry/lifecycle-policy/delete.md)

 - [dry-run](cli-ref/v1/registry/lifecycle-policy/dry-run.md)

 - [get](cli-ref/v1/registry/lifecycle-policy/get.md)

 - [get-dry-run-result](cli-ref/v1/registry/lifecycle-policy/get-dry-run-result.md)

 - [list](cli-ref/v1/registry/lifecycle-policy/list.md)

 - [list-dry-run-artifacts](cli-ref/v1/registry/lifecycle-policy/list-dry-run-artifacts.md)

 - [list-dry-run-results](cli-ref/v1/registry/lifecycle-policy/list-dry-run-results.md)

 - [update](cli-ref/v1/registry/lifecycle-policy/update.md)

 - [list](cli-ref/v1/registry/list.md)

 - [list-access-bindings](cli-ref/v1/registry/list-access-bindings.md)

 - [list-artifacts](cli-ref/v1/registry/list-artifacts.md)

 - [list-ip-permissions](cli-ref/v1/registry/list-ip-permissions.md)

 - [remove-access-binding](cli-ref/v1/registry/remove-access-binding.md)

 - [remove-ip-permissions](cli-ref/v1/registry/remove-ip-permissions.md)

##### scan-policy

 - [Overview](cli-ref/v1/registry/scan-policy/index.md)

 - [create](cli-ref/v1/registry/scan-policy/create.md)

 - [delete](cli-ref/v1/registry/scan-policy/delete.md)

 - [get](cli-ref/v1/registry/scan-policy/get.md)

 - [get-by-registry](cli-ref/v1/registry/scan-policy/get-by-registry.md)

 - [update](cli-ref/v1/registry/scan-policy/update.md)

 - [set-access-bindings](cli-ref/v1/registry/set-access-bindings.md)

 - [set-ip-permissions](cli-ref/v1/registry/set-ip-permissions.md)

 - [update](cli-ref/v1/registry/update.md)

#### tools

 - [Overview](cli-ref/v1/tools/index.md)

##### debian

 - [Overview](cli-ref/v1/tools/debian/index.md)

 - [reindex-packages](cli-ref/v1/tools/debian/reindex-packages.md)

### artifact

 - [Overview](cli-ref/artifact/index.md)

 - [add-access-binding](cli-ref/artifact/add-access-binding.md)

 - [delete](cli-ref/artifact/delete.md)

 - [get](cli-ref/artifact/get.md)

 - [get-by-path](cli-ref/artifact/get-by-path.md)

 - [list](cli-ref/artifact/list.md)

 - [list-access-bindings](cli-ref/artifact/list-access-bindings.md)

 - [remove-access-binding](cli-ref/artifact/remove-access-binding.md)

#### scanner

 - [Overview](cli-ref/artifact/scanner/index.md)

 - [get-last-scan-result](cli-ref/artifact/scanner/get-last-scan-result.md)

 - [get-scan-result](cli-ref/artifact/scanner/get-scan-result.md)

 - [list-scan-results](cli-ref/artifact/scanner/list-scan-results.md)

 - [list-vulnerabilities](cli-ref/artifact/scanner/list-vulnerabilities.md)

 - [scan](cli-ref/artifact/scanner/scan.md)

 - [set-access-bindings](cli-ref/artifact/set-access-bindings.md)

 - [update-access-bindings](cli-ref/artifact/update-access-bindings.md)

 - [upsert](cli-ref/artifact/upsert.md)

 - [configure-docker](cli-ref/configure-docker.md)

 - [create-long-token](cli-ref/create-long-token.md)

### migration

 - [Overview](cli-ref/migration/index.md)

 - [get-cloud-migration-status-dashboard](cli-ref/migration/get-cloud-migration-status-dashboard.md)

 - [get-folder-migration-status-dashboard](cli-ref/migration/get-folder-migration-status-dashboard.md)

 - [start-cloud](cli-ref/migration/start-cloud.md)

 - [start-folder](cli-ref/migration/start-folder.md)

 - [toggle-cloud-redirects](cli-ref/migration/toggle-cloud-redirects.md)

 - [toggle-folder-redirects](cli-ref/migration/toggle-folder-redirects.md)

 - [toggle-registry-redirects](cli-ref/migration/toggle-registry-redirects.md)

### registry

 - [Overview](cli-ref/registry/index.md)

 - [add-access-binding](cli-ref/registry/add-access-binding.md)

 - [add-ip-permissions](cli-ref/registry/add-ip-permissions.md)

 - [create](cli-ref/registry/create.md)

 - [delete](cli-ref/registry/delete.md)

 - [force-delete](cli-ref/registry/force-delete.md)

 - [get](cli-ref/registry/get.md)

#### lifecycle-policy

 - [Overview](cli-ref/registry/lifecycle-policy/index.md)

 - [change-state](cli-ref/registry/lifecycle-policy/change-state.md)

 - [create](cli-ref/registry/lifecycle-policy/create.md)

 - [delete](cli-ref/registry/lifecycle-policy/delete.md)

 - [dry-run](cli-ref/registry/lifecycle-policy/dry-run.md)

 - [get](cli-ref/registry/lifecycle-policy/get.md)

 - [get-dry-run-result](cli-ref/registry/lifecycle-policy/get-dry-run-result.md)

 - [list](cli-ref/registry/lifecycle-policy/list.md)

 - [list-dry-run-artifacts](cli-ref/registry/lifecycle-policy/list-dry-run-artifacts.md)

 - [list-dry-run-results](cli-ref/registry/lifecycle-policy/list-dry-run-results.md)

 - [update](cli-ref/registry/lifecycle-policy/update.md)

 - [list](cli-ref/registry/list.md)

 - [list-access-bindings](cli-ref/registry/list-access-bindings.md)

 - [list-artifacts](cli-ref/registry/list-artifacts.md)

 - [list-ip-permissions](cli-ref/registry/list-ip-permissions.md)

 - [remove-access-binding](cli-ref/registry/remove-access-binding.md)

 - [remove-ip-permissions](cli-ref/registry/remove-ip-permissions.md)

#### scan-policy

 - [Overview](cli-ref/registry/scan-policy/index.md)

 - [create](cli-ref/registry/scan-policy/create.md)

 - [delete](cli-ref/registry/scan-policy/delete.md)

 - [get](cli-ref/registry/scan-policy/get.md)

 - [get-by-registry](cli-ref/registry/scan-policy/get-by-registry.md)

 - [update](cli-ref/registry/scan-policy/update.md)

 - [set-access-bindings](cli-ref/registry/set-access-bindings.md)

 - [set-ip-permissions](cli-ref/registry/set-ip-permissions.md)

 - [update](cli-ref/registry/update.md)

### tools

 - [Overview](cli-ref/tools/index.md)

#### debian

 - [Overview](cli-ref/tools/debian/index.md)

 - [reindex-packages](cli-ref/tools/debian/reindex-packages.md)

 - [Справочник Terraform](tf-ref.md)

## Справочник API

 - [Аутентификация в API](api-ref/authentication.md)

### gRPC (англ.)

 - [Overview](api-ref/grpc/index.md)

#### Artifact

 - [Overview](api-ref/grpc/Artifact/index.md)

 - [Get](api-ref/grpc/Artifact/get.md)

 - [GetByPath](api-ref/grpc/Artifact/getByPath.md)

 - [List](api-ref/grpc/Artifact/list.md)

 - [Delete](api-ref/grpc/Artifact/delete.md)

 - [ListAccessBindings](api-ref/grpc/Artifact/listAccessBindings.md)

 - [SetAccessBindings](api-ref/grpc/Artifact/setAccessBindings.md)

 - [UpdateAccessBindings](api-ref/grpc/Artifact/updateAccessBindings.md)

 - [UpsertFolder](api-ref/grpc/Artifact/upsertFolder.md)

#### LifecyclePolicy

 - [Overview](api-ref/grpc/LifecyclePolicy/index.md)

 - [Create](api-ref/grpc/LifecyclePolicy/create.md)

 - [Update](api-ref/grpc/LifecyclePolicy/update.md)

 - [Delete](api-ref/grpc/LifecyclePolicy/delete.md)

 - [Get](api-ref/grpc/LifecyclePolicy/get.md)

 - [List](api-ref/grpc/LifecyclePolicy/list.md)

 - [ChangeState](api-ref/grpc/LifecyclePolicy/changeState.md)

 - [DryRun](api-ref/grpc/LifecyclePolicy/dryRun.md)

 - [GetDryRunResult](api-ref/grpc/LifecyclePolicy/getDryRunResult.md)

 - [ListDryRunResults](api-ref/grpc/LifecyclePolicy/listDryRunResults.md)

 - [ListDryRunArtifacts](api-ref/grpc/LifecyclePolicy/listDryRunArtifacts.md)

#### Migration

 - [Overview](api-ref/grpc/Migration/index.md)

 - [StartCloud](api-ref/grpc/Migration/startCloud.md)

 - [StartFolder](api-ref/grpc/Migration/startFolder.md)

 - [GetCloudMigrationStatusDashboard](api-ref/grpc/Migration/getCloudMigrationStatusDashboard.md)

 - [GetFolderMigrationStatusDashboard](api-ref/grpc/Migration/getFolderMigrationStatusDashboard.md)

 - [ToggleRegistryRedirects](api-ref/grpc/Migration/toggleRegistryRedirects.md)

 - [ToggleFolderRedirects](api-ref/grpc/Migration/toggleFolderRedirects.md)

 - [ToggleCloudRedirects](api-ref/grpc/Migration/toggleCloudRedirects.md)

#### Operation

 - [Overview](api-ref/grpc/Operation/index.md)

 - [Get](api-ref/grpc/Operation/get.md)

 - [Cancel](api-ref/grpc/Operation/cancel.md)

#### Registry

 - [Overview](api-ref/grpc/Registry/index.md)

 - [Get](api-ref/grpc/Registry/get.md)

 - [List](api-ref/grpc/Registry/list.md)

 - [Create](api-ref/grpc/Registry/create.md)

 - [Update](api-ref/grpc/Registry/update.md)

 - [Delete](api-ref/grpc/Registry/delete.md)

 - [ForceDelete](api-ref/grpc/Registry/forceDelete.md)

 - [ListAccessBindings](api-ref/grpc/Registry/listAccessBindings.md)

 - [SetAccessBindings](api-ref/grpc/Registry/setAccessBindings.md)

 - [UpdateAccessBindings](api-ref/grpc/Registry/updateAccessBindings.md)

 - [ListIpPermissions](api-ref/grpc/Registry/listIpPermissions.md)

 - [SetIpPermissions](api-ref/grpc/Registry/setIpPermissions.md)

 - [UpdateIpPermissions](api-ref/grpc/Registry/updateIpPermissions.md)

 - [ListArtifacts](api-ref/grpc/Registry/listArtifacts.md)

#### Scanner

 - [Overview](api-ref/grpc/Scanner/index.md)

 - [Scan](api-ref/grpc/Scanner/scan.md)

 - [Get](api-ref/grpc/Scanner/get.md)

 - [GetLast](api-ref/grpc/Scanner/getLast.md)

 - [List](api-ref/grpc/Scanner/list.md)

 - [ListVulnerabilities](api-ref/grpc/Scanner/listVulnerabilities.md)

#### ScanPolicy

 - [Overview](api-ref/grpc/ScanPolicy/index.md)

 - [Get](api-ref/grpc/ScanPolicy/get.md)

 - [GetByRegistry](api-ref/grpc/ScanPolicy/getByRegistry.md)

 - [Create](api-ref/grpc/ScanPolicy/create.md)

 - [Update](api-ref/grpc/ScanPolicy/update.md)

 - [Delete](api-ref/grpc/ScanPolicy/delete.md)

#### Yandex Cloud Registry Domains API

 - [Overview](domain/api-ref/grpc/index.md)

##### Debian

 - [Overview](domain/api-ref/grpc/Debian/index.md)

 - [ReindexPackages](domain/api-ref/grpc/Debian/reindexPackages.md)

##### Operation

 - [Overview](domain/api-ref/grpc/Operation/index.md)

 - [Get](domain/api-ref/grpc/Operation/get.md)

 - [Cancel](domain/api-ref/grpc/Operation/cancel.md)

### REST (англ.)

 - [Overview](api-ref/index.md)

#### Artifact

 - [Overview](api-ref/Artifact/index.md)

 - [Get](api-ref/Artifact/get.md)

 - [GetByPath](api-ref/Artifact/getByPath.md)

 - [List](api-ref/Artifact/list.md)

 - [Delete](api-ref/Artifact/delete.md)

 - [ListAccessBindings](api-ref/Artifact/listAccessBindings.md)

 - [SetAccessBindings](api-ref/Artifact/setAccessBindings.md)

 - [UpdateAccessBindings](api-ref/Artifact/updateAccessBindings.md)

 - [UpsertFolder](api-ref/Artifact/upsertFolder.md)

#### LifecyclePolicy

 - [Overview](api-ref/LifecyclePolicy/index.md)

 - [Create](api-ref/LifecyclePolicy/create.md)

 - [Update](api-ref/LifecyclePolicy/update.md)

 - [Delete](api-ref/LifecyclePolicy/delete.md)

 - [Get](api-ref/LifecyclePolicy/get.md)

 - [List](api-ref/LifecyclePolicy/list.md)

 - [ChangeState](api-ref/LifecyclePolicy/changeState.md)

 - [DryRun](api-ref/LifecyclePolicy/dryRun.md)

 - [GetDryRunResult](api-ref/LifecyclePolicy/getDryRunResult.md)

 - [ListDryRunResults](api-ref/LifecyclePolicy/listDryRunResults.md)

 - [ListDryRunArtifacts](api-ref/LifecyclePolicy/listDryRunArtifacts.md)

#### Operation

 - [Overview](api-ref/Operation/index.md)

 - [Get](api-ref/Operation/get.md)

 - [Cancel](api-ref/Operation/cancel.md)

#### Registry

 - [Overview](api-ref/Registry/index.md)

 - [Get](api-ref/Registry/get.md)

 - [List](api-ref/Registry/list.md)

 - [Create](api-ref/Registry/create.md)

 - [Update](api-ref/Registry/update.md)

 - [Delete](api-ref/Registry/delete.md)

 - [ForceDelete](api-ref/Registry/forceDelete.md)

 - [ListAccessBindings](api-ref/Registry/listAccessBindings.md)

 - [SetAccessBindings](api-ref/Registry/setAccessBindings.md)

 - [UpdateAccessBindings](api-ref/Registry/updateAccessBindings.md)

 - [ListIpPermissions](api-ref/Registry/listIpPermissions.md)

 - [SetIpPermissions](api-ref/Registry/setIpPermissions.md)

 - [UpdateIpPermissions](api-ref/Registry/updateIpPermissions.md)

 - [ListArtifacts](api-ref/Registry/listArtifacts.md)

#### ScanPolicy

 - [Overview](api-ref/ScanPolicy/index.md)

 - [Get](api-ref/ScanPolicy/get.md)

 - [GetByRegistry](api-ref/ScanPolicy/getByRegistry.md)

 - [Create](api-ref/ScanPolicy/create.md)

 - [Update](api-ref/ScanPolicy/update.md)

 - [Delete](api-ref/ScanPolicy/delete.md)

#### Yandex Cloud Registry Domains API

 - [Overview](domain/api-ref/index.md)

##### Debian

 - [Overview](domain/api-ref/Debian/index.md)

 - [ReindexPackages](domain/api-ref/Debian/reindexPackages.md)

##### Operation

 - [Overview](domain/api-ref/Operation/index.md)

 - [Get](domain/api-ref/Operation/get.md)

 - [Cancel](domain/api-ref/Operation/cancel.md)

 - [Справочник метрик](metrics.md)

 - [Аудитные логи Audit Trails](at-ref.md)