[Документация Yandex Cloud](../../index.md) > [Практические руководства](../index.md) > [Контейнерная инфраструктура](index.md) > Managed Service for Kubernetes > Миграция ресурсов в другую зону доступности

# Миграция ресурсов Yandex Managed Service for Kubernetes в другую зону доступности

# Миграция ресурсов Kubernetes в другую зону доступности


В кластере Managed Service for Kubernetes вы можете [перенести высокодоступный мастер](#transfer-a-master), а также [группу узлов и рабочую нагрузку в подах](#transfer-a-node-group) из одной зоны доступности в другую.


{% note tip %}

Чтобы восстановить кластер в статусе `STOPPED` с базовым мастером в зоне `ru-central1-b`, [укажите для мастера подсеть в другой зоне доступности](../../managed-kubernetes/operations/kubernetes-cluster/restore-zonal-cluster.md). Managed Service for Kubernetes автоматически восстановит его из резервной копии и затем перенесет мастер в выбранную зону.

{% endnote %}



## Необходимые платные ресурсы {#paid-resources}

* Мастер Managed Service for Kubernetes ([тарифы Managed Service for Kubernetes](../../managed-kubernetes/pricing.md)).
* Узлы кластера Managed Service for Kubernetes: использование вычислительных ресурсов и хранилища ([тарифы Yandex Compute Cloud](../../compute/pricing.md)).
* Публичные IP-адреса для мастера и узлов кластера Managed Service for Kubernetes, если для них включен публичный доступ ([тарифы Yandex Virtual Private Cloud](../../vpc/pricing.md#prices-public-ip)).


## Перенесите высокодоступный мастер в другую зону доступности {#transfer-a-master}

В этом разделе описана миграция [высокодоступного мастера](../../managed-kubernetes/concepts/index.md#master) из зоны `ru-central1-b` в `ru-central1-e`. Размещение в зонах `ru-central1-a` и `ru-central1-d` сохраняется.

{% note warning %}

Если вы используете Cloud Interconnect, не переносите анонс подсети из одной зоны доступности в другую с помощью команды `yc cloudrouter routing-instance move-prefix`. Если в исходной подсети остались ресурсы, они могут потерять связность с вашей инфраструктурой.

Воспользуйтесь [инструкцией по настройке маршрутизации](#configure-routing).

{% endnote %}

{% note warning %}

В кластерах с Cilium после переноса мастера могут стать недоступны вебхуки. Способ устранения проблемы описан в разделе [Восстановите доступность вебхуков Cilium](#cilium-webhooks).

{% endnote %}


### Создайте подсеть в новой зоне доступности {#create-subnet}

Высокодоступный мастер размещается в трех подсетях в разных зонах доступности. Для миграции укажите полный набор из трех подсетей и зон: две текущие и одну новую. Новая подсеть должна находиться в той же облачной сети, что и кластер.

Если сеть кластера подключена к вашей инфраструктуре (on-prem) через [Yandex Cloud Interconnect](../../interconnect/concepts/priv-con.md), выберите для новой подсети диапазон IP-адресов, который не пересекается с диапазонами сетей вашей инфраструктуры.

{% list tabs group=instructions %}

- CLI {#cli}

   Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../cli/quickstart.md#install).

   По умолчанию используется каталог, указанный при [создании](../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
   
   Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

   Создайте подсеть в зоне доступности `ru-central1-e`:

   ```bash
   yc vpc subnet create \
      --folder-id <идентификатор_каталога> \
      --name <название_подсети> \
      --zone ru-central1-e \
      --network-id <идентификатор_сети> \
      --range <CIDR_подсети>
   ```

   В команде укажите параметры подсети:

   * `--folder-id` — [идентификатор каталога](../../resource-manager/operations/folder/get-id.md).
   * `--name` — название подсети.
   * `--zone` — зона доступности.
   * `--network-id` — идентификатор сети, в которую входит новая подсеть.
   * `--range` — список IPv4-адресов, откуда или куда будет поступать трафик. Например, `10.0.0.0/22` или `192.168.0.0/16`. Адреса должны быть уникальными внутри сети. Минимальный размер подсети — `/28`, а максимальный размер подсети — `/16`. Поддерживается только IPv4.

- Terraform {#tf}

   Если у вас еще нет Terraform, [установите его и настройте провайдер Yandex Cloud](../infrastructure-management/terraform-quickstart.md#install-terraform).
   
   
   Чтобы управлять инфраструктурой с помощью Terraform от имени сервисного аккаунта или пользовательских аккаунтов: аккаунта на Яндексе, федеративного аккаунта и локального пользователя, [аутентифицируйтесь](../../terraform/authentication.md) соответствующим способом.

   1. В файл с конфигурацией кластера добавьте манифест новой подсети:

      ```hcl
      resource "yandex_vpc_subnet" "my-subnet-e" {
         name           = "<название_подсети>"
         zone           = "ru-central1-e"
         network_id     = yandex_vpc_network.k8s-network.id
         v4_cidr_blocks = ["<CIDR_подсети>"]
      }
      ```

      Укажите параметры подсети:

      * `name` — название подсети.
      * `zone` — зона доступности.
      * `network_id` — идентификатор сети, в которую входит новая подсеть.
      * `v4_cidr_blocks` — список IPv4-адресов, откуда или куда будет поступать трафик. Например, `10.0.0.0/22` или `192.168.0.0/16`. Адреса должны быть уникальными внутри сети. Минимальный размер подсети — `/28`, а максимальный размер подсети — `/16`. Поддерживается только IPv4.

   1. Посмотрите планируемые изменения. Перед применением конфигурации убедитесь, что план предусматривает только создание новой подсети.

      ```bash
      terraform plan
      ```

   1. Примените изменения:

      ```bash
      terraform apply
      ```

{% endlist %}


### Настройте маршрутизацию для Cloud Interconnect {#configure-routing}

Если сеть кластера подключена к вашей инфраструктуре (on-prem) через [Yandex Cloud Interconnect](../../interconnect/concepts/priv-con.md), перед переносом мастера проверьте настройки [виртуального маршрутизатора](../../cloud-router/concepts/routing-instance.md). Подсеть в новой зоне доступности [не анонсируется автоматически](../../cloud-router/concepts/announces.md), поэтому доступ к ней из вашей инфраструктуры может быть ограничен.

Дополнительно настраивать Cloud Router не нужно, если выполняется одно из условий:

* Вам нужен доступ только к внутреннему адресу Kubernetes API через [сетевой балансировщик нагрузки](../../network-load-balancer/concepts/index.md). Cloud Router [автоматически анонсирует](../../cloud-router/concepts/announces.md) IP-адрес обработчика балансировщика в виде IPv4-префикса `/32`.
* Префикс новой подсети уже анонсируется в зоне доступности `ru-central1-e` отдельно или в составе [агрегированного префикса](../../cloud-router/concepts/aggregates.md).

В обоих случаях убедитесь, что маршрутизатор вашей инфраструктуры принимает нужный маршрут по протоколу BGP.

Если вам нужен прямой доступ к ресурсам новой подсети из вашей инфраструктуры, например для подключения к узлам по SSH или обращения по IP-адресам, настройте анонс префикса подсети.

1. Если новая подсеть пуста, [создайте тестовую ВМ](../../compute/operations/vm-create/create-linux-vm.md) для проверки маршрутизации. Cloud Router [анонсирует префикс подсети](../../cloud-router/concepts/announces.md), только если в ней есть хотя бы одна ВМ с IP-адресом из этого диапазона.
1. [Назначьте](../../iam/operations/roles/grant.md) сервисному аккаунту, от имени которого выполняете команды [Yandex Cloud CLI](../../cli/quickstart.md), роль [`cloud-router.editor`](../../cloud-router/security/index.md#cloudrouter-editor) на каталог с виртуальным маршрутизатором.
1. [Добавьте префикс](../../cloud-router/operations/ri-prefixes-upsert.md#upsert-prefixes) новой подсети в виртуальный маршрутизатор.

   ```bash
   yc cloudrouter routing-instance upsert-prefixes <идентификатор_маршрутизатора> \
     --vpc-net 'id=<идентификатор_сети>,zone=ru-central1-e,ipv4-prefixes=[<CIDR_новой_подсети>]'
   ```

   В команде укажите [идентификатор виртуального маршрутизатора](../../cloud-router/operations/ri-get-info.md), идентификатор сети кластера и CIDR новой подсети.

1. Дождитесь завершения операции и проверьте, что префикс добавлен:

   ```bash
   yc cloudrouter routing-instance get <идентификатор_маршрутизатора>
   ```

   В блоке `vpc_info` найдите сеть кластера по идентификатору `vpc_network_id`. Убедитесь, что в списке `prefixes` для зоны `ru-central1-e` появился префикс новой подсети.

1. Убедитесь, что маршрутизатор вашей инфраструктуры получил маршрут к новой подсети по протоколу BGP.


### Перенесите мастер {#regional}

Чтобы перенести высокодоступный мастер в другой набор зон доступности:

{% list tabs group=instructions %}

- CLI {#cli}

   Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../cli/quickstart.md#install).

   По умолчанию используется каталог, указанный при [создании](../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
   
   Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

   1. Посмотрите описание команды изменения кластера:

      ```bash
      yc managed-kubernetes cluster update --help
      ```

   1. Переместите мастер в другой набор зон доступности:

      ```bash
      yc managed-kubernetes cluster update \
         --folder-id <идентификатор_каталога> \
         --id <идентификатор_кластера> \
         --master-location subnet-id=<идентификатор_подсети_a>,zone=ru-central1-a \
         --master-location subnet-id=<идентификатор_подсети_d>,zone=ru-central1-d \
         --master-location subnet-id=<идентификатор_новой_подсети>,zone=ru-central1-e
      ```

      Где:

      * `--folder-id` — идентификатор каталога. Необязательный параметр, если каталог задан в профиле CLI.
      * `--id` — [идентификатор кластера](../../managed-kubernetes/operations/kubernetes-cluster/kubernetes-cluster-list.md). Обязательный параметр.
      * `--master-location` — параметры размещения мастера. Укажите три раза, по одному для каждой зоны:
        * `subnet-id` — идентификатор подсети.
        * `zone` — зона доступности.

        Для зон `ru-central1-a` и `ru-central1-d` укажите текущие подсети, для `ru-central1-e` — новую.

- Terraform {#tf}

   {% note alert %}
   
   Чтобы убедиться, что кластер и все его группы узлов не будут пересозданы (если вы не делаете это намеренно), изучите вывод команд `terraform plan` и `terraform apply` перед применением конфигурации.
   
   Перенести мастер в другую зону доступности без пересоздания кластера можно только при наличии в конфигурационном файле блока `master_location`.
   
   {% endnote %}

   1. Если в конфигурации кластера используется блок `regional`, замените его тремя блоками `master_location`, сохранив текущие значения зон и подсетей. Если блоки `master_location` уже используются, переходите к переносу мастера.

      Ниже показаны фрагменты конфигурации. Сохраните имя ресурса в конфигурации и остальные параметры ресурса `yandex_kubernetes_cluster` без изменений.

      **Старый формат**:

      ```hcl
      resource "yandex_kubernetes_cluster" "k8s-cluster" {
         ...
         master {
            ...
            regional {
               region = "ru-central1"
               location {
                  subnet_id = yandex_vpc_subnet.my-subnet-a.id
                  zone      = yandex_vpc_subnet.my-subnet-a.zone
               }
               location {
                  subnet_id = yandex_vpc_subnet.my-subnet-d.id
                  zone      = yandex_vpc_subnet.my-subnet-d.zone
               }
               location {
                  subnet_id = yandex_vpc_subnet.my-subnet-b.id
                  zone      = yandex_vpc_subnet.my-subnet-b.zone
               }
            }
         }
         ...
      }
      ```       

      **Новый формат**: 

      ```hcl
      resource "yandex_kubernetes_cluster" "k8s-cluster" {
         ...
         master {
            ...
            master_location {
               subnet_id = yandex_vpc_subnet.my-subnet-a.id
               zone      = yandex_vpc_subnet.my-subnet-a.zone
            }
            master_location {
               subnet_id = yandex_vpc_subnet.my-subnet-d.id
               zone      = yandex_vpc_subnet.my-subnet-d.zone
            }
            master_location {
               subnet_id = yandex_vpc_subnet.my-subnet-b.id
               zone      = yandex_vpc_subnet.my-subnet-b.zone
            }
         }
         ...
      }
      ```

   1. Убедитесь, что изменений в параметрах ресурсов Terraform не обнаружено:

      ```bash
      terraform plan
      ```

      Если Terraform обнаружил изменения, проверьте значения всех параметров кластера — они должны соответствовать текущему состоянию.

   1. В конфигурационном файле измените местоположение кластера:

      ```hcl
      resource "yandex_kubernetes_cluster" "k8s-cluster" {
         ...
         master {
            ...
            master_location {
               subnet_id = yandex_vpc_subnet.my-subnet-a.id
               zone      = yandex_vpc_subnet.my-subnet-a.zone
            }
            master_location {
               subnet_id = yandex_vpc_subnet.my-subnet-d.id
               zone      = yandex_vpc_subnet.my-subnet-d.zone
            }
            master_location {
               subnet_id = yandex_vpc_subnet.my-subnet-e.id
               zone      = yandex_vpc_subnet.my-subnet-e.zone
            }
            ...
         }
      ...
      }
      ```

      Для кластера подсеть `my-subnet-b` заменяется на подсеть `my-subnet-e`.

   1. Посмотрите планируемые изменения. Перед применением убедитесь, что план не содержит удаления или пересоздания кластера и его групп узлов.

      ```bash
      terraform plan
      ```

   1. Примените изменения:

      ```bash
      terraform apply
      ```

   Подробная информация о параметрах ресурса `yandex_kubernetes_cluster` приведена в [документации провайдера](../../terraform/resources/kubernetes_cluster.md).

{% endlist %}


### Проверьте результат переноса {#check-transfer}

1. Дождитесь завершения операции и получите информацию о кластере:

   ```bash
   yc managed-kubernetes cluster get <идентификатор_кластера>
   ```

1. В блоке `master.locations` найдите зону доступности `ru-central1-e` по значению параметра `zone_id`. Убедитесь, что в параметре `subnet_id` указан идентификатор новой подсети.

1. [Подключитесь к кластеру](../../managed-kubernetes/operations/connect/index.md#kubectl-connect) и проверьте доступность Kubernetes API:

   ```bash
   kubectl cluster-info
   ```

   Если вы используете Cloud Interconnect, выполните проверку с компьютера в вашей инфраструктуре по внутреннему IP-адресу кластера.


### Восстановите доступность вебхуков Cilium {#cilium-webhooks}

После миграции мастера в кластерах с Cilium могут стать недоступны мутирующие и валидирующие вебхуки (Mutating/Validating Webhook) со стороны перенесенного мастера.

Если вы столкнулись с этой проблемой:

1. [Подключитесь к кластеру](../../managed-kubernetes/operations/connect/index.md#kubectl-connect) с помощью Kubernetes CLI (kubectl).
1. Получите список объектов `CiliumNode`:

   ```bash
   kubectl get ciliumnodes
   ```

1. Найдите объект старого мастера из исходной зоны доступности. Например, при переносе из `ru-central1-b` его имя имеет вид `mk8s-master-<идентификатор>-b`.
1. Удалите только объект `CiliumNode`, который относится к старому мастеру:

   ```bash
   kubectl delete ciliumnode <имя_объекта_старого_мастера>
   ```

1. Проверьте, восстановилась ли доступность вебхуков. Если проблема сохраняется, обратитесь в [техническую поддержку](https://center.yandex.cloud/support).

## Перенесите группу узлов и рабочую нагрузку в подах в другую зону доступности {#transfer-a-node-group}

[Подготовьте группу узлов](#prepare), после чего выполните миграцию одним из способов:

* Миграция непосредственно группы узлов в новую зону доступности. Зависит от вида рабочей нагрузки в подах:

   * [Stateless-нагрузка](#stateless) — работа приложений в подах во время миграции зависит от распределения нагрузки между узлами кластера. Если поды находятся в мигрирующей группе узлов и группах, для которых не меняется зона доступности, приложения продолжают работать. Если поды находятся только в мигрирующей группе, поды и приложения в них придется остановить на короткий срок.

      Примеры stateless-нагрузки: веб-сервер, [Ingress-контроллер](../../application-load-balancer/tools/k8s-ingress-controller/index.md) Yandex Application Load Balancer, приложение REST API.

   * [Stateful-нагрузка](#stateful) — независимо от распределения нагрузки между узлами кластера поды и приложения придется остановить на короткий срок.

      Примеры stateful-нагрузки: базы данных, хранилища.

* [Постепенная миграция stateless- и stateful-нагрузки](#gradual-migration) в новую группу узлов. Заключается в создании новой группы узлов в новой зоне доступности и постепенном отключении старых узлов. Так вы можете контролировать перенос нагрузки.

### Подготовительные действия {#prepare}

1. Проверьте, используются ли стратегии `nodeSelector`, `affinity` или `topology spread constraints` для привязки подов к узлам группы. Подробнее о стратегиях смотрите в [документации Kubernetes](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/) и разделе [Высокая доступность и отказоустойчивость Managed Service for Kubernetes](../../managed-kubernetes/concepts/usage-recommendations.md#high-availability). Чтобы проверить привязку пода к узлам и убрать ее:

   {% list tabs group=instructions %}

   - Консоль управления {#console}

      1. В [консоли управления](https://console.yandex.cloud) выберите каталог с вашим кластером Managed Service for Kubernetes.
      1. [Перейдите](https://console.yandex.cloud/link/managed-kubernetes) в сервис **Managed Service for&nbsp;Kubernetes**.
      1. Выберите кластер Managed Service for Kubernetes.
      1. На вкладке **Ресурсы Kubernetes** выберите раздел ![person-worker](../../_assets/console-icons/person-worker.svg) **Рабочая нагрузка** → ![cube](../../_assets/console-icons/cube.svg) **Поды**.
      1. Выберите под.
      1. На панели над вкладками выберите **YAML**.
      1. Проверьте, содержит ли манифест пода указанные параметры и Kubernetes-метки в них:

         * Параметры:

            * `spec.nodeSelector`
            * `spec.affinity`
            * `spec.topologySpreadConstraints`

         * Kubernetes-метки, заданные внутри параметров:

            * `failure-domain.beta.kubernetes.io/zone`: `<зона_доступности>`
            * `topology.kubernetes.io/zone`: `<зона_доступности>`

         Если в конфигурации есть хотя бы один из указанных параметров и он содержит хотя бы одну из перечисленных Kubernetes-меток, такая настройка будет препятствовать миграции группы узлов и рабочей нагрузки.

      1. Проверьте, есть ли в манифесте пода зависимости от сущностей:

         * зоны доступности, из которой вы переносите ресурсы;
         * конкретных узлов в группе.

      1. Если вы нашли указанные выше настройки, привязки и зависимости, удалите их из конфигурации пода:

         1. Скопируйте YAML-конфигурацию из консоли управления.
         1. Создайте локальный YAML-файл и вставьте в него конфигурацию.
         1. Удалите из нее привязки к зонам доступности. Например, если в параметре `spec.affinity` указана Kubernetes-метка `failure-domain.beta.kubernetes.io/zone`, удалите ее.
         1. Примените новую конфигурацию:

            ```bash
            kubectl apply -f <путь_до_YAML-файла>
            ```

         1. Убедитесь, что под перешел в статус `Running`:

            ```bash
            kubectl get pods
            ```

      1. Проверьте таким образом каждый под и поправьте его конфигурацию.

   {% endlist %}

1. Перенесите в новую зону доступности персистентные данные (например, базы данных, очереди сообщений, серверы мониторинга и логов).

### Миграция stateless-нагрузки {#stateless}

1. Создайте подсеть в новой зоне доступности и перенесите группу узлов:

   {% list tabs group=instructions %}
   
   - CLI {#cli}
   
      Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../cli/quickstart.md#install).
   
      По умолчанию используется каталог, указанный при [создании](../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
      
      Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.
   
      1. Создайте подсеть:
         
         ```bash
         yc vpc subnet create \
            --name <название_подсети> \
            --zone <зона_доступности> \
            --network-id <идентификатор_сети> \
            --range <CIDR_подсети>
         ```
   
         Где:
   
         * `--name` — название подсети.
         * `--zone` — зона доступности.
         * `--network-id` — идентификатор сети, в которую входит новая подсеть.
         * `--range` — список IPv4-адресов, откуда или куда будет поступать трафик. Например, `10.0.0.0/22` или `192.168.0.0/16`. Адреса должны быть уникальными внутри сети. Минимальный размер подсети — `/28`, а максимальный размер подсети — `/16`. Поддерживается только IPv4.
   
      1. Перенесите группу узлов в новую зону доступности. Ниже приведен пример команды для переноса группы, расположенной в одной зоне:
   
         ```bash
         yc managed-kubernetes node-group update \
            --id <идентификатор_группы_узлов> \
            --location zone=<зона_доступности>,subnet-id=<идентификатор_подсети> \
            --network-interface subnets=<идентификатор_подсети>,`
                 `ipv4-address=nat,`
                 `security-group-ids=[<идентификаторы_групп_безопасности>]
         ```
   
         Где:
   
         * `id` — идентификатор группы узлов, которую вы переносите в другую зону доступности.
         * `zone` — зона доступности, в которую вы переносите группу узлов.
         * `subnet-id` и `subnets` — идентификатор новой подсети, созданной ранее.
         * `ipv4-address` — способ назначения IPv4-адреса. Значение `nat` позволяет присвоить узлам публичные и внутренние IP-адреса.
         * `security-group-ids` — список идентификаторов [групп безопасности](../../managed-kubernetes/operations/connect/security-groups.md).
   
         {% note warning %}
   
         Если вы хотите сохранить для группы узлов значения других параметров сети, также укажите их в параметре `network-interface`. Иначе группа может быть пересоздана со значениями по умолчанию. Подробнее смотрите [Изменение группы узлов Managed Service for Kubernetes](../../managed-kubernetes/operations/node-group/node-group-update.md).
   
         {% endnote %}
   
         Важно передать параметры `ipv4-address` и `security-group-ids` в команде — это позволит назначить группе узлов публичные IP-адреса и сохранить в ней группы безопасности.
   
         Команда пересоздает узлы внутри их группы в указанной зоне доступности и подсети. При пересоздании учитываются настройки развертывания — максимальное количество узлов, на которое разрешается увеличить или уменьшить размер группы по сравнению с исходным количеством узлов.
   
         {% cut "Как перенести группу узлов, расположенную в разных зонах доступности" %}
   
         В этом случае используйте команду:
   
         ```bash
         yc managed-kubernetes node-group update \
            --id <идентификатор_группы_узлов> \
            --location zone=<зона_доступности>,subnet-id=<идентификатор_подсети> \
            ...
            --location zone=<зона_доступности>,subnet-id=<идентификатор_подсети> \
            --network-interface subnets=[<идентификаторы_подсетей>],`
                 `ipv4-address=nat,`
                 `security-group-ids=[<идентификаторы_групп_безопасности>]
         ```
   
         Где:
   
         * `id` — идентификатор группы узлов, которую вы переносите в другую зону доступности.
         * `zone` — зона доступности. Укажите параметры `location` для каждой зоны доступности, в которой будет располагаться группа узлов.
         * `subnet-id` и `subnets` — идентификаторы подсетей для указанных зон доступности.
         * `ipv4-address` — способ назначения IPv4-адреса. Значение `nat` позволяет присвоить узлам публичные и внутренние IP-адреса.
         * `security-group-ids` — список идентификаторов [групп безопасности](../../managed-kubernetes/operations/connect/security-groups.md).
   
         {% endcut %}
   
   - Terraform {#tf}
   
      {% note alert %}
   
      Чтобы убедиться, что группа узлов не будет пересоздана (если вы не делаете это намеренно), изучите вывод команд `terraform plan` и `terraform apply` перед применением конфигурации.
   
      Перенести группу узлов в другую зону доступности без пересоздания можно только при наличии в конфигурационном файле блока `allocation_policy`.
   
      {% endnote %}
   
      1. Внесите следующие изменения в конфигурационный файл:
         * Добавьте манифест новой подсети (ресурс `yandex_vpc_subnet`) в зоне доступности, в которую вы хотите перенести группу узлов.
         * Измените параметры местоположения группы узлов (ресурс `yandex_kubernetes_node_group`):
           * `allocation_policy.location.subnet_id` — удалите этот параметр, если он есть в манифесте.
           * `allocation_policy.location.zone` — укажите зону доступности, в которую вы хотите перенести группу узлов.
           * `instance_template.network_interface.subnet_ids` — укажите идентификатор новой подсети. Добавьте этот параметр, если его нет в манифесте.
   
         ```hcl
         resource "yandex_vpc_subnet" "my-new-subnet" {
            name           = "<название_подсети>"
            zone           = "<зона_доступности>"
            network_id     = "<идентификатор_сети>"
            v4_cidr_blocks = ["<CIDR_подсети>"]
         }
         ...
         resource "yandex_kubernetes_node_group" "k8s-node-group" {
            allocation_policy {
               location {
                  zone = "<зона_доступности>"
               }
            }
            ...
            instance_template {
               network_interface {
                  subnet_ids = [yandex_vpc_subnet.my-new-subnet.id]
                  ...
               }
               ...
            }
            ...
         }
         ```
   
         Где:
   
         * `name` — имя подсети.
         * `zone` — зона доступности, в которую вы переносите группу узлов.
         * `network_id` — идентификатор сети, в которую входит новая подсеть.
         * `v4_cidr_blocks` — список IPv4-адресов, откуда или куда будет поступать трафик. Например, `10.0.0.0/22` или `192.168.0.0/16`. Адреса должны быть уникальными внутри сети. Минимальный размер подсети — `/28`, а максимальный размер подсети — `/16`. Поддерживается только IPv4.
         * `subnet_ids` — идентификатор новой подсети.
   
      1. Проверьте корректность конфигурационного файла.
   
         1. В командной строке перейдите в каталог, в котором расположены актуальные конфигурационные файлы Terraform с планом инфраструктуры.
         1. Выполните команду:
         
            ```bash
            terraform validate
            ```
         
            Если в файлах конфигурации есть ошибки, Terraform на них укажет.
   
      1. Подтвердите изменение ресурсов.
   
         1. Выполните команду для просмотра планируемых изменений:
         
            ```bash
            terraform plan
            ```
         
            Если конфигурации ресурсов описаны верно, в терминале отобразится список изменяемых ресурсов и их параметров. Это проверочный этап: ресурсы не будут изменены.
         
         1. Если вас устраивают планируемые изменения, внесите их:
         
            1. Выполните команду:
         
               ```bash
               terraform apply
               ```
         
            1. Подтвердите изменение ресурсов.
            1. Дождитесь завершения операции.
   
      Узлы группы будут пересозданы в указанной зоне доступности и подсети. При пересоздании учитываются настройки развертывания — максимальное количество узлов, на которое разрешается увеличить или уменьшить размер группы по сравнению с исходным количеством узлов.
   
   {% endlist %}

1. Убедитесь, что поды запущены в перенесенной группе узлов:

   ```bash
   kubectl get po --output wide
   ```

   Вывод команды показывает, в каких узлах запущены поды.

### Миграция stateful-нагрузки {#stateful}

Миграция основана на масштабировании контроллера `StatefulSet`. Чтобы перенести рабочую stateful-нагрузку:

1. Получите список контроллеров `StatefulSet`, чтобы узнать название нужного контроллера:

   ```bash
   kubectl get statefulsets
   ```

1. Узнайте количество подов контроллера:

   ```bash
   kubectl get statefulsets <название_контроллера> \
      -n default -o=jsonpath='{.status.replicas}'
   ```

   Сохраните полученное значение. Оно понадобится в конце миграции stateful-нагрузки для масштабирования контроллера StatefulSet.

1. Уменьшите количество подов до нуля:

   ```bash
   kubectl scale statefulset <название_контроллера> --replicas=0
   ```

   Так вы выключите поды, которые используют диски. При этом сохранится объект API Kubernetes [PersistentVolumeClaim](../../managed-kubernetes/concepts/volume.md#persistent-volume) (PVC).

1. Для объекта [PersistentVolume](../../managed-kubernetes/concepts/volume.md#persistent-volume) (PV), связанного с `PersistentVolumeClaim`, измените значение параметра `persistentVolumeReclaimPolicy` с `Delete` на `Retain`, чтобы предотвратить случайную потерю данных.

   1. Получите название объекта `PersistentVolume`:

      ```bash
      kubectl get pv
      ```

   1. Отредактируйте объект `PersistentVolume`:

      ```bash
      kubectl edit pv <название_PV>
      ```

1. Проверьте, содержит ли манифест объекта `PersistentVolume` параметр `spec.nodeAffinity`:

    ```bash
    kubectl get pv <название_PV> --output='yaml'
    ```

    Если манифест содержит параметр `spec.nodeAffinity` и в нем указана принадлежность к зоне доступности, сохраните этот параметр. Его понадобится указать в новом `PersistentVolume`.

1. Создайте [снапшот](../../glossary/snapshot.md) — копию диска `PersistentVolume` на определенный момент времени. Подробнее о механизме снапшотов смотрите в [документации Kubernetes](https://kubernetes.io/docs/concepts/storage/volume-snapshots/).

   1. Получите название объекта `PersistentVolumeClaim`:

      ```bash
      kubectl get pvc
      ```

   1. Создайте файл `snapshot.yaml` с манифестом снапшота и укажите в нем название `PersistentVolumeClaim`:

      ```yaml
      apiVersion: snapshot.storage.k8s.io/v1
      kind: VolumeSnapshot
      metadata:
         name: new-snapshot-test-<номер>
      spec:
         volumeSnapshotClassName: yc-csi-snapclass
         source:
            persistentVolumeClaimName: <название_PVC>
      ```

      Если вы создаете несколько снапшотов для разных `PersistentVolumeClaim`, укажите `<номер>` (номер по порядку), чтобы значение `metadata.name` было уникальным для каждого снапшота.

   1. Создайте снапшот:

      ```bash
      kubectl apply -f snapshot.yaml
      ```

   1. Убедитесь, что снапшот создан:

      ```bash
      kubectl get volumesnapshots.snapshot.storage.k8s.io
      ```

   1. Убедитесь, что создан объект API Kubernetes [VolumeSnapshotContent](https://kubernetes.io/docs/concepts/storage/volume-snapshots/#introduction):

      ```bash
      kubectl get volumesnapshotcontents.snapshot.storage.k8s.io
      ```

1. Получите идентификатор снапшота:

   ```bash
   yc compute snapshot list
   ```

1. Создайте [диск виртуальной машины](../../compute/concepts/disk.md) из снапшота:

   ```bash
   yc compute disk create \
      --source-snapshot-id <идентификатор_снапшота> \
      --zone <зона_доступности>
   ```

   В команде укажите зону доступности, в которую переносится группа узлов Managed Service for Kubernetes.

   Сохраните следующие параметры из вывода команды:
   * идентификатор диска в поле `id`;
   * тип диска в поле `type_id`;
   * размер диска в поле `size`.

1. Создайте объект API Kubernetes `PersistentVolume` на основе нового диска:

   1. Создайте файл `persistent-volume.yaml` с манифестом `PersistentVolume`:

      ```yaml
      apiVersion: v1
      kind: PersistentVolume
      metadata:
         name: new-pv-test-<номер>
      spec:
         capacity:
            storage: <размер_PersistentVolume>
         accessModes:
            - ReadWriteOnce
         csi:
            driver: disk-csi-driver.mks.ycloud.io
            fsType: ext4
            volumeHandle: <идентификатор_диска>
         storageClassName: <тип_диска>
      ```

      В файле укажите параметры диска, созданного на основе снапшота:

      * `spec.capacity.storage` — размер диска.
      * `spec.csi.volumeHandle` — идентификатор диска.
      * `spec.storageClassName` — тип диска. Укажите его в соответствии с таблицей:

         | Тип диска на основе снапшота | Тип диска для YAML-файла |
         | ----------- | ----------- |
         | `network-ssd` | `yc-network-ssd` |
         | `network-ssd-nonreplicated` | `yc-network-ssd-nonreplicated` |
         | `network-nvme` | `yc-network-nvme` |
         | `network-hdd` | `yc-network-hdd` |

      Если вы создаете несколько объектов `PersistentVolume`, укажите `<номер>` (номер по порядку), чтобы значение `metadata.name` было уникальным.

      Если ранее вы сохранили параметр `spec.nodeAffinity`, добавьте его в манифест и укажите зону доступности, в которую переносится группа узлов Managed Service for Kubernetes. Если параметр не указан, рабочая нагрузка может запуститься в другой зоне доступности, в которой недоступен `PersistentVolume`. Это приведет к ошибке запуска.

      Пример параметра `spec.nodeAffinity`:

      ```yaml
      spec:
         ...
         nodeAffinity:
            required:
               nodeSelectorTerms:
               - matchExpressions:
                  - key: failure-domain.beta.kubernetes.io/zone
                    operator: In
                    values:
                       - ru-central1-d
      ```

   1. Создайте объект `PersistentVolume`:

      ```bash
      kubectl apply -f persistent-volume.yaml
      ```

   1. Убедитесь, что `PersistentVolume` создан:

      ```bash
      kubectl get pv
      ```

      В выводе команды появится объект `new-pv-test-<номер>`.

   1. Если в манифесте вы указали параметр `spec.nodeAffinity`, убедитесь, что для `PersistentVolume` применен этот параметр:

       {% list tabs group=instructions %}

       - Консоль управления {#console}

          1. В [консоли управления](https://console.yandex.cloud) выберите каталог с вашим кластером Managed Service for Kubernetes.
          1. [Перейдите](https://console.yandex.cloud/link/managed-kubernetes) в сервис **Managed Service for&nbsp;Kubernetes**.
          1. Выберите кластер Managed Service for Kubernetes.
          1. На вкладке **Ресурсы Kubernetes** выберите раздел ![db](../../_assets/console-icons/database.svg) **Хранилища** → ![tray](../../_assets/console-icons/tray.svg) **Persistent Volumes**.
          1. Найдите объект `new-pv-test-<номер>`.

              У найденного объекта посмотрите значение поля **Зона доступности**. В нем должна отображаться зона доступности. Прочерк означает, что нет привязки к зоне доступности.

       {% endlist %}

   1. Если в манифесте вы не указали параметр `spec.nodeAffinity`, вы можете добавить его. Для этого отредактируйте объект `PersistentVolume`:

      ```bash
      kubectl edit pv new-pv-test-<номер>
      ```

1. Создайте объект `PersistentVolumeClaim` на основе нового объекта `PersistentVolume`:

   1. Создайте файл `persistent-volume-claim.yaml` с манифестом `PersistentVolumeClaim`:

      ```yaml
      apiVersion: v1
      kind: PersistentVolumeClaim
      metadata:
         name: <название_PVC>
      spec:
         accessModes:
            - ReadWriteOnce
         resources:
            requests:
               storage: <размер_PV>
         storageClassName: <тип_диска>
         volumeName: new-pv-test-<номер>
      ```

      В файле задайте параметры:

      * `metadata.name` — название объекта `PersistentVolumeClaim`, который вы использовали для создания снапшота. Название можно получить с помощью команды `kubectl get pvc`.
      * `spec.resources.requests.storage` — размер `PersistentVolume`, совпадает с размером созданного диска.
      * `spec.storageClassName` — тип диска `PersistentVolume`, совпадает с типом диска у нового объекта `PersistentVolume`.
      * `spec.volumeName` — название объекта `PersistentVolume`, на основе которого создается `PersistentVolumeClaim`. Название можно получить с помощью команды `kubectl get pv`.

   1. Удалите исходный объект `PersistentVolumeClaim`, чтобы затем заменить его:

      ```bash
      kubectl delete pvc <название_PVC>
      ```

   1. Создайте объект `PersistentVolumeClaim`:

      ```bash
      kubectl apply -f persistent-volume-claim.yaml
      ```

   1. Убедитесь, что `PersistentVolumeClaim` создан:

      ```bash
      kubectl get pvc
      ```

      В выводе команды для `PersistentVolumeClaim` будет указан размер, который вы задали в YAML-файле.

1. Создайте подсеть в новой зоне доступности и перенесите группу узлов:

   {% list tabs group=instructions %}
   
   - CLI {#cli}
   
      Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../cli/quickstart.md#install).
   
      По умолчанию используется каталог, указанный при [создании](../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
      
      Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.
   
      1. Создайте подсеть:
         
         ```bash
         yc vpc subnet create \
            --name <название_подсети> \
            --zone <зона_доступности> \
            --network-id <идентификатор_сети> \
            --range <CIDR_подсети>
         ```
   
         Где:
   
         * `--name` — название подсети.
         * `--zone` — зона доступности.
         * `--network-id` — идентификатор сети, в которую входит новая подсеть.
         * `--range` — список IPv4-адресов, откуда или куда будет поступать трафик. Например, `10.0.0.0/22` или `192.168.0.0/16`. Адреса должны быть уникальными внутри сети. Минимальный размер подсети — `/28`, а максимальный размер подсети — `/16`. Поддерживается только IPv4.
   
      1. Перенесите группу узлов в новую зону доступности. Ниже приведен пример команды для переноса группы, расположенной в одной зоне:
   
         ```bash
         yc managed-kubernetes node-group update \
            --id <идентификатор_группы_узлов> \
            --location zone=<зона_доступности>,subnet-id=<идентификатор_подсети> \
            --network-interface subnets=<идентификатор_подсети>,`
                 `ipv4-address=nat,`
                 `security-group-ids=[<идентификаторы_групп_безопасности>]
         ```
   
         Где:
   
         * `id` — идентификатор группы узлов, которую вы переносите в другую зону доступности.
         * `zone` — зона доступности, в которую вы переносите группу узлов.
         * `subnet-id` и `subnets` — идентификатор новой подсети, созданной ранее.
         * `ipv4-address` — способ назначения IPv4-адреса. Значение `nat` позволяет присвоить узлам публичные и внутренние IP-адреса.
         * `security-group-ids` — список идентификаторов [групп безопасности](../../managed-kubernetes/operations/connect/security-groups.md).
   
         {% note warning %}
   
         Если вы хотите сохранить для группы узлов значения других параметров сети, также укажите их в параметре `network-interface`. Иначе группа может быть пересоздана со значениями по умолчанию. Подробнее смотрите [Изменение группы узлов Managed Service for Kubernetes](../../managed-kubernetes/operations/node-group/node-group-update.md).
   
         {% endnote %}
   
         Важно передать параметры `ipv4-address` и `security-group-ids` в команде — это позволит назначить группе узлов публичные IP-адреса и сохранить в ней группы безопасности.
   
         Команда пересоздает узлы внутри их группы в указанной зоне доступности и подсети. При пересоздании учитываются настройки развертывания — максимальное количество узлов, на которое разрешается увеличить или уменьшить размер группы по сравнению с исходным количеством узлов.
   
         {% cut "Как перенести группу узлов, расположенную в разных зонах доступности" %}
   
         В этом случае используйте команду:
   
         ```bash
         yc managed-kubernetes node-group update \
            --id <идентификатор_группы_узлов> \
            --location zone=<зона_доступности>,subnet-id=<идентификатор_подсети> \
            ...
            --location zone=<зона_доступности>,subnet-id=<идентификатор_подсети> \
            --network-interface subnets=[<идентификаторы_подсетей>],`
                 `ipv4-address=nat,`
                 `security-group-ids=[<идентификаторы_групп_безопасности>]
         ```
   
         Где:
   
         * `id` — идентификатор группы узлов, которую вы переносите в другую зону доступности.
         * `zone` — зона доступности. Укажите параметры `location` для каждой зоны доступности, в которой будет располагаться группа узлов.
         * `subnet-id` и `subnets` — идентификаторы подсетей для указанных зон доступности.
         * `ipv4-address` — способ назначения IPv4-адреса. Значение `nat` позволяет присвоить узлам публичные и внутренние IP-адреса.
         * `security-group-ids` — список идентификаторов [групп безопасности](../../managed-kubernetes/operations/connect/security-groups.md).
   
         {% endcut %}
   
   - Terraform {#tf}
   
      {% note alert %}
   
      Чтобы убедиться, что группа узлов не будет пересоздана (если вы не делаете это намеренно), изучите вывод команд `terraform plan` и `terraform apply` перед применением конфигурации.
   
      Перенести группу узлов в другую зону доступности без пересоздания можно только при наличии в конфигурационном файле блока `allocation_policy`.
   
      {% endnote %}
   
      1. Внесите следующие изменения в конфигурационный файл:
         * Добавьте манифест новой подсети (ресурс `yandex_vpc_subnet`) в зоне доступности, в которую вы хотите перенести группу узлов.
         * Измените параметры местоположения группы узлов (ресурс `yandex_kubernetes_node_group`):
           * `allocation_policy.location.subnet_id` — удалите этот параметр, если он есть в манифесте.
           * `allocation_policy.location.zone` — укажите зону доступности, в которую вы хотите перенести группу узлов.
           * `instance_template.network_interface.subnet_ids` — укажите идентификатор новой подсети. Добавьте этот параметр, если его нет в манифесте.
   
         ```hcl
         resource "yandex_vpc_subnet" "my-new-subnet" {
            name           = "<название_подсети>"
            zone           = "<зона_доступности>"
            network_id     = "<идентификатор_сети>"
            v4_cidr_blocks = ["<CIDR_подсети>"]
         }
         ...
         resource "yandex_kubernetes_node_group" "k8s-node-group" {
            allocation_policy {
               location {
                  zone = "<зона_доступности>"
               }
            }
            ...
            instance_template {
               network_interface {
                  subnet_ids = [yandex_vpc_subnet.my-new-subnet.id]
                  ...
               }
               ...
            }
            ...
         }
         ```
   
         Где:
   
         * `name` — имя подсети.
         * `zone` — зона доступности, в которую вы переносите группу узлов.
         * `network_id` — идентификатор сети, в которую входит новая подсеть.
         * `v4_cidr_blocks` — список IPv4-адресов, откуда или куда будет поступать трафик. Например, `10.0.0.0/22` или `192.168.0.0/16`. Адреса должны быть уникальными внутри сети. Минимальный размер подсети — `/28`, а максимальный размер подсети — `/16`. Поддерживается только IPv4.
         * `subnet_ids` — идентификатор новой подсети.
   
      1. Проверьте корректность конфигурационного файла.
   
         1. В командной строке перейдите в каталог, в котором расположены актуальные конфигурационные файлы Terraform с планом инфраструктуры.
         1. Выполните команду:
         
            ```bash
            terraform validate
            ```
         
            Если в файлах конфигурации есть ошибки, Terraform на них укажет.
   
      1. Подтвердите изменение ресурсов.
   
         1. Выполните команду для просмотра планируемых изменений:
         
            ```bash
            terraform plan
            ```
         
            Если конфигурации ресурсов описаны верно, в терминале отобразится список изменяемых ресурсов и их параметров. Это проверочный этап: ресурсы не будут изменены.
         
         1. Если вас устраивают планируемые изменения, внесите их:
         
            1. Выполните команду:
         
               ```bash
               terraform apply
               ```
         
            1. Подтвердите изменение ресурсов.
            1. Дождитесь завершения операции.
   
      Узлы группы будут пересозданы в указанной зоне доступности и подсети. При пересоздании учитываются настройки развертывания — максимальное количество узлов, на которое разрешается увеличить или уменьшить размер группы по сравнению с исходным количеством узлов.
   
   {% endlist %}

1. Верните прежнее количество подов контроллера `StatefulSet`:

   ```bash
   kubectl scale statefulset <название_контроллера> --replicas=<количество_подов>
   ```

   Поды запустятся в перенесенной группе узлов.

   В команде укажите параметры:

   * Название контроллера `StatefulSet`. Его можно получить с помощью команды `kubectl get statefulsets`.
   * Количество подов, которое было до масштабирования контроллера.

1. Убедитесь, что поды запущены в перенесенной группе узлов:

   ```bash
   kubectl get po --output wide
   ```

   Вывод команды показывает, в каких узлах запущены поды.

1. Удалите неиспользуемый объект `PersistentVolume` (в статусе `Released`).

   1. Получите название объекта `PersistentVolume`:

      ```bash
      kubectl get pv
      ```

   1. Удалите объект `PersistentVolume`:

      ```bash
      kubectl delete pv <название_PV>
      ```

### Постепенная миграция stateless- и stateful-нагрузки {#gradual-migration}

Ниже представлена инструкция по постепенной миграции нагрузки из старой группы узлов в новую. Инструкцию по миграции объектов `PersistentVolume` и `PersistentVolumeClaim` смотрите в подразделе [Миграция stateful-нагрузки](#stateful).

1. [Создайте новую группу узлов](../../managed-kubernetes/operations/node-group/node-group-create.md) Managed Service for Kubernetes в новой зоне доступности.

1. Запретите запуск новых подов в старой группе узлов:

   ```bash
   kubectl cordon -l yandex.cloud/node-group-id=<идентификатор_старой_группы_узлов>
   ```

1. Для каждого узла из старой группы узлов выполните команду:

   ```bash
   kubectl drain <имя_узла> --ignore-daemonsets --delete-emptydir-data
   ```

   Поды постепенно переместятся в новую группу узлов.

1. Убедитесь, что поды запущены в новой группе узлов:

   ```bash
   kubectl get po --output wide
   ```

1. [Удалите старую группу узлов](../../managed-kubernetes/operations/node-group/node-group-delete.md).