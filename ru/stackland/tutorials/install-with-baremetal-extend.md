---
alternate:
  - href: ru/stackland/tutorials/install-with-baremetal-extend.md
    type: text/markdown
    title: Markdown version
---
# Развернуть {{ stackland-name }} через BareMetal Extend

Для развертывания {{ stackland-name }} на выделенных серверах {{ baremetal-full-name }} рекомендуем использовать [Extend: Yandex Cloud Stackland](https://yandex.cloud/ru/docs/baremetal/concepts/extend/stackland). Решение автоматизирует подготовку серверов и установку платформы.

## Оставьте заявку {#request}

1. Определите задачи кластера и необходимые [компоненты {{ stackland-name }}](../concepts/components/overview.md).
1. Откройте [консоль управления {{ yandex-cloud }}](https://console.yandex.cloud), выберите каталог и перейдите в сервис **BareMetal**.
1. Откройте **BareMetal Extend** → **Extend: Yandex Cloud Stackland** и нажмите **Оставить заявку**.
1. Укажите задачи, компоненты и контактные данные, затем отправьте заявку.

Специалист {{ yandex-cloud }} свяжется с вами для согласования конфигурации и порядка предоставления кластера.

## Создайте кластер {#create}

Если доступ к решению уже предоставлен, используйте [инструкцию создания кластера через CLI](https://yandex.cloud/ru/docs/baremetal/operations/extend/stackland). В ней описаны подготовка параметров, отправка запроса и проверка состояния кластера.

{% note warning %}

При добавлении уже арендованных серверов Extend переустанавливает на них операционную систему и удаляет данные с дисков. Учитывайте это при выборе серверов для кластера.

{% endnote %}

После завершения развертывания откройте страницу кластера в **Extend: Yandex Cloud Stackland**. Там доступны сведения об узлах и бастионном хосте. Получив доступ к {{ stackland-name }}, [создайте проект](../operations/projects/create-project.md) и [настройте права пользователей](../access-management.md).

## Самостоятельная установка {#manual}

Если BareMetal Extend не подходит для вашего окружения, используйте [общее руководство по установке](../quickstart.md) или один из сценариев подготовки инфраструктуры:

* [Установка на серверах {{ baremetal-full-name }}](install-on-yc-bms.md).
* [Установка на {{ baremetal-full-name }} через PXE](install-on-yc-bms-pxe.md).
* [Установка на виртуальных машинах в {{ yandex-cloud }}](install-on-yc-vm.md).
