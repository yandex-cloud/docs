[Документация Yandex Cloud](../../index.md) > [Практические руководства](../index.md) > [Контейнерная инфраструктура](index.md) > Managed Service for Kubernetes > Создание нового Kubernetes-проекта

# Создание нового Kubernetes-проекта в Yandex Managed Service for Kubernetes


В этой статье описан запуск нового Kubernetes-проекта в Yandex Cloud. Приложение из [Yandex Container Registry](../../container-registry/index.md) будет развернуто в [кластере Managed Service for Kubernetes](../../managed-kubernetes/concepts/index.md#kubernetes-cluster) и опубликовано в интернете через Ingress-контроллер [Yandex Application Load Balancer](../../application-load-balancer/index.md).

{% note tip %}

Вместо ALB Ingress-контроллера и Gateway API рекомендуется использовать новый контроллер [Yandex Cloud Gwin](../../application-load-balancer/tools/gwin/index.md).

{% endnote %}

Если вам нужно создать кластер Managed Service for Kubernetes без доступа в интернет, обратитесь к разделу [Создание и настройка кластера Managed Service for Kubernetes без доступа в интернет](k8s-cluster-with-no-internet.md).

Чтобы запустить приложение:

1. [Создайте сервисные аккаунты](#create-sa).
1. [Создайте группы безопасности](#create-sg).
1. [Подготовьте ресурсы Kubernetes](#create-k8s-res).
1. [Подключитесь к кластеру Managed Service for Kubernetes](#cluster-connect).
1. [Подготовьте ресурсы Cloud Registry](#create-cloud-registry-res).
1. [Установите Application Load Balancer](#setup-alb).
1. [Создайте балансировщик нагрузки](#create-ingress).

Если созданные ресурсы вам больше не нужны, [удалите их](#clear-out).


## Необходимые платные ресурсы {#paid-resources}

* Публичные DNS-запросы и зоны DNS ([тарифы Yandex Cloud DNS](../../dns/pricing.md)).
* Мастер Managed Service for Kubernetes ([тарифы Managed Service for Kubernetes](../../managed-kubernetes/pricing.md)).
* Узлы кластера Managed Service for Kubernetes: использование вычислительных ресурсов и хранилища ([тарифы Yandex Compute Cloud](../../compute/pricing.md)).
* Каждый активный L7-балансировщик: использование вычислительных ресурсов ([тарифы Application Load Balancer](../../application-load-balancer/pricing.md)).
* Сервис Cloud Registry: хранение созданных Docker-образов и исходящий трафик ([тарифы Cloud Registry](../../cloud-registry/pricing.md)).
* Публичные IP-адреса ([тарифы Yandex Virtual Private Cloud](../../vpc/pricing.md#prices-public-ip)).


## Перед началом работы {#before-you-begin}

1. Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../cli/quickstart.md#install).

   По умолчанию используется каталог, указанный при [создании](../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
   
   Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

1. Установите [утилиту потоковой обработки JSON-файлов](https://jqlang.github.io/jq/) `jq`:

   ```bash
   sudo apt update && sudo apt install jq
   ```

### Создайте сеть и подсеть {#create-network}

1. [Создайте сеть](../../vpc/operations/network-create.md) с именем `yc-auto-network`:

   ```bash
   yc vpc network create --name yc-auto-network
   ```

1. [Создайте подсеть](../../vpc/operations/subnet-create.md) в [зоне доступности](../../overview/concepts/geo-scope.md) `ru-central1-a`:

   ```bash
   yc vpc subnet create \
     --name yc-auto-subnet-0 \
     --network-name yc-auto-network \
     --range 192.168.1.0/24 \
     --zone ru-central1-a
   ```

{% note warning %}

Не изменяйте и не удаляйте ресурсы Virtual Private Cloud, которые используются кластером Managed Service for Kubernetes. Это может привести к некорректной работе кластера и невозможности его последующего удаления.

{% endnote %}

### Зарегистрируйте доменную зону и добавьте сертификат {#register-domain}

1. [Зарегистрируйте публичную доменную зону и делегируйте домен](../../dns/operations/zone-create-public.md).

   Если зона уже настроена, используйте ее и не создавайте дубликат.

1. Если у вас уже есть [сертификат](../../certificate-manager/concepts/index.md#types) для [доменной зоны](../../dns/concepts/dns-zone.md), [добавьте сведения о нем](../../certificate-manager/operations/import/cert-create.md) в сервис [Yandex Certificate Manager](../../certificate-manager/index.md).

   Если нужен новый сертификат, [запросите его](../../certificate-manager/operations/managed/cert-create.md) у Let's Encrypt или [НУЦ Минцифры](../../certificate-manager/concepts/managed-certificate.md#providers). [Подтвердите права на домен](../../certificate-manager/operations/managed/cert-validate.md) и дождитесь статуса `Issued`.

1. Получите идентификатор сертификата:

   ```bash
   yc certificate-manager certificate list
   ```

   Результат:

   ```text
   +-----------------+-------+----------------+---------------------+----------+--------+
   |       ID        | NAME  |    DOMAINS     |      NOT AFTER      |   TYPE   | STATUS |
   +-----------------+-------+----------------+---------------------+----------+--------+
   | <идентификатор> | <имя> | <доменное_имя> | 2022-04-06 17:19:37 | IMPORTED | ISSUED |
   +-----------------+-------+----------------+---------------------+----------+--------+
   ```

## Создайте сервисные аккаунты {#create-sa}

Для работы кластера Managed Service for Kubernetes и [балансировщика нагрузки](../../application-load-balancer/concepts/application-load-balancer.md) нужны [сервисные аккаунты](../../iam/concepts/users/service-accounts.md):
* Сервисный аккаунт с [ролями](../../managed-kubernetes/security/index.md#yc-api) `k8s.clusters.agent` и `vpc.publicAdmin` на [каталог](../../resource-manager/concepts/resources-hierarchy.md#folder), в котором создается кластер Managed Service for Kubernetes. От имени этого сервисного аккаунта будут создаваться ресурсы, необходимые кластеру Managed Service for Kubernetes.
* Сервисный аккаунт с ролью [`cloud-registry.artifacts.puller`](../../cloud-registry/security/index.md#cloud-registry-artifacts-puller) на [реестр](../../cloud-registry/concepts/registry.md) [Docker-образов](../../cloud-registry/concepts/artifacts/docker.md). От имени этого сервисного аккаунта [узлы](../../managed-kubernetes/concepts/index.md#node-group) будут скачивать из реестра необходимые Docker-образы.
* Для работы Ingress-контроллера Application Load Balancer, с ролями:
  * [alb.editor](../../application-load-balancer/security/index.md#alb-editor) — для создания необходимых ресурсов.
  * [vpc.publicAdmin](../../vpc/security/index.md#vpc-public-admin) — для управления [внешней связностью](../../vpc/security/index.md#roles-list).
  * [certificate-manager.certificates.downloader](../../certificate-manager/security/index.md#certificate-manager-certificates-downloader) — для работы с сертификатами, зарегистрированными в сервисе [Certificate Manager](../../certificate-manager/index.md).
  * [compute.viewer](../../compute/security/index.md#compute-viewer) — для использования узлов кластера Managed Service for Kubernetes в [целевых группах](../../application-load-balancer/concepts/target-group.md) балансировщика нагрузки.

### Сервисный аккаунт для ресурсов {#res-sa}

Чтобы создать сервисный аккаунт, от имени которого будут создаваться ресурсы, необходимые кластеру Managed Service for Kubernetes:
1. Запишите в переменную идентификатор каталога из конфигурации вашего профиля Yandex Cloud CLI:

   {% list tabs group=programming_language %}

   - Bash {#bash}

     ```bash
     FOLDER_ID=$(yc config get folder-id)
     ```

   - PowerShell {#powershell}

     ```shell script
     $FOLDER_ID = yc config get folder-id
     ```

   {% endlist %}

1. Создайте сервисный аккаунт:

   {% list tabs group=programming_language %}

   - Bash {#bash}

     ```bash
     yc iam service-account create --name k8s-res-sa-$FOLDER_ID
     ```

   - PowerShell {#powershell}

     ```shell script
     yc iam service-account create --name k8s-res-sa-$FOLDER_ID
     ```

   {% endlist %}

1. Запишите в переменную идентификатор сервисного аккаунта:

   {% list tabs group=programming_language %}

   - Bash {#bash}

     ```bash
     RES_SA_ID=$(yc iam service-account get --name k8s-res-sa-$FOLDER_ID --format json | jq .id -r)
     ```

   - PowerShell {#powershell}

     ```shell script
     $RES_SA_ID = (yc iam service-account get --name k8s-res-sa-$FOLDER_ID --format json | ConvertFrom-Json).id
     ```

   {% endlist %}

1. Назначьте сервисному аккаунту роль [editor](../../iam/roles-reference.md#editor) на каталог:

   ```bash
   yc resource-manager folder add-access-binding \
     --id $FOLDER_ID \
     --role editor \
     --subject serviceAccount:$RES_SA_ID
   ```

### Сервисный аккаунт для узлов {#node-sa}

Чтобы создать сервисный аккаунт, от имени которого узлы будут скачивать из реестра необходимые Docker-образы.
1. Запишите в переменную идентификатор каталога из конфигурации вашего профиля Yandex Cloud CLI:

   {% list tabs group=programming_language %}

   - Bash {#bash}

     ```bash
     FOLDER_ID=$(yc config get folder-id)
     ```

   - PowerShell {#powershell}

     ```shell script
     $FOLDER_ID = yc config get folder-id
     ```

   {% endlist %}

1. Создайте сервисный аккаунт:

   {% list tabs group=programming_language %}

   - Bash {#bash}

     ```bash
     yc iam service-account create --name k8s-node-sa-$FOLDER_ID
     ```

   - PowerShell {#powershell}

     ```shell script
     yc iam service-account create --name k8s-node-sa-$FOLDER_ID
     ```

   {% endlist %}

1. Запишите в переменную идентификатор сервисного аккаунта:

   {% list tabs group=programming_language %}

   - Bash {#bash}

     ```bash
     NODE_SA_ID=$(yc iam service-account get --name k8s-node-sa-$FOLDER_ID --format json | jq .id -r)
     ```

   - PowerShell {#powershell}

     ```shell script
     $NODE_SA_ID = (yc iam service-account get --name k8s-node-sa-$FOLDER_ID --format json | ConvertFrom-Json).id
     ```

   {% endlist %}


### Сервисный аккаунт, необходимый для работы Application Load Balancer Ingress-контроллера {#ic-sa}

1. Запишите в переменную идентификатор каталога из конфигурации вашего профиля Yandex Cloud CLI:

   {% list tabs group=programming_language %}

   - Bash {#bash}

     ```bash
     FOLDER_ID=$(yc config get folder-id)
     ```

   - PowerShell {#powershell}

     ```shell script
     $FOLDER_ID = yc config get folder-id
     ```

   {% endlist %}

1. Создайте сервисный аккаунт:

   {% list tabs group=programming_language %}

   - Bash {#bash}

     ```bash
     yc iam service-account create --name k8s-ic-sa-$FOLDER_ID
     ```

   - PowerShell {#powershell}

     ```shell script
     yc iam service-account create --name k8s-ic-sa-$FOLDER_ID
     ```

   {% endlist %}

1. Запишите в переменную идентификатор сервисного аккаунта:

   {% list tabs group=programming_language %}

   - Bash {#bash}

     ```bash
     IC_SA_ID=$(yc iam service-account get --name k8s-ic-sa-$FOLDER_ID --format json | jq .id -r)
     ```

   - PowerShell {#powershell}

     ```shell script
     $IC_SA_ID = (yc iam service-account get --name k8s-ic-sa-$FOLDER_ID --format json | ConvertFrom-Json).id
     ```

   {% endlist %}

1. Назначьте сервисному аккаунту роли на каталог:
   * [alb.editor](../../application-load-balancer/security/index.md#alb-editor).
   * [vpc.publicAdmin](../../vpc/security/index.md#vpc-public-admin).
   * [certificate-manager.certificates.downloader](../../certificate-manager/security/index.md#certificate-manager-certificates-downloader).
   * [compute.viewer](../../compute/security/index.md#compute-viewer).

   ```bash
   yc resource-manager folder add-access-binding \
     --id $FOLDER_ID \
     --role alb.editor \
     --role vpc.publicAdmin \
     --role certificate-manager.certificates.downloader \
     --role compute.viewer \
     --subject serviceAccount:$IC_SA_ID
   ```

1. Создайте для сервисного аккаунта [авторизованный ключ](../../iam/concepts/authorization/access-key.md) и сохраните в файл `sa-key.json`:

   ```bash
   yc iam key create \
     --service-account-id $IC_SA_ID \
     --output sa-key.json
   ```

## Создайте группы безопасности {#create-sg}

[Создайте группы безопасности](../../managed-kubernetes/operations/connect/security-groups.md) для кластера Managed Service for Kubernetes и входящих в него групп узлов.

Для доступа к Cloud Registry в группе безопасности узлов [добавьте правило](../../managed-kubernetes/operations/connect/security-groups.md#rules-internal-nodegroup) для исходящего трафика, разрешающее узлам подключаться к внешним ресурсам.

Также [настройте](../../application-load-balancer/tools/k8s-ingress-controller/security-groups.md) группы безопасности, необходимые для работы Application Load Balancer.

{% note warning %}

От настройки групп безопасности зависит работоспособность и доступность кластера, а также запущенных в нем сервисов и приложений.

{% endnote %}

## Подготовьте ресурсы Kubernetes {#create-k8s-res}

## Подготовьте ресурсы Kubernetes {#create-k8s-res}

### Создайте кластер Managed Service for Kubernetes {#create-cluster}

{% note tip %}

В данном примере используются базовые параметры кластера. Часть настроек, например выбор [Container Network Interface](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/network-plugins/), [шифрование секретов](../../managed-kubernetes/concepts/encryption.md#k8s-secrets-encryption) с помощью Yandex Key Management Service и ряд других, нельзя изменить после создания кластера. Рекомендуем ознакомиться с подробной [инструкцией по созданию кластера Managed Service for Kubernetes](../../managed-kubernetes/operations/kubernetes-cluster/kubernetes-cluster-create.md#kubernetes-cluster-create).

{% endnote %}

Создайте [кластер Managed Service for Kubernetes](../../managed-kubernetes/concepts/index.md#kubernetes-cluster) и укажите ранее созданные [сервисные аккаунты](../../iam/concepts/users/service-accounts.md) в параметрах `--service-account-id` и `--node-service-account-id`, и группы безопасности в параметре `--security-group-ids`.

{% list tabs group=programming_language %}

- Bash {#bash}

  Выполните команду:

  ```bash
  yc managed-kubernetes cluster create \
    --name k8s-demo \
    --network-name yc-auto-network \
    --zone ru-central1-a \
    --subnet-name yc-auto-subnet-0 \
    --public-ip \
    --service-account-id $RES_SA_ID \
    --node-service-account-id $NODE_SA_ID \
    --security-group-ids <идентификаторы_групп_безопасности>
  ```

- PowerShell {#powershell}

  Выполните команду:

  ```shell script
  yc managed-kubernetes cluster create `
    --name k8s-demo `
    --network-name yc-auto-network `
    --zone ru-central1-a `
    --subnet-name yc-auto-subnet-0 `
    --public-ip `
    --service-account-id $RES_SA_ID `
    --node-service-account-id $NODE_SA_ID `
    --security-group-ids <идентификаторы_групп_безопасности>
  ```

{% endlist %}

### Создайте группу узлов Managed Service for Kubernetes {#create-node-groups}

{% note warning %}

Для доступа узлов кластера к реестрам Docker-образов, включая Cloud Registry, узлам должен быть назначен публичный IP-адрес. Либо в подсети узлов должен быть настроен [NAT-шлюз](../../vpc/operations/create-nat-gateway.md) или [NAT-инстанс](../../vpc/tutorials/nat-instance/index.md).

Подробнее в разделе [Доступ в интернет для рабочих узлов кластера](../../managed-kubernetes/concepts/network.md#nodes-internet).

{% endnote %}

1. Проверьте, что создание кластера Managed Service for Kubernetes успешно завершено.
   1. В [консоли управления](https://console.yandex.cloud) выберите [каталог](../../resource-manager/concepts/resources-hierarchy.md#folder), в котором был создан кластер Managed Service for Kubernetes.
   1. Перейдите в сервис **Managed Service for&nbsp;Kubernetes**.
   1. Проверьте, что кластер Managed Service for Kubernetes успешно создан:
      * В столбце **Статус** должно быть указано `Running`.
      * В столбце **Состояние** должно быть указано `Healthy`.
1. Создайте [группу узлов Managed Service for Kubernetes](../../managed-kubernetes/concepts/index.md#node-group) и укажите ранее созданные группы безопасности в параметре `--network-interface security-group-ids`:

   {% list tabs group=programming_language %}

   - Bash {#bash}

     ```bash
     yc managed-kubernetes node-group create \
       --name k8s-demo-ng \
       --cluster-name k8s-demo \
       --platform standard-v3 \
       --cores 2 \
       --memory 4 \
       --core-fraction 50 \
       --disk-type network-ssd \
       --fixed-size 2 \
       --network-interface subnets=yc-auto-subnet-0,ipv4-address=nat,security-group-ids=[<идентификаторы_групп_безопасности>] \
       --async
     ```

   - PowerShell {#powershell}

     ```shell script
     yc managed-kubernetes node-group create `
       --name k8s-demo-ng `
       --cluster-name k8s-demo `
       --platform standard-v3 `
       --cores 2 `
       --memory 4 `
       --core-fraction 50 `
       --disk-type network-ssd `
       --fixed-size 2 `
       --network-interface subnets=yc-auto-subnet-0,ipv4-address=nat,security-group-ids=[<идентификаторы_групп_безопасности>] `
       --async
     ```

   {% endlist %}

## Подключитесь к кластеру Managed Service for Kubernetes {#cluster-connect}

[Установите kubectl](https://kubernetes.io/ru/docs/tasks/tools/install-kubectl) и [настройте его на работу с созданным кластером](../../managed-kubernetes/operations/connect/index.md#kubectl-connect).

## Подготовьте ресурсы Cloud Registry {#create-cloud-registry-res}

### Создайте реестр {#registry-create}

Создайте локальный реестр Docker-образов:

```bash
yc cloud-registry registry create "$FOLDER_ID" \
  --name yc-auto-cr \
  --registry-kind docker \
  --registry-type local
```

### Сконфигурируйте Docker credential helper {#config-ch}

Для упрощения аутентификации в Cloud Registry сконфигурируйте [Docker credential helper](../../cloud-registry/operations/docker/authentication.md#cred-helper). Он позволяет работать с приватными реестрами Yandex Cloud, не выполняя команду `docker login`.

Для настройки credential helper выполните команду:

```bash
yc cloud-registry configure-docker
```

### Подготовьте Docker-образ {#docker-image}

Подготовьте и загрузите Docker-образ:

1. Создайте Dockerfile `hello.dockerfile` и сохраните в него следующие строки:

   ```dockerfile
   FROM nginx:alpine
   RUN printf 'Hi, I am inside\n' > /usr/share/nginx/html/index.html
   ```

1. Получите идентификатор реестра, [созданного ранее](#registry-create), и запишите его в переменную:

   {% list tabs group=programming_language %}

   - Bash {#bash}

     ```bash
     REGISTRY_ID=$(yc cloud-registry registry list "$FOLDER_ID" --format json | jq -r '.[] | select(.name == "yc-auto-cr") | .id')
     ```

   - PowerShell {#powershell}

     ```shell script
     $REGISTRY_ID = (yc cloud-registry registry list $FOLDER_ID --format json | ConvertFrom-Json | Where-Object name -eq "yc-auto-cr").id
     ```

   {% endlist %}

1. Назначьте сервисному аккаунту узлов роль [`cloud-registry.artifacts.puller`](../../cloud-registry/security/index.md#cloud-registry-artifacts-puller) на реестр:

   ```bash
   yc cloud-registry registry add-access-binding "$REGISTRY_ID" \
     --role cloud-registry.artifacts.puller \
     --subject serviceAccount:$NODE_SA_ID
   ```

1. Соберите Docker-образ:

   ```bash
   docker build . -f hello.dockerfile -t registry.yandexcloud.net/$REGISTRY_ID/nginx:hello
   ```

1. Загрузите Docker-образ в реестр:

   ```bash
   docker push registry.yandexcloud.net/$REGISTRY_ID/nginx:hello
   ```

1. Проверьте, что Docker-образ загрузился в реестр:

   ```bash
   yc cloud-registry artifact list --registry-id "$REGISTRY_ID"
   ```

   В выводе команды найдите артефакт `nginx` и сохраните его идентификатор. Он понадобится при удалении артефакта.

### Запустите тестовое приложение {#test-app}

Создайте [под](../../managed-kubernetes/concepts/index.md#pod) с приложением из Docker-образа. Перед этим убедитесь, что группа узлов создана и узлы перешли в состояние `Ready` (выполните `kubectl get nodes`). Узлы скачивают Docker-образ из Cloud Registry с помощью назначенной роли, без дополнительной аутентификации.
1. Запустите под с приложением из Docker-образа:

   ```bash
   kubectl run hello-nginx --image registry.yandexcloud.net/$REGISTRY_ID/nginx:hello --port 80 --labels run=hello-nginx
   ```

1. Убедитесь, что под перешел в состояние `Running`, и узнайте его полное имя:

   ```bash
   kubectl get pods
   ```

   Результат:

   ```text
   NAME                          READY  STATUS   RESTARTS  AGE
   hello-nginx                  1/1    Running  0         1m
   ```

1. Проверьте, что веб-сервер отвечает. В команде укажите имя пода из вывода предыдущего шага:

   ```bash
   kubectl port-forward pod/<имя_пода> 8080:80
   ```

   Откройте `http://localhost:8080` и убедитесь, что на странице отображается `Hi, I am inside`. Остановите переадресацию портов сочетанием клавиш `Ctrl` + `C`.

   Успешный запуск пода подтверждает, что узел скачал образ из Cloud Registry с помощью роли сервисного аккаунта узлов.

## Установите Application Load Balancer {#setup-alb}

Чтобы установить [Application Load Balancer](https://yandex.cloud/ru/marketplace/products/yc/alb-ingress-controller), [воспользуйтесь инструкцией](../../managed-kubernetes/operations/applications/alb-ingress-controller.md).

## Создайте балансировщик нагрузки {#create-ingress}

1. Создайте балансировщик нагрузки для [сервисов Kubernetes](../../managed-kubernetes/concepts/index.md#service).
   1. Создайте файл `ingress.yaml` с манифестом Ingress-контроллера:

      ```yaml
      ---
      apiVersion: networking.k8s.io/v1
      kind: Ingress
      metadata:
        name: alb-demo-tls
        annotations:
          ingress.alb.yc.io/subnets: <идентификатор_подсети>
          ingress.alb.yc.io/security-groups: <идентификатор_группы_безопасности>
          ingress.alb.yc.io/external-ipv4-address: auto
          ingress.alb.yc.io/group-name: <имя_группы_ресурсов_Ingress>
      spec:
        tls:
          - hosts:
              - <доменное_имя>
            secretName: yc-certmgr-cert-id-<идентификатор_TLS-сертификата>
        rules:
          - host: <доменное_имя>
            http:
              paths:
                - pathType: Prefix
                  path: "/"
                  backend:
                    service:
                      name: service-hello
                      port:
                        name: http
      ---
      apiVersion: v1
      kind: Service
      metadata:
        name: service-hello
      spec:
        selector:
          run: hello-nginx
        type: NodePort
        ports:
          - name: http
            port: 80
            targetPort: 80
            protocol: TCP
            nodePort: 30080
      ```

      Где:
      * `ingress.alb.yc.io/subnets` — укажите одну или несколько [подсетей](../../vpc/concepts/network.md#subnet), с которыми будет работать Application Load Balancer.
      * `ingress.alb.yc.io/security-groups` — укажите одну или несколько [групп безопасности](../../application-load-balancer/concepts/application-load-balancer.md#security-groups) для Application Load Balancer. Если параметр не задан, используется группа безопасности по умолчанию. Хотя бы одна из групп безопасности должна разрешать исходящее TCP-соединение к порту 10501 в подсети группы узлов или в ее группу безопасности.
      * `ingress.alb.yc.io/external-ipv4-address` — для автоматического назначения публичного IP-адреса укажите `auto`. Чтобы использовать заранее полученный IP-адрес, укажите его значение и следуйте [инструкции](../../vpc/operations/get-static-ip.md).

        Если вы указали значение `auto`, то при удалении Ingress-контроллера IP-адрес также будет удален из облака. Чтобы избежать этого, используйте имеющийся зарезервированный адрес.
      * `ingress.alb.yc.io/group-name` — укажите имя группы. Группа объединяет ресурсы Kubernetes Ingress, обслуживаемые отдельным экземпляром Application Load Balancer.
   1. Создайте балансировщик нагрузки:

      ```bash
      kubectl apply -f ingress.yaml
      ```

   1. Дождитесь создания балансировщика нагрузки и получения им публичного IP-адреса, это может занять несколько минут:

      ```bash
      kubectl get ingress alb-demo-tls
      ```

      Ожидаемый результат — непустое значение в поле `ADDRESS` для созданного балансировщика нагрузки:

      ```bash
      NAME          CLASS   HOSTS           ADDRESS     PORTS    AGE
      alb-demo-tls  <none>  <доменное_имя>  <IP-адрес>  80, 443  15h
      ```

      По конфигурации балансировщика нагрузки будет автоматически развернут [L7-балансировщик](../../application-load-balancer/concepts/application-load-balancer.md).

1. В публичной DNS-зоне создайте A-запись для домена и укажите в ней IP-адрес из поля `ADDRESS`. Если DNS-зона размещена в Cloud DNS, выполните команду:

   ```bash
   yc dns zone add-records <имя_зоны_DNS> \
     --record "<доменное_имя>. 600 A <IP-адрес_балансировщика>"
   ```

   Если DNS обслуживает другой провайдер, создайте такую же A-запись у этого провайдера.
   Подробнее о создании ресурсной записи — в [инструкции Cloud DNS](../../dns/operations/resource-record-create.md).

1. Дождитесь обновления DNS-записи, затем перейдите по адресу `https://<доменное_имя>` и убедитесь, что приложение опубликовано.

    {% note info %}
    
    Если ресурс недоступен по указанному URL, сверьте группы безопасности кластера Managed Service for Kubernetes и его групп узлов со [списком необходимых правил](../../managed-kubernetes/operations/connect/security-groups.md). Отсутствующие правила [добавьте](../../vpc/operations/security-group-add-rule.md).
    
    {% endnote %}

## Удалите созданные ресурсы {#clear-out}

Некоторые ресурсы платные. Чтобы за них не списывалась плата, сначала удалите Ingress и созданный для него L7-балансировщик, а затем остальные ресурсы:

1. Удалите созданные ресурсы Kubernetes и дождитесь удаления балансировщика:

   ```bash
   kubectl delete -f ingress.yaml
   ```

   Ingress-контроллер удалит созданный для Ingress L7-балансировщик. Проверьте в консоли Application Load Balancer, что балансировщик удален.

1. [Удалите кластер Managed Service for Kubernetes](../../managed-kubernetes/operations/kubernetes-cluster/kubernetes-cluster-delete.md):

   ```bash
   yc managed-kubernetes cluster delete --name k8s-demo
   ```

1. Удалите сервисные аккаунты.
   * Удалите сервисный аккаунт для ресурсов:

     ```bash
     yc iam service-account delete --id $RES_SA_ID
     ```

   * Удалите сервисный аккаунт для узлов:

     ```bash
     yc iam service-account delete --id $NODE_SA_ID
     ```

   * Удалите сервисный аккаунт для балансировщика нагрузки:

     ```bash
     yc iam service-account delete --id $IC_SA_ID
     ```

1. Если вы создали для этого руководства A-запись в существующей DNS-зоне, удалите только эту запись по [инструкции](../../dns/operations/resource-record-delete.md). Не удаляйте ресурсы, которые используются другими приложениями.

1. Если вы создали для этого руководства отдельные публичную DNS-зону и сертификат, удалите их, следуя инструкциям [Cloud DNS](../../dns/operations/zone-delete.md) и [Certificate Manager](../../certificate-manager/operations/managed/cert-delete.md) или [удаления импортированного сертификата](../../certificate-manager/operations/import/cert-delete.md).

1. Если вы создали отдельный реестр для этого руководства, удалите его Docker-образ и реестр:

   1. Получите список артефактов командой `yc cloud-registry artifact list --registry-id "$REGISTRY_ID"` и сохраните ID созданного Docker-артефакта `nginx` в переменную:

      ```bash
      IMAGE_ID=<идентификатор_артефакта_nginx>
      ```

   1. Удалите Docker-образ и реестр:

      ```bash
      yc cloud-registry artifact delete --id "$IMAGE_ID"
      yc cloud-registry registry delete "$REGISTRY_ID"
      ```