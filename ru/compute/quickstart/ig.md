---
alternate:
  - href: ru/compute/quickstart/ig.md
    type: text/markdown
    title: Markdown version
---
# Создание группы виртуальных машин

Создайте группу ВМ с помощью компонента [Instance Groups](../concepts/instance-groups/index.md) в консоли управления {{ yandex-cloud }}.

## Перед началом работы {#before-you-begin}

1. Войдите в [консоль управления]({{ link-console-main }}) или зарегистрируйтесь. Если вы еще не зарегистрированы, перейдите в консоль управления и следуйте инструкциям.
1. На странице [**{{ ui-key.yacloud.component.navigation-menu.label_billing }}**]({{ link-console-billing }}) убедитесь, что у вас подключен [платежный аккаунт](../../billing/concepts/billing-account.md), и он находится в статусе `ACTIVE` или `TRIAL_ACTIVE`. Если платежного аккаунта нет, [создайте его](../../billing/quickstart/index.md).
1. Если у вас еще нет [каталога](../../resource-manager/concepts/resources-hierarchy.md#folder), [создайте его](../../resource-manager/operations/folder/create.md).

## Создайте группу ВМ {#create-ig}

Вы можете создать автоматически масштабируемую группу или группу с фиксированным количеством ВМ. Подробнее читайте в разделе [{#T}](../concepts/instance-groups/scale.md).

{% include [warning.md](../../_includes/instance-groups/warning.md) %}

Чтобы создать группу ВМ:
1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором будет создана группа ВМ.
1. [Перейдите]({{ link-console-main }}/link/compute) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_compute }}**.
1. На панели слева выберите ![image](../../_assets/console-icons/layers-3-diagonal.svg) **{{ ui-key.yacloud.compute.instance-groups_hx3kX }}**.
1. Нажмите кнопку **{{ ui-key.yacloud.compute.groups.button_create }}**.
1. В блоке **{{ ui-key.yacloud.compute.groups.create.section_base }}**:

    * Введите имя и описание группы ВМ. Требования к имени:

      {% include [name-format](../../_includes/name-format.md) %}

      {% include [name-fqdn](../../_includes/compute/name-fqdn.md) %}

    * Выберите [сервисный аккаунт](../../iam/concepts/users/service-accounts.md) из списка или создайте новый. Чтобы иметь возможность создавать, обновлять и удалять ВМ в группе, назначьте сервисному аккаунту [роль](../../iam/concepts/access-control/roles.md) `editor`. По умолчанию все операции в {{ ig-name }} выполняются от имени сервисного аккаунта.

        {% include [sa-dependence-brief](../../_includes/instance-groups/sa-dependence-brief.md) %}

1. В блоке **{{ ui-key.yacloud.compute.groups.create.section_allocation }}** выберите нужные [зоны доступности](../../overview/concepts/geo-scope.md). ВМ группы могут находиться в разных зонах доступности.
1. В блоке **{{ ui-key.yacloud.compute.groups.create.section_instance }}** нажмите кнопку **{{ ui-key.yacloud.compute.groups.create.button_instance_empty-create }}**, чтобы задать конфигурацию базовой ВМ:

    * В блоке **{{ ui-key.yacloud.compute.instances.create.section_image }}** выберите публичный образ, на основе которого будут работать виртуальные машины группы.
    * В блоке **{{ ui-key.yacloud.compute.instances.create.section_storages }}**:

        * Выберите [тип диска](../../compute/concepts/disk.md#disks-types).
        * Укажите размер диска.
        * (Опционально) Нажмите кнопку **{{ ui-key.yacloud.common.add }}**, чтобы добавить дополнительные диски или файловые хранилища.
    * В блоке **{{ ui-key.yacloud.compute.instances.create.section_platform }}** выберите одну из готовых конфигураций ВМ или перейдите на вкладку **{{ ui-key.yacloud.component.compute.resources.label_tab-custom }}**, чтобы создать собственную конфигурацию.
    * В блоке **{{ ui-key.yacloud.compute.instances.create.section_network }}**:

        * Выберите [облачную сеть](../../compute/concepts/vm.md#network) и [подсеть](../../vpc/concepts/network.md#subnet). Если подсети нет, создайте ее:

            * Разверните раскрывающийся список и нажмите кнопку ![image](../../_assets/console-icons/plus.svg) **{{ ui-key.yacloud.compute.instances.create.button_create-subnetwork-new }}**.
            * Введите имя и описание новой подсети, укажите зону доступности и CIDR.
            * Нажмите кнопку **{{ ui-key.yacloud.vpc.subnetworks.create.button_create }}**.
        * В поле **{{ ui-key.yacloud.compute.instances.create.field_instance-group-address }}** выберите способ назначения адреса:

            * `{{ ui-key.yacloud.compute.instances.create.value_address-auto }}` — чтобы назначить случайный IP-адрес из пула адресов {{ yandex-cloud }}.
            * `{{ ui-key.yacloud.compute.instances.create.value_address-none }}` — чтобы не назначать публичный IP-адрес.
        * (Опционально) Выберите [группу безопасности](../../vpc/concepts/security-groups.md). Если группы безопасности нет, создайте ее:

            * Разверните раскрывающийся список и нажмите **{{ ui-key.yacloud.component.network-subnet-select.button_create-security-group }}**.
            * Введите имя и описание группы безопасности.
            * Нажмите кнопку ![image](../../_assets/console-icons/plus.svg) **{{ ui-key.yacloud.vpc.network.security-groups.content-section.button_add-rule }}**, чтобы создать в группе безопасности необходимые [правила](../../vpc/concepts/security-groups.md#security-groups-structure).
            * Нажмите кнопку **{{ ui-key.yacloud.common.create }}**.
    * В блоке **{{ ui-key.yacloud.compute.instances.create.section_access }}**:

        * Выберите **{{ ui-key.yacloud.compute.instance.access-method.field_os-login-access-method }}**, чтобы [подключаться](../../compute/operations/vm-connect/os-login.md) к виртуальным машинам и управлять доступом к ним с помощью [{{ oslogin }}](../../organization/concepts/os-login.md) в {{ org-full-name }}.

            Используя {{ oslogin }}, вы сможете подключаться к ВМ по SSH-ключам и SSH-сертификатам с помощью стандартного SSH-клиента или [интерфейса командной строки {{ yandex-cloud }}](../../cli/quickstart.md). {{ oslogin }} позволяет ротировать SSH-ключи, используемые для доступа к ВМ, и является наиболее [безопасным](../../security/domains/iaas-checklist.md#vm-security) вариантом доступа.
        * Если доступ по {{ oslogin }} вам не подходит, выберите вариант **{{ ui-key.yacloud.compute.instance.access-method.label_oslogin-control-ssh-option-title }}** и укажите данные для доступа к ВМ:

            * В поле **{{ ui-key.yacloud.compute.instances.create.field_user }}** введите имя пользователя.

                {% note alert %}

                Не используйте логин `root` или другие [имена, зарезервированные ОС](https://github.com/canonical/subiquity/blob/main/reserved-usernames). Для выполнения операций, требующих прав суперпользователя, используйте команду `sudo`.

                {% endnote %}

            * {% include [access-ssh-key](../../_includes/compute/create/access-ssh-key.md) %}

        {% include [vm-connect-linux](../../_includes/vm-connect-linux.md) %}

    * (Опционально) Разверните блок **{{ ui-key.yacloud.compute.instances.create.section_additional }}** и в появившихся полях:

        * Выберите [сервисный аккаунт](../../iam/concepts/users/service-accounts.md) из списка или создайте новый.
        * При необходимости разрешите доступ к [серийной консоли](../concepts/serial-console.md).
    * Нажмите кнопку **{{ ui-key.yacloud.compute.groups.create.button_edit }}**.
1. В блоке **{{ ui-key.yacloud.compute.groups.create.section_deploy }}** укажите:

    * **{{ ui-key.yacloud.compute.groups.create.field_deploy-max-expansion }}** — на какое количество ВМ можно превышать размер группы.

        {% include [max-expansion-notice](../../_includes/instance-groups/max-expansion-notice.md) %}
    * **{{ ui-key.yacloud.compute.groups.create.field_deploy-max-unavailable }}** — на какое количество ВМ можно уменьшать размер группы.
    * **{{ ui-key.yacloud.compute.groups.create.field_deploy-max-creating }}** — сколько ВМ можно создавать одновременно.
    * **{{ ui-key.yacloud.compute.groups.create.field_deploy-startup-duration }}** — время запуска, после которого ВМ начнет получать нагрузку.
    * **{{ ui-key.yacloud.compute.groups.create.field_deploy-max-deleting }}** — сколько ВМ можно останавливать одновременно.
    * **{{ ui-key.yacloud.compute.groups.create.field_deploy-strategy }}** — стратегию остановки ВМ: `{{ ui-key.yacloud.compute.groups.create.value_strategy-proactive }}` или `{{ ui-key.yacloud.compute.groups.create.value_strategy-opportunistic }}`.

        Подробнее читайте в разделе [{#T}](../concepts/instance-groups/policies/deploy-policy.md).
1. В блоке **{{ ui-key.yacloud.compute.groups.create.section_scale }}**:

    * Выберите [тип масштабирования](../../compute/concepts/instance-groups/scale.md).
    * Если вы выбрали `{{ ui-key.yacloud.compute.groups.create.value_scale-fixed }}`, укажите размер группы.
    * Если вы выбрали `{{ ui-key.yacloud.compute.groups.create.value_scale-auto }}`, укажите:

        * Минимальное количество ВМ в одной зоне доступности.
        * Максимальный размер группы.
        * Промежуток измерения нагрузки — период, за который следует усреднять замеры нагрузки для каждой ВМ в группе.
        * Время на разогрев ВМ, в течение которого созданная ВМ не учитывается при замере средней нагрузки на группу.
        * Период стабилизации, в течение которого требуемое количество ВМ в группе не может быть снижено.
        * Начальный размер группы — количество ВМ, которые создаются вместе с группой.
    * Если вы выбрали `{{ ui-key.yacloud.compute.groups.create.value_scale-fixed-test-auto }}`, укажите размеры группы и параметры для автоматического масштабирования. Автоматическое масштабирование группы в данном типе работает в экспериментальном режиме.
1. Если ранее вы выбрали `{{ ui-key.yacloud.compute.groups.create.value_scale-auto }}` тип масштабирования, то в блоке **{{ ui-key.yacloud.compute.groups.create.label_custom-metrics }}** укажите целевой уровень загрузки CPU в процентах.
1. (Опционально) В блоке **{{ ui-key.yacloud.compute.groups.create.section_ylb }}** включите опцию **{{ ui-key.yacloud.compute.groups.create.field_target-group-attached }}** и введите имя и описание целевой группы.

    [Целевые группы](../../network-load-balancer/concepts/target-resources.md) нужны для распределения нагрузки [сетевым балансировщиком](../../network-load-balancer/concepts/index.md).
1. В блоке **{{ ui-key.yacloud.compute.groups.create.section_health-check }}**:

    * (Опционально) Нажмите переключатель **{{ ui-key.yacloud.compute.groups.create.field_enable-health-check }}**.

        * Выберите тип проверки: `HTTP` или `TCP`.
        * Укажите путь, по которому будут выполняться проверки.
        * Укажите порт из диапазона 1–32767.
        * Укажите время ожидания ответа в секундах.
        * Укажите интервал отправки проверок состояния в секундах.
        * Укажите порог работоспособности — количество успешных проверок, после которого ВМ будет считаться готовой к приему трафика.
        * Укажите порог неработоспособности — количество проваленных проверок, после которого на ВМ перестанет подаваться трафик.
1. Нажмите кнопку **{{ ui-key.yacloud.common.create }}**.

Группа ВМ появится в списке.

## Что дальше {#what-is-next}

* Посмотрите [сценарии создания веб-сервисов в {{ yandex-cloud }}](../../tutorials/applied/index.md#web).
* Узнайте, [как работать с группами ВМ](../operations/index.md).
* Прочитайте [ответы на часто задаваемые вопросы](../qa/general.md).
