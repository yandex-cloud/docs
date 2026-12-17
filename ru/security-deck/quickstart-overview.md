---
title: Начало работы с {{ sd-full-name }}
description: В данном разделе описано, как начать работу с сервисом {{ sd-name }} и использовать входящие в него инструменты.
alternate:
  - href: ru/security-deck/quickstart-overview.md
    type: text/markdown
    title: Markdown version
---

# Начало работы с {{ sd-full-name }}

Сервис {{ sd-name }} предлагает инструменты для обеспечения безопасности данных и соответствия нормативным требованиям и отраслевым стандартам.

## Перед началом работы {#before-begin}

Чтобы начать работать с {{ sd-name }} в {{ yandex-cloud }}:

1. Если вы еще не зарегистрированы в {{ yandex-cloud }}, перейдите в [консоль управления]({{ link-console-main }}) и следуйте инструкциям.
1. В [сервисе {{ billing-name }}]({{ link-console-billing }}) убедитесь, что у вас подключен [платежный аккаунт](../billing/concepts/billing-account.md), и он находится в [статусе](../billing/concepts/billing-account-statuses.md) `ACTIVE` или `TRIAL_ACTIVE`. Если платежного аккаунта нет, [создайте его](../billing/quickstart/index.md).
1. Если у вас еще нет [каталога](../resource-manager/concepts/resources-hierarchy.md#folder), [создайте его](../resource-manager/operations/folder/create.md).
1. Убедитесь, что у вас есть необходимые [права](./security/index.md) для работы с модулями {{ sd-name }}. Оптимальные роли для работы:

    * `security-deck.admin` на каталог, в котором будут храниться ресурсы {{ sd-name }} и его модули.
    * `auditor` на [организацию](../organization/concepts/organization.md), [облако](../resource-manager/concepts/resources-hierarchy.md#cloud) или каталог, безопасность в которых будет контролироваться окружением.
1. [Создайте](../iam/operations/sa/create.md) [сервисный аккаунт](../iam/concepts/users/service-accounts.md) и [назначьте](../iam/operations/sa/assign-role-for-sa.md) ему [роль](./security/index.md#security-deck-worker) `security-deck.worker` на организацию, облако или каталог, безопасность в которых будет контролироваться окружением.

## Создайте окружение {{ sd-name }} {#create-workspace}

[Окружение](./concepts/workspace.md) — это контейнер, который содержит настройки и ресурсы модулей {{ sd-name }}, перечень контролируемых ресурсов, параметры контроля и другие настройки. Окружения позволяют более гранулярно управлять безопасностью инфраструктуры в {{ yandex-cloud }}.

Чтобы создать ваше первое окружение {{ sd-name }}:

{% list tabs group=instructions %}

- Интерфейс {{ sd-name }} {#cloud-sd}

  1. Перейдите в сервис [{{ sd-full-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![alt](../_assets/console-icons/shield.svg) **{{ ui-key.yacloud_org.security-center.overview.title_security-deck }}** → ![vector-circle](../_assets/console-icons/vector-circle.svg) **{{ ui-key.yacloud_org.app.security.label_workspace_12Kax }}**.
  1. Нажмите кнопку **{{ ui-key.yacloud_org.security.workspaces.WorkspacesPlaceholder.createWorkspace_8yAnK }}**.
  1. {% include [workspace-create-step1](../_includes/security-deck/workspace-create-step1.md) %}
  1. {% include [workspace-create-step2](../_includes/security-deck/workspace-create-step2.md) %}
  1. {% include [workspace-create-step3](../_includes/security-deck/workspace-create-step3.md) %}
  1. {% include [workspace-create-step4](../_includes/security-deck/workspace-create-step4.md) %}

{% endlist %}

## Модули {{ sd-full-name }} {#modules}

В сервис {{ sd-name }} входят следующие модули:

* [Контроль данных ({{ dspm-name }})](#dspm)
* [Контроль {{ k8s }} ({{ kspm-name }})](#kspm)
* [{{ access-analyzer-name }}](#access-analyzer)
* [Контроль конфигурации ({{ cspm-name }})](#cspm)
* [{{ td-full-name }} ({{ td-name }})](#td)
* [{{ vuln-man-name }}](#vulnerability-management)
* [{{ atr-name }}](#access-transparency)
* [Портал соответствия требованиям](#compliance)

Чтобы использовать какой-либо из модулей, перейдите в [интерфейс {{ sd-name }}]({{ link-sd-main }}) и выберите нужный модуль на панели слева. На открывшейся странице вы сможете подробнее ознакомиться с возможностями инструмента и условиями его использования. Чтобы использовать выбранный модуль, выполните необходимые для его работы настройки. 

### Контроль данных ({{ dspm-name }}) {#dspm}

{% include [about-dspm](../_includes/security-deck/about-dspm.md) %}

Чтобы начать работать с модулем {{ dspm-name }}, [активируйте](#create-workspace) его в настройках текущего [окружения](./concepts/workspace.md) {{ sd-name }} и воспользуйтесь инструкциями по [анализу данных](./operations/dspm/discovery-mode.md), [созданию источника данных](./operations/dspm/create-data-source.md) и [созданию сканирования](./operations/dspm/create-scan.md) информации.

Подробнее в разделе [{#T}](./concepts/dspm.md).

### Контроль {{ k8s }} ({{ kspm-name }}) {#kspm}

{% include [kspm-basic-intro](../_includes/security-deck/kspm-basic-intro.md) %}

### {{ access-analyzer-name }} {#access-analyzer}

{{ sd-name }} [{{ access-analyzer-name }}]({{ link-sd-main }}access-analyzer/) — это инструмент, позволяющий централизованно [просматривать](./operations/access-analyzer/analyze-permissions.md#view) полный список доступов [субъектов](../iam/concepts/access-control/index.md#subject): [пользователей](../overview/roles-and-resources.md#users), [сервисных аккаунтов](../iam/concepts/users/service-accounts.md), [групп пользователей](../organization/concepts/groups.md), [системных групп](../iam/concepts/access-control/system-group.md) и [публичных групп](../iam/concepts/access-control/public-group.md) к [ресурсам](../iam/concepts/access-control/resources-with-access-control.md) организации. Этот инструмент также позволяет легко [отзывать](./operations/access-analyzer/analyze-permissions.md#revoke) у субъектов лишние доступы. Подробнее в разделе [{#T}](./concepts/access-analyzer.md).

Чтобы начать работать с модулем {{ access-analyzer-name }}, воспользуйтесь инструкциями по [просмотру](./operations/access-analyzer/analyze-permissions.md#view) и [отзыву](./operations/access-analyzer/analyze-permissions.md#revoke) доступов.

### Контроль конфигурации ({{ cspm-name }}) {#cspm}

{% include [cspm-basic-intro](../_includes/security-deck/cspm-basic-intro.md) %}

### {{ td-full-name }} ({{ td-name }}) {#td}

{% include [td-basic-intro](../_includes/security-deck/td-basic-intro.md) %}

### {{ vuln-man-name }} {#vulnerability-management}

[Модуль управления уязвимостями]({{ link-sd-main }}vulnerability-management/) позволяет централизованно управлять сканированием контейнерных образов на уязвимости и просматривать результаты сканирований ресурсов в окружении. Модуль поддерживает сканирование образов из реестров {{ container-registry-name }} и {{ cloud-registry-name }}, а также образов, запущенных в кластерах {{ managed-k8s-name }}.

Сканирование может запускаться автоматически при загрузке образа в реестр, по расписанию или при использовании образа в кластере {{ k8s }}. Модуль интегрирован с {{ kspm-name }} для определения запущенных образов и отображения информации о том, какие образы с уязвимостями используются в проверяемом окружении.

Подробнее в разделе [{#T}](./concepts/vulnerability-management.md).

### {{ atr-name }} {#access-transparency}

[{{ atr-name }}]({{ link-sd-main }}transparency/) — это автоматизированный инструмент, предназначенный для просмотра аналитической информации о действиях, которые инженеры {{ yandex-cloud }} производили с ресурсами организации. Такие действия могли выполняться в ходе технического обслуживания, работы с [обращениями](../support/overview.md) или решения задач безопасности.

Этот инструмент позволяет обеспечить прозрачность работы и контроль над действиями инженеров {{ yandex-cloud }}: логи их работы автоматически анализирует специально обученная модель на базе {{ yagpt-name }} и при необходимости создает эскалацию для проверки сессии специалистом по информационной безопасности {{ yandex-cloud }}.

{% include [access-transparency-attach-ba-notice](../_includes/security-deck/access-transparency-attach-ba-notice.md) %}

Подробнее в разделе [{#T}](./concepts/access-transparency.md).

### Портал соответствия требованиям {#compliance}

[Портал соответствия требованиям](https://yandex.cloud/ru/security/compliance-portal) {{ sd-name }} содержит все необходимые документы, отчеты, инструкции и дополнительные сведения о системе безопасности {{ yandex-cloud }}.

Здесь вы можете как скачать публичные документы, так и запросить документы, содержащие конфиденциальные данные и доступные по запросу.

Подробнее в разделе [{#T}](./concepts/compliance.md).



## Что дальше {#whats-next}

* [Посмотрите правила контроля безопасности модуля {{ cspm-name }} и их нарушения](./operations/cspm/view-rules.md)
* [Сканируйте данные в бакетах на наличие чувствительной информации](./operations/dspm/create-scan.md)
* [Просмотрите список доступов субъекта](./operations/access-analyzer/analyze-permissions.md)
* [Узнайте необходимые права доступа](./security/index.md)
