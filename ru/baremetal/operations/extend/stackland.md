---
title: Создать кластер {{ baremetal-extend-stackland-name }}
description: Следуя этой инструкции, вы сможете создать кластер {{ baremetal-extend-stackland-name }} на серверах {{ baremetal-name }}.
alternate:
  - href: ru/baremetal/operations/extend/stackland.md
    type: text/markdown
    title: Markdown version
---

# Создать кластер {{ baremetal-extend-stackland-name }}

[{{ baremetal-extend-stackland-name }}](../../concepts/extend/stackland.md) автоматически подготавливает серверы и разворачивает на них кластер {{ stackland-name }}. В консоли управления {{ yandex-cloud }} можно отправить заявку на подключение решения, а с помощью CLI — самостоятельно создать кластер.


## Перед началом работы {#before-you-begin}

Перед отправкой заявки подготовьте описание задачи и определите, какие компоненты {{ stackland-name }} планируете использовать.

Чтобы создать кластер с помощью CLI, подготовьте:

* лицензионный ключ {{ stackland-name }} для работы в [офлайн-режиме](../../../stackland/concepts/licensing.md#offline-mode);
* публичный SSH-ключ и пароль пользователя `root` для доступа к [серверу Bastion](../../concepts/extend/stackland.md#bastion).

Пароль можно [сохранить в секрете](../../../lockbox/operations/secret-create.md) {{ lockbox-name }}. В этом случае в запросе на создание кластера достаточно указать ссылку на секрет.

Определите количество и конфигурации серверов для каждой [роли узлов](../../concepts/extend/stackland.md#stackland-servers). Выберите конфигурацию сервера Bastion. На [витрине конфигураций]({{ link-console-main }}/link/baremetal/servers/configs) проверьте, достаточно ли свободных серверов в выбранном [пуле](../../concepts/servers.md#server-pools).

Проверьте [квоты](../../concepts/limits.md) на серверы, приватные подсети и виртуальные сегменты сети (VRF). Для кластера из примера в этой инструкции потребуется [арендовать](../../concepts/servers.md#server-lease) четыре сервера — три для узлов с ролью `combined` и один для Bastion.

{{ baremetal-name }} автоматически создаст приватную подсеть и VRF для кластера. Заранее создавать подсеть и указывать ее диапазон IP-адресов не нужно.

{% note warning %}

Если вы добавляете в кластер уже арендованные серверы, {{ baremetal-extend-stackland-name }} переустановит на них операционную систему. Все данные на дисках этих серверов будут удалены.

{% endnote %}


## Отправить заявку или создать кластер {#create-cluster}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог, из которого хотите отправить заявку.
  1. [Перейдите]({{ link-console-main }}/link/baremetal) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_baremetal }}**.
  1. На панели слева выберите **{{ ui-key.yacloud.baremetal.label_extend }}**, затем — **{{ ui-key.yacloud.baremetal.label_extend-stackland }}**.
  1. Нажмите кнопку **{{ ui-key.yacloud.baremetal.extend.StacklandListPage.leaveRequest }}**.
  1. Опишите задачу, которую планируете решать с помощью {{ stackland-name }}.
  1. Выберите компоненты {{ stackland-name }}, которые планируете использовать.
  1. Заполните контактные данные и нажмите кнопку **{{ ui-key.yacloud.baremetal.extend.RequestClusterDialog.actionSubmit }}**.

  Специалист {{ yandex-cloud }} свяжется с вами по указанным контактам, чтобы уточнить требования и порядок предоставления решения.

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  Если CLI уже установлен, [обновите его до актуальной версии](../../../cli/operations/update-cli.md#update).

  1. Посмотрите описание команды CLI для создания кластера:

     ```bash
     yc baremetal v2 extend stackland-cluster create --help
     ```

  1. Получите список доступных версий {{ stackland-name }}:

     ```bash
     yc baremetal v2 extend stackland-cluster list-stackland-versions
     ```

  1. Получите список конфигураций серверов:

     ```bash
     yc baremetal configuration list
     ```

     Сохраните идентификаторы конфигураций для узлов кластера и сервера Bastion. Убедитесь, что конфигурации узлов соответствуют [требованиям {{ stackland-name }}](../../../stackland/quickstart.md#infrastructure).

  1. Создайте YAML-шаблон запроса:

     ```bash
     yc baremetal v2 extend stackland-cluster create \
       --example-yaml > stackland-cluster.yaml
     ```

     Удалите из шаблона неиспользуемые поля. Если в поле перечислены варианты значений через знак `|`, оставьте одно значение. Чтобы {{ baremetal-name }} автоматически выбрал диапазон адресов приватной подсети, удалите поле `cluster.cidr`.

  1. Откройте файл `stackland-cluster.yaml` и заполните основные параметры:

     * `cloud_id` и `folder_id` — идентификаторы [облака](../../../resource-manager/operations/cloud/get-id.md) и [каталога](../../../resource-manager/operations/folder/get-id.md), в которых вы создаете кластер. Укажите оба обязательных параметра на верхнем уровне файла, вне блока `cluster`.
     * `cluster.name` — имя кластера, уникальное в пределах каталога.
     * `cluster.description` — описание кластера. Необязательный параметр.
     * `cluster.annotations` — метки кластера в виде пар `ключ: значение`. Необязательный параметр.
     * `cluster.hardware_pool_id` — идентификатор выбранного пула серверов.
     * `cluster.preset` — пресет кластера. В этой инструкции используется `FULL`.
     * `cluster.version` — версия {{ stackland-name }} из полученного списка.

  1. Настройте сервер Bastion:

     * В `cluster.bastion_node.configuration_id` укажите идентификатор конфигурации сервера.
     * В блоке `cluster.bastion_spec.password` задайте пароль пользователя `root` одним из способов:

       * `password_lockbox_secret` — ссылка на секрет {{ lockbox-name }}. В поле `secret_id` укажите идентификатор секрета, а в поле `key` — ключ, по которому хранится пароль. По умолчанию используется текущая версия секрета. Чтобы выбрать другую версию, укажите ее идентификатор в поле `version_id`.

       * `password_plain_text` — пароль в открытом виде.

     * В блоке `cluster.bastion_spec.ssh_key` укажите публичный SSH-ключ одним из способов:

       * `ssh_public_key_text` — содержимое публичного SSH-ключа.
       * `user_ssh_id` — идентификатор существующего SSH-ключа пользователя.

     В каждом из блоков `password` и `ssh_key` оставьте только один способ передачи значения, остальные поля удалите из шаблона.

  1. В блоке `cluster.host_roles` оставьте только нужные роли. Используйте `controlplane` для управляющих узлов, `worker` для рабочих узлов и `combined` для узлов, которые совмещают обе роли.

     Для каждой роли укажите список групп серверов. Серверы одной группы должны иметь одинаковую конфигурацию. Ранее арендованные серверы должны находиться в выбранном каталоге и пуле.

     Группу можно сформировать тремя способами:

     * **Только новые серверы.** Укажите `configuration_id` — идентификатор конфигурации и `node_count` — количество серверов, которые нужно арендовать. Поле `server_ids` удалите из шаблона.

     * **Только ранее арендованные серверы.** Перечислите их идентификаторы в `server_ids`, а в `node_count` укажите количество этих серверов. Если группа состоит только из серверов в [своей конфигурации](../../concepts/server-custom-configurations.md#custom), `configuration_id` можно не указывать.

     * **Ранее арендованные и новые серверы.** Укажите `configuration_id`, перечислите идентификаторы арендованных серверов в `server_ids`, а в `node_count` задайте итоговое количество серверов в группе. Недостающие серверы {{ baremetal-name }} закажет автоматически.

     Значение `node_count` должно быть не меньше количества идентификаторов в `server_ids`. Если нужно арендовать новые серверы, параметр `configuration_id` обязателен.

     {% cut "Пример группы из ранее арендованных и новых серверов" %}

     В примере из пяти управляющих узлов три размещаются на ранее арендованных серверах и два — на новых. Для трех рабочих узлов используются новые серверы.

     ```yaml
     host_roles:
       controlplane:
         - configuration_id: "<идентификатор_конфигурации_управляющих_узлов>"
           node_count: 5
           server_ids:
             - "<идентификатор_сервера_1>"
             - "<идентификатор_сервера_2>"
             - "<идентификатор_сервера_3>"
       worker:
         - configuration_id: "<идентификатор_конфигурации_рабочих_узлов>"
           node_count: 3
     ```

     {% endcut %}

  1. В `cluster.license` укажите лицензионный ключ в формате Base64 без переносов строк. Например, чтобы закодировать содержимое файла `license.json`, выполните команду:

     ```bash
     base64 < license.json | tr -d '\n' > license.base64
     ```

     Скопируйте содержимое файла `license.base64` в поле `cluster.license`. Такой способ позволяет передать ключ без дополнительного экранирования символов JSON.

  1. При необходимости задайте дополнительные параметры:

     * `cluster.cluster_domain` — базовый DNS-домен кластера. По умолчанию — `stackland.internal`.
     * `cluster.settings.public_network_access` — [доступ серверов кластера в публичную сеть](../../concepts/extend/stackland.md#public-network-access). Укажите `ENABLED`, чтобы включить доступ через Bastion, или `DISABLED`, чтобы отключить его. По умолчанию доступ отключен.

     {% note info %}

     Параметр `public_network_access` задается только при создании кластера. Подключение пользователей к кластеру через OpenVPN доступно при любом значении этого параметра.

     {% endnote %}

  1. Проверьте файл запроса. Если вы указали в `server_ids` ранее арендованные серверы, убедитесь, что сохранили все нужные данные с их дисков.

     {% cut "Пример файла stackland-cluster.yaml для трех узлов с ролью combined" %}

     В примере все серверы новые. Узлы кластера получают доступ к публичной сети через Bastion. Пароль пользователя `root` для Bastion хранится в секрете {{ lockbox-name }} по ключу `password`.

     ```yaml
     cloud_id: "<идентификатор_облака>"
     folder_id: "<идентификатор_каталога>"
     cluster:
       name: "stackland-cluster"
       hardware_pool_id: "<идентификатор_пула>"
       preset: FULL
       version: "<версия_stackland>"
       license: "<лицензионный_ключ_в_base64>"
       cluster_domain: "stackland.internal"
       bastion_node:
         configuration_id: "<идентификатор_конфигурации_bastion>"
       bastion_spec:
         password:
           password_lockbox_secret:
             secret_id: "<идентификатор_секрета>"
             version_id: "<идентификатор_версии_секрета>"
             key: "password"
         ssh_key:
           ssh_public_key_text: "<публичный_ssh_ключ>"
       host_roles:
         combined:
           - configuration_id: "<идентификатор_конфигурации_узлов>"
             node_count: 3
       settings:
         public_network_access: ENABLED
     ```

     {% endcut %}

     Полное описание полей приведено в [справочнике команды](../../cli-ref/v2/extend/stackland-cluster/create.md).

  1. Создайте кластер:

     ```bash
     yc baremetal v2 extend stackland-cluster create \
       --request-file stackland-cluster.yaml \
       --async
     ```

     Где:

     * `--request-file` — путь к файлу запроса.
     * `--async` — выполнить команду, не дожидаясь завершения операции.

     Сохраните идентификатор кластера из поля `metadata.stackland_cluster_id` и идентификатор операции из поля `id`.

{% endlist %}


## Проверить состояние кластера {#check-status}

Создание кластера занимает несколько часов. Если вы используете ранее арендованные серверы, на очистку дисков большого объема может потребоваться дополнительное время.

Во время установки {{ stackland-name }} серверы могут несколько раз перезагрузиться. Запускать установщик `sladm` на Bastion вручную не нужно.

Даже если у всех серверов [статус](../../concepts/servers.md#server-status) `RUNNING`, кластер еще может быть в состоянии `CREATING`. Дождитесь перехода кластера в состояние `RUNNING`.

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором создается кластер.
  1. [Перейдите]({{ link-console-main }}/link/baremetal/extend) в раздел **{{ ui-key.yacloud.baremetal.label_extend }}** сервиса **{{ ui-key.yacloud.iam.folder.dashboard.label_baremetal }}** и выберите **{{ ui-key.yacloud.baremetal.label_extend-stackland }}**.
  1. Найдите кластер в списке и проверьте его статус. Чтобы посмотреть роли узлов, конфигурации серверов, приватные IP-адреса и сведения о Bastion, откройте страницу кластера.

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды CLI для получения информации о кластере:

     ```bash
     yc baremetal v2 extend stackland-cluster get --help
     ```

  1. Получите информацию о кластере:

     ```bash
     yc baremetal v2 extend stackland-cluster get \
       --cloud-id <идентификатор_облака> \
       --folder-id <идентификатор_каталога> \
       --id <идентификатор_кластера> \
       --format yaml
     ```

     Где:

     * `--cloud-id` — идентификатор облака.
     * `--folder-id` — идентификатор каталога.
     * `--id` — идентификатор кластера. Его также можно узнать в поле `stackland_cluster_id` в [списке кластеров](../../cli-ref/v2/extend/stackland-cluster/list.md).
     * `--format` — формат вывода.

     Пока в поле `state` указано `CREATING`, периодически повторяйте команду `get`.

     Пример результата для готового кластера:

     ```text
     stackland_cluster_id: a0h123456789********
     ...
     state: RUNNING
     ...
     credentials_lockbox_secret_id: e6q123456789********
     ...
     subdomains:
       console: console.sys.stackland.internal
       ...
     ```

     Для [подключения к кластеру](#connect) сохраните идентификатор секрета {{ lockbox-name }} из поля `credentials_lockbox_secret_id` и доменное имя консоли {{ stackland-name }} из поля `subdomains.console`.

  1. Если нужно проверить результат операции создания кластера, получите список операций:

     ```bash
     yc baremetal v2 extend stackland-cluster list-stackland-cluster-operations \
       --cloud-id <идентификатор_облака> \
       --folder-id <идентификатор_каталога> \
       --id <идентификатор_кластера> \
       --format yaml
     ```

     Найдите операцию по идентификатору, который команда `create` вернула в поле `id`. Значение `true` в поле `done` означает, что операция завершена. Если кластер перешел в состояние `ERROR`, проверьте сообщение в поле `error.message`.

     Актуальное состояние кластера возвращает команда `get`. В поле `response.state` завершенной операции может сохраниться значение `CREATING`.

{% endlist %}

После создания кластера [проверьте срок аренды и настройки автопродления](../servers/get-info.md) каждого нового сервера, включая Bastion.


## Подключиться к кластеру {#connect}

При развертывании кластера {{ baremetal-name }} автоматически настраивает OpenVPN на [сервере Bastion](../../concepts/extend/stackland.md#bastion) и создает в {{ lockbox-name }} секрет `baremetal-extend-<идентификатор_кластера>`. В нем хранятся конфигурации OpenVPN и `kubectl`, а также секреты {{ stackland-name }} по ключу `stackland_secrets`.

В CLI [запросите информацию о кластере](#check-status) командой `yc baremetal v2 extend stackland-cluster get` или [список кластеров](../../cli-ref/v2/extend/stackland-cluster/list.md) командой `yc baremetal v2 extend stackland-cluster list`. Укажите параметр `--format yaml`.

Обе команды возвращают идентификатор секрета {{ lockbox-name }} в поле `credentials_lockbox_secret_id` и доменные имена [компонентов {{ stackland-name }}](../../../stackland/quickstart.md#verification) в блоке `subdomains`.

Фрагмент ответа для кластера с доменом по умолчанию:

```yaml
credentials_lockbox_secret_id: e6q123456789********
subdomains:
  console: console.sys.stackland.internal
  dashboard: dashboard.sys.stackland.internal
  grafana: grafana.sys.stackland.internal
  prometheus: prometheus.sys.stackland.internal
  alertmanager: alertmanager.sys.stackland.internal
```

Убедитесь, что у вас есть [права на получение содержимого секрета](../../../lockbox/quickstart.md#roles). Сохраните конфигурации OpenVPN и `kubectl` на компьютере в папке с ограниченным доступом.

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором создали кластер.
  1. [Перейдите]({{ link-console-main }}/link/lockbox) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_lockbox }}**.
  1. В меню слева выберите **{{ ui-key.yacloud.lockbox.routes.label_section-secrets }}**.
  1. Откройте секрет `baremetal-extend-<идентификатор_кластера>` и выберите его текущую версию.
  1. [Получите значения ключей](../../../lockbox/operations/secret-get-info.md#secret-contents) и сохраните их в файлы:

     * `openvpn_config` — в файл `stackland.ovpn`.
     * `kube_config` — в файл `kubeconfig.yaml`.

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды для получения содержимого секрета:

     ```bash
     yc lockbox payload get --help
     ```

  1. Сохраните конфигурацию OpenVPN в файл `stackland.ovpn`:

     ```bash
     yc lockbox payload get \
       --id <идентификатор_секрета> \
       --key openvpn_config > stackland.ovpn
     ```

     Где:

     * `--id` — идентификатор секрета из поля `credentials_lockbox_secret_id`.
     * `--key` — ключ, по которому хранится конфигурация.

  1. Сохраните конфигурацию для `kubectl` в файл `kubeconfig.yaml`:

     ```bash
     yc lockbox payload get \
       --id <идентификатор_секрета> \
       --key kube_config > kubeconfig.yaml
     ```

{% endlist %}

1. Установите на компьютер клиент OpenVPN, например [OpenVPN Connect](https://openvpn.net/client/).
1. Импортируйте в клиент файл `stackland.ovpn` и установите VPN-соединение с сервером Bastion.

1. Откройте консоль управления {{ stackland-name }} по HTTPS. Используйте доменное имя из поля `subdomains.console`. Для домена по умолчанию адрес консоли — `https://console.sys.stackland.internal`.

   Дашборд кластера, {{ grafana-name }}, {{ prometheus-name }} и Alertmanager также доступны по HTTPS. Используйте доменные имена из соответствующих полей блока `subdomains`.

1. Чтобы проверить доступ к API {{ k8s }}, [установите kubectl]({{ k8s-docs }}/tasks/tools/#kubectl) и выполните команду в каталоге с файлом `kubeconfig.yaml`:

   ```bash
   kubectl --kubeconfig kubeconfig.yaml get nodes
   ```

   Убедитесь, что в списке есть все узлы кластера и для каждого из них в столбце `STATUS` указано `Ready`.

   Адрес API {{ k8s }} указан в поле `server` файла `kubeconfig.yaml`, например `https://api.sys.stackland.internal:6443`.


#### Полезные ссылки {#see-also}

* [{#T}](../../concepts/extend/stackland.md)
* [Подготовка к работе с {{ stackland-name }}](../../../stackland/quickstart.md#prerequisites)
* [Установка {{ stackland-name }} на {{ baremetal-name }}](../../../stackland/tutorials/install-on-yc-bms.md)
