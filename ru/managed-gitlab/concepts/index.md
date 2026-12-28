---
alternate:
  - href: ru/managed-gitlab/concepts/index.md
    type: text/markdown
    title: Markdown version
---
# Взаимосвязь ресурсов в {{ mgl-name }}

[{{ GL }}](https://about.gitlab.com/) — это веб-инструмент жизненного цикла [DevOps](/blog/posts/2022/03/what-is-devops) с открытым исходным кодом. Он представляет собой систему управления репозиториями кода для [Git](https://git-scm.com/) с системой отслеживания ошибок, [CI/CD](/blog/posts/2022/10/ci-cd) пайплайном, собственной Wiki и другими функциями.

{{ mgl-name }} позволяет настроить развертывание приложений на [виртуальных машинах](../../compute/concepts/vm.md) [{{ compute-full-name }}](../../compute/), а также поддерживает интеграцию с [{{ container-registry-full-name }}](../../container-registry/) и [{{ managed-k8s-full-name }}](../../managed-kubernetes/).

Схема работы {{ mgl-name }}:

![image](../../_assets/managed-gitlab/gitlab_schema_ru.svg)

## Инстанс {{ GL }} {#instance}

_Инстанс_ {{ GL }} — основная сущность, которой оперирует сервис. Это ВМ, размещенная в {{ yandex-cloud }}. {{ mgl-name }} берет на себя рутинные операции по техническому обслуживанию этой ВМ, например, обеспечение отказоустойчивости хранилища, установку обновлений безопасности, автоматизированное обновление до новых версий {{ GL }} и т. д.

Пользователь может управлять инстансами с помощью [консоли управления {{ yandex-cloud }}]({{ link-console-main }}), [CLI](../cli-ref/index.md) и [API](../api-ref/authentication.md).

## Конфигурация инстанса {#config}

При создании инстанса указываются:
* Тип инстанса — [количество ядер (vCPU) и объем памяти (RAM)](../../compute/concepts/vm-platforms.md). Доступные типы инстансов:

  | Тип            | Вычислительные ресурсы |
  |----------------|------------------------|
  | s2.micro       | 2 vCPU, 8 ГБ RAM       |
  | s2.small       | 4 vCPU, 16 ГБ RAM      |
  | s2.medium      | 8 vCPU, 32 ГБ RAM      |
  | s2.large       | 16 vCPU, 64 ГБ RAM     |

  После создания инстанса можно [изменить его тип](../operations/instance/instance-update.md) на более производительный.
* [Подсеть](../../vpc/concepts/network.md#subnet).

  {% include [GL CIDR Warning](../../_includes/managed-gitlab/cidr-note.md) %}

* Размер диска. После создания инстанса размер его диска [можно увеличить](../operations/instance/instance-update.md).
* Имя в домене `.gitlab.yandexcloud.net`. Для доступа к инстансу по HTTPS можно также [использовать свой домен и сертификат](domains-and-certificates.md).
* Данные администратора:
  * Электронная почта.
  * Логин.


## {{ GLR }} {#runners}

[{{ GLR }}](https://docs.gitlab.com/runner/) — приложение с открытым исходным кодом, которое выполняет задания конвейерной обработки {{ GL }} [CI/CD](/blog/posts/2022/10/ci-cd) по инструкциям из специального файла `.gitlab-ci.yml`. Оно позволяет запускать автоматизированные сборки внутри [кластеров {{ managed-k8s-name }}](../../managed-kubernetes/concepts/index.md#kubernetes-cluster) и на [виртуальных машинах {{ compute-name }}](../../compute/concepts/vm.md).

Начать работу с {{ GLR }} можно следующими способами:

* [Установить {{ GLR }} в кластер {{ managed-k8s-name }}](../../managed-kubernetes/operations/applications/gitlab-runner.md).
* Создать виртуальную машину {{ compute-name }} и [вручную установить на нее {{ GLR }}](../tutorials/install-gitlab-runner.md#install).
* [Создать раннер, управляемый {{ yandex-cloud }}](#managed-runners).

### Управляемые раннеры {#managed-runners}

{% include [gl-runners-intro](../../_includes/managed-gitlab/gl-runners-intro.md) %}

{% include [note-payment](../../_includes/managed-gitlab/note-payment.md) %}

Вы можете задать следующие параметры управляемого раннера:
* Настройки масштабирования:

    {% include [runner-workers](../../_includes/managed-gitlab/runner-workers.md) %}

* Параметры ВМ с воркером:
  * Конфигурация вычислительных ресурсов воркера:
    * 2 vCPU, 4 ГБ RAM.
    * 2 vCPU, 8 ГБ RAM.
    * 4 vCPU, 16 ГБ RAM.
    * 8 vCPU, 64 ГБ RAM.
    * 16 vCPU, 128 ГБ RAM.
  * Тип (HDD или SSD) и объем диска. Подробнее в разделе [{#T}](../../compute/concepts/disk.md#disks-types).
  * [Сервисный аккаунт](../../iam/concepts/users/service-accounts.md).

    {% include [sa-worker-info](../../_includes/managed-gitlab/sa-worker-info.md) %}

  * [Группа безопасности](../../vpc/concepts/security-groups.md).

Подробнее о работе с управляемыми раннерами на страницах:
* [{#T}](../operations/runner.md)
* [{#T}](../tutorials/install-gitlab-runner.md)

### Сетевое взаимодействие между {{ GL }} и управляемыми раннерами {#networking-gl-mr}

Подсеть инстанса, к которому подключен управляемый раннер, должна иметь доступ в интернет (через [NAT-шлюз](../../vpc/concepts/gateways.md) или [NAT-инстанс](../../vpc/tutorials/nat-instance/index.md)).

Настройка сетевого взаимодействия между {{ GL }} и управляемыми раннерами включает обязательные, рекомендуемые и опциональные настройки групп безопасности.

![image](../../_assets/managed-gitlab/networking.svg)

#### Правила для входящего трафика {#ingress-rules-runner}

{% include [mr-ingress-rules](../../_includes/managed-gitlab/mr-ingress-rules.md) %}

#### Правила для исходящего трафика {#egress-rules-runner}

{% include [mr-egress-rules](../../_includes/managed-gitlab/mr-egress-rules.md) %}

## {{ GL }} Pages {#pages}

{{ GL }} Pages — инструмент для публикации статических сайтов на основе файлов, расположенных в репозитории {{ GL }}. Сайты разворачиваются по заданиям {{ GL }} CI/CD. {{ GL }} Pages работает с генераторами статических сайтов и обычными файлами HTML, CSS и JavaScript.

В {{ GL }} Pages можно настроить доступ к сайтам и [подключить отдельный домен](domains-and-certificates.md#pages). Сертификат инстанса должен быть действителен и для этого домена.

[Подробнее в официальной документации {{ GL }}](https://docs.gitlab.com/user/project/pages/).

{% include [note-preview-by-request](../../_includes/note-preview-by-request.md) %}

## Примеры использования {#examples}

* [{#T}](../tutorials/gitlab-lockbox-integration.md)
* [{#T}](../tutorials/ci-cd-serverless.md)
* [{#T}](../tutorials/install-gitlab-runner.md)
* [{#T}](../tutorials/gitlab-containers.md)
