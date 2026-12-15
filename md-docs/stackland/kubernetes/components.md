[Документация Yandex Cloud](../../index.md) > [Yandex Cloud Stackland](../index.md) > [Установка Stackland в существующий Kubernetes](index.md) > Включить дополнительные компоненты

# Включить дополнительные компоненты

Начинайте после [проверки базовой установки в режиме cluster](install-cluster.md#console). Для приведенных ниже сценариев используйте режим **cluster** и заранее выделите ресурсы для операторов и пользовательских данных сверх требований базовой платформы.

Helm values задают начальные значения при создании конфигураций компонентов. После установки меняйте соответствующий ресурс с именем `main` через Kubernetes API. Повторный запуск Helm с измененным `components.*` не заменяет изменение существующей конфигурации.

## Managed PostgreSQL {#postgresql}

Нужен доступный `volume.storageClass` с емкостью для планируемых баз и реплик. Готовность IAM не является прямой зависимостью Managed PostgreSQL. Для резервного копирования в платформенный Object Storage отдельно нужны готовые IAM и [Object Storage](#storage). Если компонент уже включен для License Server, повторно включать его не требуется.

```bash
kubectl patch managedpostgresconfig main --type=merge \
  -p '{"spec":{"enabled":true}}'
kubectl wait --for=create componentinstallation/managed-postgres --timeout=5m
kubectl wait componentinstallation/managed-postgres \
  --for=jsonpath='{.status.phase}'=Ready --timeout=20m
kubectl -n stackland-managed-postgres get deployments
```

У Deployment `stackland-pg` и `cnpg-plugin-wal-g-controller-manager` должны быть готовы все желаемые реплики. Это подтверждает установку операторов; готовность конкретной базы проверяется после ее создания.

По умолчанию pooler использует `ClusterIP`. Для внешнего подключения нужна реализация Kubernetes `LoadBalancer`, настройка `spec.poolers.rw.type: LoadBalancer` в `PostgresqlCluster`, маршрутизация и DNS со стороны вашей инфраструктуры. HTTP ingress платформы не публикует PostgreSQL. Чтобы DNS-имя вошло в сертификат, задайте его в аннотации `dns.stackland.yandex.cloud/hostname` ресурса `PostgresqlCluster`.

### Диагностика производительности PostgreSQL {#perfdiag}

PerfDiag собирает историю работы PostgreSQL в отдельный ClickHouse. По умолчанию он выключен. Для включения нужны режим `cluster`, готовые операторы [Managed PostgreSQL](#postgresql) и [Managed ClickHouse](#clickhouse), образы коллектора, ClickHouse и Keeper из совместимой поставки, а также дополнительная емкость в `volume.storageClass`.

1. Включите инфраструктуру диагностики:

   ```bash
   kubectl get componentinstallation managed-postgres managed-clickhouse
   kubectl patch managedpostgresconfig main --type=merge \
     -p '{"spec":{"enabled":true,"settings":{"performance-diagnostics":{"enabled":true}}}}'
   ```

1. Проверьте ее готовность:

   ```bash
   kubectl get managedpostgresconfig main -o yaml
   kubectl -n stackland-managed-postgres get clickhousecluster perfdiag
   kubectl -n stackland-managed-postgres get deployment stackland-pg-perfdiag
   kubectl -n stackland-managed-postgres get service clickhouse-perfdiag
   ```

   У `ManagedPostgresConfig/main` условие `PerformanceDiagnostics` должно стать `True` с причиной `ClickhouseClusterReady` для текущего поколения конфигурации. Это означает, что ClickHouse имеет статус `Running`, учетные данные и сертификат коллектора готовы, а Deployment коллектора доступен. При ожидании проверьте `reason` и `message`. Фаза `Ready` у `ComponentInstallation/managed-postgres` подтверждает готовность операторов PostgreSQL и сама по себе не подтверждает готовность PerfDiag.

1. Для нужного PostgreSQL-кластера включите сбор:

   ```bash
   kubectl -n <namespace> patch postgresqlcluster <cluster> --type=merge \
     -p '{"spec":{"enablePerfDiagStatsCollect":true}}'
   ```

#### Подключить внешнюю Grafana {#perfdiag-grafana}

Эта поставка не устанавливает Grafana и не требует Grafana Operator для PerfDiag. В Grafana вашей организации установите плагин `grafana-clickhouse-datasource` и создайте источник данных:

| Параметр | Значение |
| --- | --- |
| UID | `pg-perfdiag-clickhouse-datasource` — точное значение, на которое ссылается дашборд |
| Протокол | `native` |
| Адрес | `clickhouse-perfdiag.stackland-managed-postgres.svc.cluster.local` |
| Порт | `9000` |
| База | `system` |

Адрес доступен при наличии у Grafana доступа к DNS и сети Kubernetes. Для Grafana вне кластера администратор должен организовать защищенный доступ к этому сервису; внешний endpoint автоматически не создается.

Коллектор использует Secret `stackland-managed-postgres/perfdiag-superuser` с ключами `username` и `password`. Для Grafana подготовьте отдельного пользователя ClickHouse с правами чтения данных диагностики: он не создается автоматически и не заменяет учетную запись коллектора. Учетные данные передавайте через защищенную конфигурацию Grafana, не помещайте их в JSON дашборда или обычный values-файл.

Получите у поставщика файл `PerfdiagPgDashboard.json` для вашей версии и импортируйте его в Grafana. Одного совпадения имени источника данных недостаточно: его UID должен совпадать с указанным в таблице. После включения сбора проверьте появление статистики выбранного PostgreSQL-кластера в дашборде.

Для остановки сбора одного кластера задайте `PostgresqlCluster.spec.enablePerfDiagStatsCollect: false`: общая инфраструктура и история сохранятся. Глобальное выключение `ManagedPostgresConfig.spec.settings.performance-diagnostics.enabled` удаляет инфраструктуру PerfDiag и накопленную историю без дополнительного подтверждения; не используйте его для временной паузы сбора.

## Managed Kafka {#kafka}

Проверьте запас емкости в `volume.storageClass`, затем включите компонент:

```bash
kubectl patch managedkafkaconfig main --type=merge \
  -p '{"spec":{"enabled":true}}'
kubectl wait --for=create componentinstallation/managed-kafka --timeout=5m
kubectl wait componentinstallation/managed-kafka \
  --for=jsonpath='{.status.phase}'=Ready --timeout=20m
kubectl -n stackland-managed-kafka get deployments
```

У Deployment `kafka-stackland-operator` и `strimzi-cluster-operator` должны быть готовы все желаемые реплики. После этого можно создавать `KafkaCluster` в пользовательских пространствах имен.

## Managed ClickHouse {#clickhouse}

Используйте кластер без сторонней установки Altinity и ее ресурсов CHI/CHK. Подготовьте готовый IAM, cert-manager с выбранным ClusterIssuer и StorageClass по умолчанию либо явно задайте `storageClass` в ресурсах базы, шарда или Keeper. Общая настройка `volume.storageClass` не подставляет класс в эти ресурсы автоматически.

```bash
kubectl patch managedclickhouseconfig main --type=merge \
  -p '{"spec":{"enabled":true}}'
kubectl wait --for=create componentinstallation/managed-clickhouse --timeout=5m
kubectl wait componentinstallation/managed-clickhouse \
  --for=jsonpath='{.status.phase}'=Ready --timeout=20m
kubectl -n stackland-managed-clickhouse get deployments
```

Готовность компонента подтверждает установку операторов. У созданного `ClickhouseCluster` отдельно дождитесь состояния `Running`. Внешние балансировщики и DNS предоставляет администратор Kubernetes. Для резервного копирования нужен Object Storage либо явно настроенное внешнее S3-хранилище; компонент не устанавливает Object Storage автоматически.

## Managed OpenSearch {#opensearch}

Подготовьте ресурсы для операторов и кластеров OpenSearch, затем включите компонент:

```bash
kubectl patch managedopensearchconfig main --type=merge \
  -p '{"spec":{"enabled":true}}'
kubectl wait --for=create componentinstallation/managed-opensearch --timeout=5m
kubectl wait componentinstallation/managed-opensearch \
  --for=jsonpath='{.status.phase}'=Ready --timeout=20m
kubectl -n stackland-managed-opensearch get deployments
```

При `OSCluster.spec.publicAccess: true` создается HTTPS ingress с именем `<cluster>.<namespace>.<base-domain>`. Настройте отдельную DNS-запись или проверьте, что wildcard разрешает именно это имя. Проверки поддомена первого уровня недостаточно для подтверждения доступности OpenSearch.

После создания базы проверьте фактический адрес:

```bash
kubectl -n <namespace> get oscluster <cluster> \
  -o jsonpath='{.status.appliedPublicAccess.host}{"\n"}'
```

Проверьте разрешение имени и TLS из сети клиента. Ответ `401` без учетных данных подтверждает доступность HTTPS, но не доступ к данным.

## Object Storage {#storage}

Перед включением проверьте:

* `iam` и `managed-postgres` находятся в фазе `Ready`.
* Для трех серверов доступны три рабочих узла и дополнительные ресурсы: суммарные requests 14 CPU и 20 ГиБ RAM, limits 20 CPU и 30 ГиБ RAM при штатных настройках.
* StorageClass может выделить по `154Gi` на сервер. Для внутренних баз и резервных копий нужна дополнительная емкость.
* Политики допускают privileged-контейнеры и доступ к узлам в `stackland-storage`, `stackland-storage-goose`, `stackland-storage-infra` и `stackland-storage-mds2`.
* `storage.<base-domain>` разрешается в адрес ingress, клиенты доверяют CA, все образы компонента доступны.

Задайте класс хранения и размер тома при первом включении:

```bash
kubectl get componentinstallation iam managed-postgres
kubectl patch storageconfig main --type=merge -p '{
  "spec": {
    "enabled": true,
    "settings": {"storage": {
      "diskType": "SSD", "servers": 3,
      "size": "154Gi", "storageClass": "<storage-class>"
    }}
  }
}'
kubectl wait --for=create componentinstallation/storage --timeout=5m
kubectl wait componentinstallation/storage \
  --for=jsonpath='{.status.phase}'=Ready --timeout=40m
kubectl -n stackland-storage-mds2 get pvc
```

Тома должны перейти в `Bound`. Для проверки работы сервиса создайте бакет и ключ доступа, затем выполните запись и чтение объекта через S3 endpoint `https://storage.<base-domain>` с проверкой TLS. Фаза `Ready` компонента не заменяет проверку клиентского доступа.