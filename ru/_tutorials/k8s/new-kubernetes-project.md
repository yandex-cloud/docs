Чтобы запустить приложение:

1. [Создайте сервисные аккаунты](#create-sa).
1. [Создайте группы безопасности](#create-sg).
1. [Подготовьте ресурсы {{ k8s }}](#create-k8s-res).
1. [Подключитесь к кластеру {{ managed-k8s-name }}](#cluster-connect).
1. [Подготовьте ресурсы {{ cloud-registry-name }}](#create-cloud-registry-res).
1. [Установите {{ alb-name }}](#setup-alb).
1. [Создайте балансировщик нагрузки](#create-ingress).

Если созданные ресурсы вам больше не нужны, [удалите их](#clear-out).


## Необходимые платные ресурсы {#paid-resources}

* Публичные DNS-запросы и зоны DNS ([тарифы {{ dns-full-name }}](../../dns/pricing.md)).
* Мастер {{ managed-k8s-name }} ([тарифы {{ managed-k8s-name }}](../../managed-kubernetes/pricing.md)).
* Узлы кластера {{ managed-k8s-name }}: использование вычислительных ресурсов и хранилища ([тарифы {{ compute-full-name }}](../../compute/pricing.md)).
* Каждый активный L7-балансировщик: использование вычислительных ресурсов ([тарифы {{ alb-name }}](../../application-load-balancer/pricing.md)).
* Сервис {{ cloud-registry-name }}: хранение созданных Docker-образов и исходящий трафик ([тарифы {{ cloud-registry-name }}](../../cloud-registry/pricing.md)).
* Публичные IP-адреса ([тарифы {{ vpc-full-name }}](../../vpc/pricing.md#prices-public-ip)).


## Перед началом работы {#before-you-begin}

1. {% include [cli-install](../../_includes/cli-install.md) %}

   {% include [default-catalogue](../../_includes/default-catalogue.md) %}

1. Установите [утилиту потоковой обработки JSON-файлов](https://jqlang.github.io/jq/) `jq`:

   ```bash
   sudo apt update && sudo apt install jq
   ```

### Создайте сеть и подсеть {#create-network}

1. [Создайте сеть](../../vpc/operations/network-create.md) с именем `yc-auto-network`:

   ```bash
   yc vpc network create --name yc-auto-network
   ```

1. [Создайте подсеть](../../vpc/operations/subnet-create.md) в [зоне доступности](../../overview/concepts/geo-scope.md) `{{ region-id }}-a`:

   ```bash
   yc vpc subnet create \
     --name yc-auto-subnet-0 \
     --network-name yc-auto-network \
     --range 192.168.1.0/24 \
     --zone {{ region-id }}-a
   ```

{% include [note-vpc-resources](../../_includes/managed-kubernetes/note-vpc-resources.md) %}

### Зарегистрируйте доменную зону и добавьте сертификат {#register-domain}

1. {% include [create-zone](../../_includes/managed-kubernetes/create-public-zone.md) %}

   Если зона уже настроена, используйте ее и не создавайте дубликат.

1. Если у вас уже есть [сертификат](../../certificate-manager/concepts/index.md#types) для [доменной зоны](../../dns/concepts/dns-zone.md), [добавьте сведения о нем](../../certificate-manager/operations/import/cert-create.md) в сервис [{{ certificate-manager-full-name }}](../../certificate-manager/).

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

Для работы кластера {{ managed-k8s-name }} и [балансировщика нагрузки](../../application-load-balancer/concepts/application-load-balancer.md) нужны [сервисные аккаунты](../../iam/concepts/users/service-accounts.md):
* Сервисный аккаунт с [ролями](../../managed-kubernetes/security/index.md#yc-api) `k8s.clusters.agent` и `vpc.publicAdmin` на [каталог](../../resource-manager/concepts/resources-hierarchy.md#folder), в котором создается кластер {{ managed-k8s-name }}. От имени этого сервисного аккаунта будут создаваться ресурсы, необходимые кластеру {{ managed-k8s-name }}.
* Сервисный аккаунт с ролью [`cloud-registry.artifacts.puller`](../../cloud-registry/security/index.md#cloud-registry-artifacts-puller) на [реестр](../../cloud-registry/concepts/registry.md) [Docker-образов](../../cloud-registry/concepts/artifacts/docker.md). От имени этого сервисного аккаунта [узлы](../../managed-kubernetes/concepts/index.md#node-group) будут скачивать из реестра необходимые Docker-образы.
* Для работы Ingress-контроллера {{ alb-name }}, с ролями:
  * [alb.editor](../../application-load-balancer/security/index.md#alb-editor) — для создания необходимых ресурсов.
  * [vpc.publicAdmin](../../vpc/security/index.md#vpc-public-admin) — для управления [внешней связностью](../../vpc/security/index.md#roles-list).
  * [certificate-manager.certificates.downloader](../../certificate-manager/security/index.md#certificate-manager-certificates-downloader) — для работы с сертификатами, зарегистрированными в сервисе [{{ certificate-manager-name }}](../../certificate-manager/).
  * [compute.viewer](../../compute/security/index.md#compute-viewer) — для использования узлов кластера {{ managed-k8s-name }} в [целевых группах](../../application-load-balancer/concepts/target-group.md) балансировщика нагрузки.

### Сервисный аккаунт для ресурсов {#res-sa}

Чтобы создать сервисный аккаунт, от имени которого будут создаваться ресурсы, необходимые кластеру {{ managed-k8s-name }}:
1. Запишите в переменную идентификатор каталога из конфигурации вашего профиля {{ yandex-cloud }} CLI:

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

1. Назначьте сервисному аккаунту роль [{{ roles-editor }}](../../iam/roles-reference.md#editor) на каталог:

   ```bash
   yc resource-manager folder add-access-binding \
     --id $FOLDER_ID \
     --role editor \
     --subject serviceAccount:$RES_SA_ID
   ```

### Сервисный аккаунт для узлов {#node-sa}

Чтобы создать сервисный аккаунт, от имени которого узлы будут скачивать из реестра необходимые Docker-образы.
1. Запишите в переменную идентификатор каталога из конфигурации вашего профиля {{ yandex-cloud }} CLI:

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


### Сервисный аккаунт, необходимый для работы {{ alb-name }} Ingress-контроллера {#ic-sa}

1. Запишите в переменную идентификатор каталога из конфигурации вашего профиля {{ yandex-cloud }} CLI:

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
   * [{{ roles-alb-editor }}](../../application-load-balancer/security/index.md#alb-editor).
   * [{{ roles-vpc-public-admin }}](../../vpc/security/index.md#vpc-public-admin).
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

{% include [configure-sg-manual](../../_includes/managed-kubernetes/security-groups/configure-sg-manual-lvl3.md) %}

Для доступа к {{ cloud-registry-name }} в группе безопасности узлов [добавьте правило](../../managed-kubernetes/operations/connect/security-groups.md#rules-internal-nodegroup) для исходящего трафика, разрешающее узлам подключаться к внешним ресурсам.

{% include [configure-sg-alb-manual](../../_includes/managed-kubernetes/security-groups/configure-sg-alb-manual.md) %}

{% include [sg-common-warning](../../_includes/managed-kubernetes/security-groups/sg-common-warning.md) %}

## Подготовьте ресурсы {{ k8s }} {#create-k8s-res}

{% include notitle [create-k8s-res](../../_includes/managed-kubernetes/create-k8s-res.md) %}

## Подключитесь к кластеру {{ managed-k8s-name }} {#cluster-connect}

{% include [Install and configure kubectl](../../_includes/managed-kubernetes/kubectl-install.md) %}

## Подготовьте ресурсы {{ cloud-registry-name }} {#create-cloud-registry-res}

### Создайте реестр {#registry-create}

Создайте локальный реестр Docker-образов:

```bash
yc cloud-registry registry create "$FOLDER_ID" \
  --name yc-auto-cr \
  --registry-kind docker \
  --registry-type local
```

### Сконфигурируйте Docker credential helper {#config-ch}

Для упрощения аутентификации в {{ cloud-registry-name }} сконфигурируйте [Docker credential helper](../../cloud-registry/operations/docker/authentication.md#cred-helper). Он позволяет работать с приватными реестрами {{ yandex-cloud }}, не выполняя команду `docker login`.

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
   docker build . -f hello.dockerfile -t {{ cloud-registry }}/$REGISTRY_ID/nginx:hello
   ```

1. Загрузите Docker-образ в реестр:

   ```bash
   docker push {{ cloud-registry }}/$REGISTRY_ID/nginx:hello
   ```

1. Проверьте, что Docker-образ загрузился в реестр:

   ```bash
   yc cloud-registry artifact list --registry-id "$REGISTRY_ID"
   ```

   В выводе команды найдите артефакт `nginx` и сохраните его идентификатор. Он понадобится при удалении артефакта.

### Запустите тестовое приложение {#test-app}

Создайте [под](../../managed-kubernetes/concepts/index.md#pod) с приложением из Docker-образа. Перед этим убедитесь, что группа узлов создана и узлы перешли в состояние `Ready` (выполните `kubectl get nodes`). Узлы скачивают Docker-образ из {{ cloud-registry-name }} с помощью назначенной роли, без дополнительной аутентификации.
1. Запустите под с приложением из Docker-образа:

   ```bash
   kubectl run hello-nginx --image {{ cloud-registry }}/$REGISTRY_ID/nginx:hello --port 80 --labels run=hello-nginx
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

   Успешный запуск пода подтверждает, что узел скачал образ из {{ cloud-registry-name }} с помощью роли сервисного аккаунта узлов.

## Установите {{ alb-name }} {#setup-alb}

Чтобы установить [{{ alb-name }}](/marketplace/products/yc/alb-ingress-controller), [воспользуйтесь инструкцией](../../managed-kubernetes/operations/applications/alb-ingress-controller.md).

## Создайте балансировщик нагрузки {#create-ingress}

1. Создайте балансировщик нагрузки для [сервисов {{ k8s }}](../../managed-kubernetes/concepts/index.md#service).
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
      * `ingress.alb.yc.io/subnets` — укажите одну или несколько [подсетей](../../vpc/concepts/network.md#subnet), с которыми будет работать {{ alb-name }}.
      * `ingress.alb.yc.io/security-groups` — укажите одну или несколько [групп безопасности](../../application-load-balancer/concepts/application-load-balancer.md#security-groups) для {{ alb-name }}. Если параметр не задан, используется группа безопасности по умолчанию. Хотя бы одна из групп безопасности должна разрешать исходящее TCP-соединение к порту 10501 в подсети группы узлов или в ее группу безопасности.
      * `ingress.alb.yc.io/external-ipv4-address` — для автоматического назначения публичного IP-адреса укажите `auto`. Чтобы использовать заранее полученный IP-адрес, укажите его значение и следуйте [инструкции](../../vpc/operations/get-static-ip.md).

        Если вы указали значение `auto`, то при удалении Ingress-контроллера IP-адрес также будет удален из облака. Чтобы избежать этого, используйте имеющийся зарезервированный адрес.
      * `ingress.alb.yc.io/group-name` — укажите имя группы. Группа объединяет ресурсы {{ k8s }} Ingress, обслуживаемые отдельным экземпляром {{ alb-name }}.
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

1. В публичной DNS-зоне создайте A-запись для домена и укажите в ней IP-адрес из поля `ADDRESS`. Если DNS-зона размещена в {{ dns-name }}, выполните команду:

   ```bash
   yc dns zone add-records <имя_зоны_DNS> \
     --record "<доменное_имя>. 600 A <IP-адрес_балансировщика>"
   ```

   Если DNS обслуживает другой провайдер, создайте такую же A-запись у этого провайдера.
   Подробнее о создании ресурсной записи — в [инструкции {{ dns-name }}](../../dns/operations/resource-record-create.md).

1. Дождитесь обновления DNS-записи, затем перейдите по адресу `https://<доменное_имя>` и убедитесь, что приложение опубликовано.

    {% include [Настройка групп безопасности при недоступности ресурса](../../_includes/managed-kubernetes/security-groups/check-sg-if-url-unavailable-lvl3.md) %}

## Удалите созданные ресурсы {#clear-out}

Некоторые ресурсы платные. Чтобы за них не списывалась плата, сначала удалите Ingress и созданный для него L7-балансировщик, а затем остальные ресурсы:

1. Удалите созданные ресурсы Kubernetes и дождитесь удаления балансировщика:

   ```bash
   kubectl delete -f ingress.yaml
   ```

   Ingress-контроллер удалит созданный для Ingress L7-балансировщик. Проверьте в консоли {{ alb-name }}, что балансировщик удален.

1. [Удалите кластер {{ managed-k8s-name }}](../../managed-kubernetes/operations/kubernetes-cluster/kubernetes-cluster-delete.md):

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

1. Если вы создали для этого руководства отдельные публичную DNS-зону и сертификат, удалите их, следуя инструкциям [{{ dns-name }}](../../dns/operations/zone-delete.md) и [{{ certificate-manager-name }}](../../certificate-manager/operations/managed/cert-delete.md) или [удаления импортированного сертификата](../../certificate-manager/operations/import/cert-delete.md).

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

