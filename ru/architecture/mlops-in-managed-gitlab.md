---
title: Поддержка жизненного цикла MLOps в {{ yandex-cloud }}
description: В этом руководстве вы настроите жизненный цикл моделей машинного обучения в инфраструктуре {{ yandex-cloud }} с использованием {{ mgl-full-name }} и ML Registry.
keywords:
  - машинное обучение
  - Managed GitLab
  - MLOps
noIndex: true
alternate:
  - href: ru/architecture/mlops-in-managed-gitlab.md
    type: text/markdown
    title: Markdown version
---

# Управление жизненным циклом MLOps с помощью ML Registry в {{ mgl-full-name }}

В течение жизненного цикла модели машинного обучения выполняются разработка, обучение модели, оценка качества и внедрение модели. В данном руководстве рассматриваются возможности платформы {{ GL }} для хранения и версионирования ML‑артефактов, которые возникают при экспериментах с ML-моделью, в инфраструктуре {{ yandex-cloud }}. В экспериментах меняются гиперпараметры модели — настройки, которые задаются до начала обучения модели и определяют ее архитектуру, стратегию обучения и общее поведение. В отличие от параметров модели (весов, коэффициентов), которые подбираются в процессе обучения на данных, гиперпараметры не изменяются автоматически — их выбирает исследователь или ML-инженер.

Жизненный цикл разработки и тестирования модели в среде {{ GL }} отображен на схеме:

![mlops-pipeline](../_assets/architecture/mlops.svg)

В качестве среды разработки и тестирования используется виртуальная машина из публичного образа [Ubuntu 24.04 LTS OSLogin](/marketplace/products/yc/ubuntu-2404-lts-oslogin). Масштабируемый управляемый сервис [{{ mgl-full-name }}](../managed-gitlab/index.yaml) обеспечивает работу инстанса {{ GL }} с предустановленным пакетом [ML Registry]({{ gl.docs }}/user/project/ml/model_registry/). Благодаря этому вы можете пользоваться следующими инструментами MLOps:

* Реестр моделей (Model Registry) для логирования метрик, анализа экспериментов по применению модели и оценки качества.
* Каталог экспериментов (Model Experiments) для управления хранением и версионированием модели.

Для интеграции модели с ML Registry используется [библиотека Python API](https://mlflow.org/docs/latest/api_reference/python_api/index.html) платформы MLFlow.

Кроме сервиса {{ mgl-name }}, для работы с исходным кодом модели используется сервис [{{ compute-full-name }}](../compute/index.yaml), а для сетевой инфраструктуры — [{{ vpc-full-name }}](../vpc/index.yaml).

## Системная архитектура {#architecture}

### Сеть {#network}

В инфраструктуре решения создается [облачная сеть](../vpc/concepts/network.md#network) {{ vpc-name }} `net-gitlab`.

#### Подсети {#subnets}

В сети `net-gitlab` создается [подсеть](../vpc/concepts/network.md#subnet) в выбранной [зоне доступности](../overview/concepts/geo-scope.md) для размещения инстанса {{ mgl-name }} и ВМ.

#### Группы безопасности {#security-groups}

Сетевой доступ к ресурсам инфраструктуры разграничен с помощью [группы безопасности](../vpc/concepts/security-groups.md). [Подробнее о настройке правил группы безопасности для {{ mgl-name }}](../managed-gitlab/operations/configure-security-group.md).

#### Адреса ресурсов {#addresses}

В создаваемой инфраструктуре используются [публичный IP-адрес](../vpc/concepts/address.md#public-addresses) для создаваемой ВМ и URL-адрес инстанса {{ GL }} в домене `gitlab.yandexcloud.net`.

### {{ mgl-name }} {#gitlab}

[Инстанс {{ GL }}](../managed-gitlab/concepts/) развертывается в ВМ под управлением [сервиса {{ mgl-name }}](../managed-gitlab/index.yaml). Доступ к инстансу осуществляется по его адресу через стандартный веб-интерфейс {{ GL }}.

Чтобы выполнять задания {{ GL }} CI/CD, для инстанса {{ mgl-name }} создается и настраивается {{ GLR }}.

### {{ compute-name }} {#compute}

Для локального тестирования и загрузки изменений в репозиторий с исходным кодом модели используется виртуальная машина из публичного образа [Ubuntu 24.04 LTS OSLogin](/marketplace/products/yc/ubuntu-2404-lts-oslogin). Отдельная ВМ может использоваться для развертывания {{ GLR }}.

## Тестовая модель {#sample-ml}

Тестовая ML-модель, развертываемая в этом руководстве, симулирует цикл разработки и версионирования модели кредитного конвейера. Модель адаптирована для использования в облачной инфраструктуре.

Чтобы развернуть среду разработки модели в облачной среде {{ yandex-cloud }}:

1. [Подготовьте облако к работе](#before-you-begin).
1. [Создайте инфраструктуру](#deploy).
1. [Создайте проект и настройте окружение](#project).
1. [Создайте эксперимент и версию модели](#experiment).

Если созданные ресурсы вам больше не нужны, [удалите их](#clear-out).

## Подготовьте облако к работе {#before-you-begin}

{% include [before-you-begin](../_tutorials/_tutorials_includes/before-you-begin.md) %}

### Необходимые платные ресурсы {#paid-resources}

* Инстанс {{ mgl-name }}: вычислительные ресурсы, объем хранимых данных и резервных копий ([тарифы {{ mgl-full-name }}](../managed-gitlab/pricing.md)).
* Виртуальные машины: вычислительные ресурсы и хранилище ([тарифы {{ compute-full-name }}](../compute/pricing.md)).
* Публичные IP-адреса ВМ и исходящий трафик из {{ yandex-cloud }} в интернет ([тарифы {{ vpc-full-name }}](../vpc/pricing.md)).
* Для управляемого раннера — [NAT-шлюз и исходящий через него трафик](../vpc/pricing.md#nat-gateways).

## Создайте инфраструктуру {#deploy}

{% note info %}

Прежде чем приступать к созданию инфраструктуры, [убедитесь](../quota-manager/operations/list-quotas.md), что в вашем [облаке](../resource-manager/concepts/resources-hierarchy.md#cloud) достаточно свободных [квот](../quota-manager/concepts/index.md) на ресурсы.

{% endnote %}

{% list tabs group=instructions %}

- Вручную {#manual}

  1. [Создайте сеть](../vpc/operations/network-create.md) с именем `net-gitlab`. При создании сети отключите опцию **{{ ui-key.yacloud.vpc.networks.create.field_is-default }}**.
  1. В сети `net-gitlab` [создайте](../vpc/operations/subnet-create.md) подсеть в зоне доступности `{{ region-id }}-a` со следующими параметрами:
      * **{{ ui-key.yacloud.vpc.subnetworks.create.field_name }}** — `subnet-gitlab-a`.
      * **{{ ui-key.yacloud.vpc.subnetworks.create.field_zone }}** — `{{ region-id }}-a`.
      * **{{ ui-key.yacloud.vpc.subnetworks.create.field_ip }}** — `10.16.0.0/24`.
  1. В сети `net-gitlab` [создайте группу безопасности](../vpc/operations/security-group-create.md) с именем `gitlab-sg` для работы [инстанса {{ mgl-name }}](../managed-gitlab/concepts/index.md#instance) и ВМ. Настройте правила в этой группе безопасности [по инструкции](../managed-gitlab/operations/configure-security-group.md).
  1. [Создайте](../iam/operations/sa/create.md) сервисный аккаунт `gitlab-sa` и [назначьте](../iam/operations/sa/assign-role-for-sa.md) ему [роли](../iam/concepts/access-control/roles.md) `compute.admin`, `vpc.admin` и `iam.serviceAccounts.user`.
  1. [Создайте и активируйте инстанс {{ GL }}](../managed-gitlab/operations/instance/instance-create.md) любой подходящей конфигурации. При создании инстанса укажите созданные ранее подсеть и группу безопасности.
  1. [Создайте ВМ из публичного образа Ubuntu 24.04 LTS OSLogin](../compute/operations/images-with-pre-installed-software/create.md) с именем `vm-mlops` в зоне доступности `{{ region-id }}-a` и созданной ранее подсети. Назначьте ВМ публичный IP-адрес и выберите группу безопасности `gitlab-sg`.
  1. В группе `gitlab-sg` [разрешите](../vpc/operations/security-group-add-rule.md) входящий трафик по TCP на порт `22` с публичного IP-адреса вашего компьютера и на порты `22` и `2222` с публичного IP-адреса ВМ `vm-mlops`. Для подключения к {{ GL }} по SSH и загрузки пакетов разрешите исходящий трафик по TCP на порты `22`, `2222` и `80` к `0.0.0.0/0`.

- {{ TF }} {#tf}

    1. {% include [terraform-install-without-setting](../_includes/mdb/terraform/install-without-setting.md) %}
    1. {% include [terraform-authentication](../_includes/mdb/terraform/authentication.md) %}
    1. {% include [terraform-setting](../_includes/mdb/terraform/setting.md) %}
    1. {% include [terraform-configure-provider](../_includes/mdb/terraform/configure-provider.md) %}

    1. Скачайте в ту же рабочую директорию файл конфигурации [ml-ops-managed-gitlab.tf](https://github.com/yandex-cloud-examples/yc-ml-ops-managed-gitlab/blob/main/ml-ops-managed-gitlab.tf).

        В этом файле описаны:

        * [сеть](../vpc/concepts/network.md#network);
        * [подсеть](../vpc/concepts/network.md#subnet);
        * правила [группы безопасности по умолчанию](../vpc/concepts/security-groups.md#default-security-group) для инстанса {{ mgl-name }} и ВМ;
        * инстанс {{ mgl-name }};
        * ВМ с образом [Ubuntu 24.04 LTS OSLogin](/marketplace/products/yc/ubuntu-2404-lts-oslogin);
        * сервисный аккаунт.

    1. Укажите в файле `ml-ops-managed-gitlab.tf` значения параметров:

        * `instance_name` — название инстанса {{ GL }};
        * `instance_login` — логин администратора инстанса {{ GL }};
        * `instance_email` — адрес электронной почты администратора;
        * `instance_domain` — доменное имя инстанса в формате `<имя>.gitlab.yandexcloud.net`.
        * `vm_username` — логин для подключения к ВМ по SSH. Оставьте значение `ubuntu`.
        * `vm_public_key` — абсолютный путь к [публичному SSH-ключу](../compute/operations/vm-connect/ssh.md#creating-ssh-keys).
        * `sa_folder_id` — идентификатор каталога, в котором создается сервисный аккаунт.

    1. Проверьте корректность файлов конфигурации {{ TF }} с помощью команды:

        ```bash
        terraform validate
        ```

        Если в файлах конфигурации есть ошибки, {{ TF }} на них укажет.

    1. Создайте необходимую инфраструктуру:

        {% include [terraform-apply](../_includes/mdb/terraform/apply.md) %}

        {% include [explore-resources](../_includes/mdb/terraform/explore-resources.md) %}

    1. Когда статус инстанса {{ GL }} изменится на **Running**, [активируйте инстанс](../managed-gitlab/operations/instance/instance-create.md#activate). Ссылка для активации придет на адрес, указанный в параметре `instance_email`.

{% endlist %}

## Создайте проект и настройте окружение {#project}

1. [Создайте проект {{ GL }}]({{ gl.docs }}/ee/user/project/), выберите на стартовой странице **Import project** и укажите настройки импорта:

   * **Import project from** — **Repository by URL**.
   * **Git Repository URL** — `https://github.com/yandex-cloud-examples/yc-ml-ops-managed-gitlab.git`
   * **Project name** — `gitlab-mlflow`.

1. Разверните [раннер](../managed-gitlab/concepts/index.md#runners) для созданного проекта {{ GL }} с помощью [инструкции](../managed-gitlab/tutorials/install-gitlab-runner.md). При создании раннера в {{ GL }} установите чекбокс **Run untagged jobs**. Задания проекта не содержат тегов.

   * Если вы устанавливаете раннер вручную, создайте ВМ с публичным IP-адресом в подсети `subnet-gitlab-a`. Перед регистрацией раннера [установите Docker Engine](https://docs.docker.com/engine/install/ubuntu/) на эту ВМ. При регистрации для этого проекта выберите исполнителя (`executor`) `docker` и укажите образ по умолчанию `python:3.10.14-slim`.
   * Если вы создаете раннер в консоли управления, [настройте NAT-шлюз](../vpc/operations/create-nat-gateway.md) для подсети `subnet-gitlab-a`, чтобы воркеры могли загружать образы и пакеты. Укажите сервисный аккаунт `gitlab-sa`.

   Для ВМ с раннером или его воркеров выберите группу безопасности `gitlab-sg`, если [создали инфраструктуру](#deploy) вручную. Если использовали {{ TF }}, оставьте группу безопасности по умолчанию сети `net-gitlab`.

### Настройте переменные окружения {#variables}

1. Откройте проект {{ GL }} `gitlab-mlflow`.
1. На панели слева перейдите в раздел **Settings** и во всплывающем списке выберите пункт **Access Tokens**.
1. Задайте параметры нового токена:
   * **Token name** — `mlflow`.
   * **Select a role** — `Maintainer`.
   * **Select scopes** — `api`, `manage_runner`, `read_repository`, `write_repository`.
1. Нажмите кнопку **Create project access token**.
1. Скопируйте значение созданного токена.
1. Выберите слева вкладку **Settings**, а во всплывающем списке — **CI/CD**.
1. В разделе **Variables** нажмите кнопку **Expand**.
1. Добавьте переменные окружения:
      * `MLFLOW_TRACKING_TOKEN` — созданный токен.
      * `MLFLOW_TRACKING_URI` — `https://<домен_инстанса>/api/v4/projects/<идентификатор_проекта>/ml/mlflow`. Укажите полное доменное имя инстанса, например `my-instance.gitlab.yandexcloud.net`. Чтобы скопировать идентификатор проекта, на главной странице проекта `gitlab-mlflow` в правом верхнем углу откройте меню ![image](../_assets/console-icons/ellipsis-vertical.svg) **Actions** и выберите **Copy project ID**.
      * `REPO_TOKEN` — созданный токен.

      Для добавления переменной:
      * Нажмите кнопку **Add variable**.
      * В появившемся окне в поле **Key** укажите имя переменной, в поле **Value** — значение переменной.
      * Нажмите кнопку **Add variable**.

## Создайте эксперимент и версию модели {#experiment}

1. [Подключитесь](../compute/operations/vm-connect/ssh.md) к ВМ `vm-mlops` по [SSH](https://yandex.cloud/ru/docs/glossary/ssh-keygen).
1. [Добавьте](https://docs.gitlab.com/user/ssh/) SSH-ключ для безопасного доступа к {{ GL }}.
1. [Склонируйте](https://docs.gitlab.com/topics/git/clone/) репозиторий проекта `gitlab-mlflow` с помощью SSH.

1. Перейдите в директорию с репозиторием. Если вы впервые работаете с Git на этой ВМ, [укажите имя и адрес электронной почты автора коммитов]({{ gl.docs }}/topics/git/how_to_install_git/#configure-git).
1. Создайте ветку `mlops-experiment-1`:

   ```bash
   git checkout -b mlops-experiment-1
   ```

1. Внесите изменения в параметры модели в файле `loan_prediction.py`, например поменяйте параметр `RANDOM_SEED`.
1. Загрузите изменения на {{ GL }}:

   ```bash
   git add -A
   git commit -m "Change model parameter"
   git push -u origin mlops-experiment-1
   ```

1. Откройте проект {{ GL }} `gitlab-mlflow` и [создайте мерж-реквест]({{ gl.docs }}/user/project/merge_requests/creating_merge_requests/) из созданной ветки. Автоматически будет создан сценарий обучения и тестирования измененной модели.

1. Запустите сценарий:
    1. На панели слева выберите пункт **Build**.
    1. В выпадающем списке выберите пункт **Pipelines**.
    1. Нажмите кнопку ![image](../_assets/console-icons/play-fill.svg) в колонке **Actions** и выберите **trigger_train**.

    Откройте дочерний пайплайн и дождитесь успешного завершения заданий `train-candidate` и `publish-metrics-comment`. Убедитесь, что в мерж-реквесте появился комментарий с метриками.

1. Создайте реестр версий модели:
   1. На панели слева выберите пункт **Deploy**.
   1. В выпадающем списке выберите пункт **Model Registry**.
   1. Нажмите кнопку **Create/import model** и выберите **Create new model**.
   1. Укажите имя модели `loan-prediction-demo` и нажмите кнопку **Create**.

1. Проверьте результаты эксперимента:
   1. На панели слева выберите пункт **Analyze**.
   1. В выпадающем списке выберите пункт **Model Experiments**.
   1. Выберите в списке справа эксперимент `Loan_prediction` и перейдите на вкладку **Runs**. В списке отображаются все методы для обучения модели, их параметры и результаты обучения.
   1. Нажмите на элемент списка в колонке **Name**. На вкладке **Artifacts** отображаются артефакты обучения выбранного метода модели.
   1. Нажмите кнопку **Promote run** для регистрации версии модели. Выберите в поле **Model** модель `loan-prediction-demo` из выпадающего списка, укажите в поле **Version** версию `0.0.1` и нажмите кнопку **Promote**. В реестр версий будет добавлена новая версия и все артефакты ее обучения.

## Удалите созданные ресурсы {#clear-out}

Сначала [удалите ВМ с раннером](../compute/operations/vm-control/vm-delete.md) или [управляемый раннер](../managed-gitlab/operations/runner.md#delete). Если вы настроили NAT-шлюз, [отвяжите от подсети и удалите таблицу маршрутизации](../vpc/operations/delete-route-table.md), затем [удалите шлюз](../vpc/operations/delete-nat-gateway.md). Эти ресурсы не входят в конфигурацию {{ TF }} из примера.

Некоторые ресурсы платные. Чтобы за них не списывалась плата, удалите ресурсы, которые вы больше не будете использовать:

{% list tabs group=instructions %}

- Вручную {#manual}

    1. [Удалите инстанс {{ GL}}](../managed-gitlab/operations/instance/instance-delete.md).
    1. [Удалите ВМ](../compute/operations/vm-control/vm-delete.md).

- {{ TF }} {#tf}

    {% include [terraform-clear-out](../_includes/mdb/terraform/clear-out.md) %}

{% endlist %}

#### Полезные ссылки {#see-also}

* [Machine Learning Model Experiments]({{ gl.docs }}/user/project/ml/experiment_tracking/)
* [Model Registry]({{ gl.docs }}/user/project/ml/model_registry/)
