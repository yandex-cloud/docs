[Документация Yandex Cloud](../../index.md) > [Yandex Cloud Stackland](../index.md) > [Установка Stackland в существующий Kubernetes](index.md) > Подготовить кластер и окружение

# Подготовить кластер и рабочее окружение

До установки получите у поставщика Helm-чарт выбранной версии, префикс образов в реестре, данные доступа к нему и лицензию либо адрес внешнего License Server. Все образы поставки должны быть доступны узлам целевого кластера. Используйте чарт и образы одной поставки.

## Проверьте кластер {#cluster}

Для базовой установки нужны:

| Ресурс | Требование |
| --- | --- |
| Kubernetes | Версия 1.32 или новее |
| Рабочие узлы | Не менее трех узлов в состоянии `Ready` |
| Свободные CPU и память | Не менее 18 vCPU и 36 ГиБ суммарно; на каждом из трех узлов — не менее 6 vCPU и 12 ГиБ |
| Хранилище | StorageClass в `volume.storageClass` с поддержкой `ReadWriteOnce` для блочных томов (`Block`) IAM и файловых томов (`Filesystem`) встроенной базы License Server |
| Емкость хранилища | Девять отдельных блочных томов по 100 ГиБ для IAM, по три на рабочий узел; еще три файловых тома по 10 ГиБ при встроенной базе License Server |
| cert-manager | Версия 1.20 или новее, совместимая с версией Kubernetes |
| Ingress | ingress-nginx или Contour с настроенным IngressClass |
| DNS | Выделенный базовый домен; его поддомены первого уровня направлены на ingress controller |

Бюджет CPU и памяти рассчитан с запасом на базовые компоненты, локальный License Server и его встроенную трехрепличную PostgreSQL в режиме cluster. Для namespaced внешняя PostgreSQL или внешний License Server размещаются отдельно. Ресурсы SCIM, дополнительных компонентов и пользовательских баз данных учитывайте сверх этого бюджета.

Проверяйте свободные ресурсы на каждом узле, а не только их сумму: три пода YDB Storage с requests по 2 CPU и 4 ГиБ должны размещаться на разных узлах. Поды YDB Database также запрашивают по 2 CPU и 4 ГиБ, IAM — 500m CPU и 4 ГиБ. Свободных 4 CPU и 8 ГиБ на узле недостаточно для совместного размещения этих подов с metadata-server и остальными службами.

Выполните:

```bash
kubectl version -o yaml
kubectl get nodes
kubectl get nodes \
  -o custom-columns='NAME:.metadata.name,CPU:.status.allocatable.cpu,MEMORY:.status.allocatable.memory'
kubectl describe nodes
kubectl get storageclass
kubectl describe storageclass <storage-class>
```

Проверьте `serverVersion`. Для каждого рабочего узла сравните `Allocatable` с суммой `Requests` в секции `Allocated resources`. Разница должна покрывать требования платформы. Показания `kubectl top` отражают текущее потребление и не заменяют эту проверку.

Поддержку обоих режимов томов, доступную емкость и ограничения размещения уточните у администратора хранилища или в документации CSI driver. Наличие StorageClass в списке само по себе не подтверждает поддержку `volumeMode: Block`.

Проверьте cert-manager:

```bash
kubectl get deployment -A \
  -l app.kubernetes.io/name=cert-manager \
  -o custom-columns='NAMESPACE:.metadata.namespace,NAME:.metadata.name,IMAGE:.spec.template.spec.containers[*].image'
```

Версию из тега образа сверьте с [таблицей совместимости cert-manager](https://cert-manager.io/docs/releases/). Например, cert-manager 1.20 поддерживает Kubernetes 1.32–1.35, а 1.21 — Kubernetes 1.33–1.36.

### Проверьте совместимость операторов {#existing-operators}

Перед установкой Stackland убедитесь, что в кластере нет следующих операторов, установленных отдельно от платформы:

* YDB Operator — независимо от режима установки (`cluster` или `namespaced`).
* CloudNativePG — при использовании Managed Service for PostgreSQL, в том числе для встроенной базы License Server в режиме `cluster`.

Ограничения действуют для всего кластера, независимо от пространства имен оператора. Они распространяются и на определения пользовательских ресурсов (CRD), которые остались после удаления оператора.

Кластер с уже установленным CloudNativePG можно использовать, если Managed Service for PostgreSQL отключен, а для лицензирования используется [внешняя PostgreSQL](licensing.md#external-database) или [внешний License Server](licensing.md#source).

## Проверьте сеть и DNS {#network}

Узлы должны скачивать образы из реестра поставки. Рабочая станция администратора должна иметь доступ к Kubernetes API и HTTPS-адресам платформы, а поды — к необходимым внутренним сервисам, DNS и внешним зависимостям выбранной конфигурации лицензирования.

Проверьте IngressClass:

```bash
kubectl get ingressclass \
  -o custom-columns='NAME:.metadata.name,CONTROLLER:.spec.controller'
```

Запомните имя класса и тип контроллера: в values потребуется указать `nginx` либо `contour`. Убедитесь, что поды контроллера работают и его адрес доступен пользователям по HTTPS.

Подготовьте домен `<base-domain>`, например `platform.example.com`. Настройте DNS так, чтобы `*.<base-domain>` разрешалось в адрес ingress controller. Проверьте разрешение имени из клиентской сети и из кластера:

```bash
dig +short test.<base-domain>
```

Ожидается адрес ingress controller. Базовый домен в values указывается без `https://` и `*.`. Для некоторых прикладных сервисов нужны дополнительные DNS-записи; например, имя OpenSearch имеет вид `<cluster>.<namespace>.<base-domain>`.

## Подготовьте рабочую станцию {#workstation}

Установите `kubectl`, Helm 3, Docker CLI, `curl` и `jq`. Команды в руководстве выполняются в Bash с административным kubeconfig целевого кластера.

```bash
kubectl version --client
helm version
docker --version
kubectl config current-context
kubectl cluster-info
kubectl auth can-i '*' '*' --all-namespaces
```

Убедитесь, что выбран нужный кластер и проверка прав возвращает `yes`. Сохраните административный kubeconfig в защищенном месте: он понадобится для диагностики и восстановления доступа независимо от IAM.

## Подготовьте сертификаты {#certificates}

Нужны готовый `ClusterIssuer` и публичный сертификат доверенного корневого CA в PEM-формате. Получите сертификат у администратора PKI и сохраните его в `stackland-root-ca.crt`. Закрытый ключ CA в values не передается.

```bash
kubectl get clusterissuer
kubectl describe clusterissuer <cluster-issuer>
```

Выбранный issuer должен иметь условие `Ready=True` и позволять выпускать сертификаты, необходимые платформе, включая сертификаты внутренних сервисов. Добавьте корневой CA в доверенные сертификаты клиентских систем и браузеров.

Если подходящего CA нет, можно создать собственный CA средствами cert-manager. Создайте `stackland-ca.yaml`:

```yaml
apiVersion: cert-manager.io/v1
kind: Issuer
metadata:
  name: stackland-selfsigned
  namespace: cert-manager
spec:
  selfSigned: {}
---
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: stackland-root-ca
  namespace: cert-manager
spec:
  isCA: true
  commonName: Stackland Root CA
  duration: 8760h
  renewBefore: 720h
  secretName: stackland-root-ca
  issuerRef:
    name: stackland-selfsigned
    kind: Issuer
---
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: stackland-ca
spec:
  ca:
    secretName: stackland-root-ca
```

В примере используется namespace `cert-manager`. Если в вашей установке задан другой cluster resource namespace cert-manager, замените namespace в манифесте и командах. Сроки действия и продления CA согласуйте с политикой вашей организации.

```bash
kubectl apply -f stackland-ca.yaml
kubectl -n cert-manager wait certificate/stackland-root-ca \
  --for=condition=Ready --timeout=5m
kubectl wait clusterissuer/stackland-ca --for=condition=Ready --timeout=5m
kubectl -n cert-manager get secret stackland-root-ca \
  -o jsonpath='{.data.tls\.crt}' | base64 --decode > stackland-root-ca.crt
```

Обе проверки должны завершиться успешно. Такой CA не является доверенным для браузеров по умолчанию. Распространите его публичный сертификат до первого входа в консоль; не отключайте проверку TLS.

## Подготовьте доступ к образам {#registry}

В `registry.url` потребуется префикс всех образов из поставки: имя хоста и путь, без схемы, завершающего `/`, имени конкретного образа и тега. Например, `registry.example.com/stackland`.

Для приватного реестра подготовьте отдельный Docker config:

```bash
umask 077
export STACKLAND_DOCKER_CONFIG="$(mktemp -d)"
docker --config "${STACKLAND_DOCKER_CONFIG}" login <registry-host>
```

В `<registry-host>` укажите только хост и необязательный порт, например `registry.example.com:5000`. Введите выданные имя пользователя и пароль или токен по запросу.

Файл `${STACKLAND_DOCKER_CONFIG}/config.json` должен содержать учетные данные в `auths` для нужного реестра. Если Docker использует credential helper и сохраняет только ссылку на внешнее хранилище, получите у администратора реестра самостоятельный Docker config с учетными данными: Kubernetes не сможет использовать локальный helper.

Файл будет передан в `registry.pullSecret` без дополнительного кодирования в base64. Не добавляйте его в репозиторий. Для реестра с анонимным скачиванием этот шаг и соответствующий флаг `--set-file registry.pullSecret` в командах установки не нужны; оставьте в values строку `'{"auths": {}}'`. Чарт требует непустой Docker config даже при анонимном скачивании.

## Проверьте доступ к узлам {#metadata}

IAM использует metadata-server для выдачи IAM-токенов приложениям. По умолчанию он обращается к CRI через `/run/containerd/containerd.sock` и читает токены подов из `/var/lib/kubelet/pods` на рабочих узлах.

Уточните у администратора реальные пути и допустимость доступа к CRI socket, hostPath и необходимых привилегий в namespace `stackland-iam`. Политика, принудительно требующая профиль Pod Security `restricted` в этом namespace, несовместима с такой установкой. Для нестандартных путей используйте параметры из раздела [Диагностика metadata-server](troubleshooting.md#metadata).

После проверки окружения [подготовьте лицензию](licensing.md).