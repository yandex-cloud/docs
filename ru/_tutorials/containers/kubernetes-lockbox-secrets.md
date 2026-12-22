Инструмент [External Secrets Operator](https://external-secrets.io/latest/provider/yandex-lockbox/) позволяет настроить синхронизацию секретов [{{ lockbox-name }}](../../lockbox/) с [секретами](../../managed-kubernetes/concepts/encryption.md) [кластера {{ managed-k8s-full-name }}](../../managed-kubernetes/concepts/index.md#kubernetes-cluster).

Существует [несколько схем интеграции](https://external-secrets.io/latest/guides/multi-tenancy/) {{ lockbox-name }} с сервисом {{ managed-k8s-name }}. Далее в качестве примера используется схема [ESO as a Service](https://external-secrets.io/latest/guides/multi-tenancy/#eso-as-a-service):

![image](../../_assets/managed-kubernetes/mks-lockbox-eso.svg)

Чтобы настроить синхронизацию секретов:
1. [Установите External Secrets Operator и настройте {{ lockbox-name }}](#install-eso-lockbox).
1. [Настройте кластер {{ managed-k8s-name }}](#configure-k8s).
1. [Создайте External Secret](#create-es).

Если созданные ресурсы вам больше не нужны, [удалите их](#clear-out).

Также инфраструктуру для синхронизации секретов {{ lockbox-name }} с секретами кластера {{ managed-k8s-name }} можно развернуть через {{ TF }} с помощью готового файла конфигурации. Подробнее в подразделе [Создайте инфраструктуру](#deploy-infrastructure) на вкладке {{ TF }}.

## Перед началом работы {#before-you-begin}

{% include [before-you-begin](../_tutorials_includes/before-you-begin.md) %}

### Необходимые платные ресурсы {#paid-resources}

* Мастер {{ managed-k8s-name }} ([тарифы {{ managed-k8s-name }}](../../managed-kubernetes/pricing.md)).
* Узлы кластера {{ managed-k8s-name }}: использование вычислительных ресурсов и хранилища ([тарифы {{ compute-full-name }}](../../compute/pricing.md)).
* Публичные IP-адреса для мастера и узлов кластера {{ managed-k8s-name }}, если для них включен публичный доступ ([тарифы {{ vpc-full-name }}](../../vpc/pricing.md#prices-public-ip)).
* Секрет {{ lockbox-name }}: количество хранимых версий секрета и запросы к ним ([тарифы {{ lockbox-name }}](../../lockbox/pricing.md)).

### Создайте инфраструктуру {#deploy-infrastructure}

{% list tabs group=instructions %}

- Вручную {#manual}

  1. Если у вас еще нет [сети](../../vpc/concepts/network.md#network), [создайте ее](../../vpc/operations/network-create.md).
  1. Если у вас еще нет [подсетей](../../vpc/concepts/network.md#subnet), [создайте их](../../vpc/operations/subnet-create.md) в [зонах доступности](../../overview/concepts/geo-scope.md), где будут созданы кластер {{ managed-k8s-name }} и группа узлов.
  1. [Создайте сервисные аккаунты](../../iam/operations/sa/create.md):
     * [Сервисный аккаунт](../../iam/concepts/users/service-accounts.md) для ресурсов {{ k8s }} с [ролями](../../iam/concepts/access-control/roles.md) `k8s.clusters.agent` и `vpc.publicAdmin` на [каталог](../../resource-manager/concepts/resources-hierarchy.md#folder), в котором создается кластер {{ managed-k8s-name }}.
     * Сервисный аккаунт для узлов {{ managed-k8s-name }} с ролью [container-registry.images.puller](../../container-registry/security/index.md#container-registry-images-puller) на каталог с [реестром](../../container-registry/concepts/registry.md) [Docker-образов](../../container-registry/concepts/docker-image.md). От его имени узлы {{ managed-k8s-name }} будут скачивать из реестра необходимые Docker-образы.

     {% note tip %}

     Вы можете использовать один и тот же сервисный аккаунт для всех операций.

     {% endnote %}

  1. {% include [configure-sg-manual](../../_includes/managed-kubernetes/security-groups/configure-sg-manual-lvl3.md) %}

        {% include [sg-common-warning](../../_includes/managed-kubernetes/security-groups/sg-common-warning.md) %}

  1. [Создайте кластер {{ managed-k8s-name }}](../../managed-kubernetes/operations/kubernetes-cluster/kubernetes-cluster-create.md#kubernetes-cluster-create) и [группу узлов](../../managed-kubernetes/operations/node-group/node-group-create.md). При создании кластера {{ managed-k8s-name }} укажите ранее созданные сервисные аккаунты для ресурсов и узлов и группы безопасности.

  1. [Создайте секрет](../../lockbox/operations/secret-create.md) {{ lockbox-name }} со следующими параметрами:
     * **{{ ui-key.yacloud.common.name }}** — `lockbox-secret`.
     * **{{ ui-key.yacloud.lockbox.SecretVersionsList.label_key }}** — введите неконфиденциальный идентификатор `password`.
     * **{{ ui-key.yacloud.lockbox.SecretVersionsList.label_value }}** — введите конфиденциальные данные для хранения `p@$$w0rd`.

     Сохраните идентификатор секрета — он понадобится в дальнейшем.

- {{ TF }} {#tf}


  1. {% include [terraform-install-without-setting](../../_includes/mdb/terraform/install-without-setting.md) %}
  1. {% include [terraform-authentication](../../_includes/mdb/terraform/authentication.md) %}
  1. {% include [terraform-setting](../../_includes/mdb/terraform/setting.md) %}
  1. {% include [terraform-configure-provider](../../_includes/mdb/terraform/configure-provider.md) %}
  1. Скачайте в ту же рабочую директорию файл конфигурации кластера {{ managed-k8s-name }} [k8s-cluster-and-lockbox.tf](https://github.com/yandex-cloud-examples/yc-mk8s-lockbox/blob/main/k8s-cluster-and-lockbox.tf).

     В этом файле описаны:
     * [Сеть](../../vpc/concepts/network.md#network).
     * [Подсеть](../../vpc/concepts/network.md#subnet).
     * Секрет {{ lockbox-name }}.
     * Кластер {{ managed-k8s-name }}.
     * [Сервисный аккаунт](../../iam/concepts/users/service-accounts.md) для ресурсов и узлов {{ managed-k8s-name }}.
     * {% include [configure-sg-terraform](../../_includes/managed-kubernetes/security-groups/configure-sg-tf-lvl3.md) %}

        {% include [sg-common-warning](../../_includes/managed-kubernetes/security-groups/sg-common-warning.md) %}

  1. Укажите в файле конфигурации:
     * [Идентификатор каталога](../../resource-manager/operations/folder/get-id.md).
     * [Версию {{ k8s }}](../../managed-kubernetes/concepts/release-channels-and-updates.md) для кластера {{ managed-k8s-name }} и групп узлов.
     * Имя сервисного аккаунта для ресурсов и узлов {{ managed-k8s-name }}.
  1. Проверьте корректность файлов конфигурации {{ TF }} с помощью команды:

     ```bash
     terraform validate
     ```

     Если в файлах конфигурации есть ошибки, {{ TF }} на них укажет.
  1. Создайте необходимую инфраструктуру:

     {% include [terraform-apply](../../_includes/mdb/terraform/apply.md) %}

     {% include [explore-resources](../../_includes/mdb/terraform/explore-resources.md) %}

  1. Сохраните выведенный в терминале идентификатор созданного секрета — он понадобится в дальнейшем.

{% endlist %}

### Настройте окружение {#environment-set-up}

1. {% include [cli-install](../../_includes/cli-install.md) %}

   {% include [default-catalogue](../../_includes/default-catalogue.md) %}

1. Установите утилиту `jq` по [инструкции на официальном сайте](https://jqlang.github.io/jq/download/).

1. {% include [Install and configure kubectl](../../_includes/managed-kubernetes/kubectl-install.md) %}

## Установите External Secrets Operator и настройте {{ lockbox-full-name }} {#install-eso-lockbox}

1. Установите [External Secrets Operator](/marketplace/products/yc/external-secrets) по инструкции [Установка External Secrets Operator](../../managed-kubernetes/operations/applications/external-secrets-operator.md).
1. [Назначьте сервисному аккаунту](../../lockbox/operations/secret-access.md), который вы создали при установке External Secrets Operator, роль `lockbox.payloadViewer` на [созданный ранее](#deploy-infrastructure) секрет `lockbox-secret`.

## Настройте кластер {{ managed-k8s-name }} {#configure-k8s}

1. Создайте [пространство имен](../../managed-kubernetes/concepts/index.md#namespace) `ns`, в котором будут размещены объекты External Secrets Operator:

   ```bash
   kubectl create namespace ns
   ```

1. Создайте секрет `yc-auth` с ключом `sa-key.json`, который вы создали при [установке](#install-eso-lockbox) External Secrets Operator:

   ```bash
   kubectl --namespace ns create secret generic yc-auth \
     --from-file=authorized-key=sa-key.json
   ```

1. Создайте хранилище секретов [SecretStore](https://external-secrets.io/latest/api/secretstore/), содержащее секрет `yc-auth`:


   Сохраните следующее содержимое в файл `secret-store.yaml`:

   ```yaml
   apiVersion: external-secrets.io/v1
   kind: SecretStore
   metadata:
     name: secret-store
   spec:
     provider:
       yandexlockbox:
         auth:
           authorizedKeySecretRef:
             name: yc-auth
             key: authorized-key
   ```

   Где:
   * `authorizedKeySecretRef.name` — имя секрета `yc-auth`, в котором хранится содержимое файла `sa-key.json`.
   * `authorizedKeySecretRef.key` — имя ключа секрета `yc-auth`, в котором хранится содержимое файла `sa-key.json`.

   Примените манифест:

   ```bash
   kubectl --namespace ns apply -f secret-store.yaml
   ```


## Создайте External Secret {#create-es}

1. Создайте объект [ExternalSecret](https://external-secrets.io/latest/api/externalsecret/), указывающий на секрет `lockbox-secret` в хранилище `secret-store`. Сохраните следующее содержимое в файл `external-secret.yaml`:

   ```yaml
   apiVersion: external-secrets.io/v1
   kind: ExternalSecret
   metadata:
     name: external-secret
   spec:
     refreshInterval: 1h
     secretStoreRef:
       name: secret-store
       kind: SecretStore
     target:
       name: k8s-secret
     data:
     - secretKey: password
       remoteRef:
         key: <идентификатор_секрета>
         property: password
   ```

   Где:
   * `refreshInterval` — интервал синхронизации секрета.
   * `secretKey` — имя ключа, по которому значение секрета {{ lockbox-name }} будет записано в секрет `k8s-secret`.
   * `remoteRef.key` — идентификатор [созданного ранее](#deploy-infrastructure) секрета {{ lockbox-name }} `lockbox-secret`.
   * `remoteRef.property` — ключ секрета {{ lockbox-name }}, значение которого будет синхронизировано.
   * `spec.target.name` — имя нового секрета: `k8s-secret`. External Secrets Operator создаст этот секрет и поместит в него параметры секрета `lockbox-secret`.

   Примените манифест:

   ```bash
   kubectl --namespace ns apply -f external-secret.yaml
   ```
1. Убедитесь, что новый секрет `k8s-secret` содержит значение секрета `lockbox-secret`. Получите закодированное в base64 значение ключа `password`:

   ```bash
   kubectl --namespace ns get secret k8s-secret \
     --output=jsonpath='{.data.password}'
   ```

   Декодируйте полученное значение из base64:

   {% list tabs %}

   - Linux {#linux}

      ```bash
      echo '<закодированное_значение>' | base64 --decode
      ```

   - Windows (PowerShell) {#windows}

      ```powershell
      [Text.Encoding]::UTF8.GetString([Convert]::FromBase64String('<закодированное_значение>'))
      ```

   {% endlist %}

   После декодирования вы получите значение ключа `password` секрета `lockbox-secret`:

   ```text
   p@$$w0rd
   ```

## Удалите созданные ресурсы {#clear-out}

Удалите ресурсы, которые вы больше не будете использовать, чтобы за них не списывалась плата:

{% list tabs group=instructions %}

- Вручную {#manual}

  1. [Удалите кластер {{ managed-k8s-name }}](../../managed-kubernetes/operations/kubernetes-cluster/kubernetes-cluster-delete.md).
  1. Если вы зарезервировали для кластера {{ managed-k8s-name }} [публичный статический IP-адрес](../../vpc/concepts/address.md#public-addresses), [удалите его](../../vpc/operations/address-delete.md).
  1. [Удалите секрет](../../lockbox/operations/secret-delete.md) `lockbox-secret`.

- {{ TF }} {#tf}

  {% include [terraform-clear-out](../../_includes/mdb/terraform/clear-out.md) %}

{% endlist %}
