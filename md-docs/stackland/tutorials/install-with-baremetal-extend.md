[Документация Yandex Cloud](../../index.md) > [Yandex Cloud Stackland](../index.md) > Установка через BareMetal Extend

# Развернуть Stackland через BareMetal Extend

Для развертывания Stackland на выделенных серверах Yandex BareMetal рекомендуем использовать [Extend: Yandex Cloud Stackland](../../baremetal/concepts/extend/stackland.md). Решение автоматизирует подготовку серверов и установку платформы.

## Оставьте заявку {#request}

1. Определите задачи кластера и необходимые [компоненты Stackland](../concepts/components/overview.md).
1. Откройте [консоль управления Yandex Cloud](https://console.yandex.cloud), выберите каталог и перейдите в сервис **BareMetal**.
1. Откройте **BareMetal Extend** → **Extend: Yandex Cloud Stackland** и нажмите **Оставить заявку**.
1. Укажите задачи, компоненты и контактные данные, затем отправьте заявку.

Специалист Yandex Cloud свяжется с вами для согласования конфигурации и порядка предоставления кластера.

## Создайте кластер {#create}

Если доступ к решению уже предоставлен, используйте [инструкцию создания кластера через CLI](../../baremetal/operations/extend/stackland.md). В ней описаны подготовка параметров, отправка запроса и проверка состояния кластера.

{% note warning %}

При добавлении уже арендованных серверов Extend переустанавливает на них операционную систему и удаляет данные с дисков. Учитывайте это при выборе серверов для кластера.

{% endnote %}

После завершения развертывания откройте страницу кластера в **Extend: Yandex Cloud Stackland**. Там доступны сведения об узлах и бастионном хосте. Получив доступ к Stackland, [создайте проект](../operations/projects/create-project.md) и [настройте права пользователей](../access-management.md).

## Самостоятельная установка {#manual}

Если BareMetal Extend не подходит для вашего окружения, используйте [общее руководство по установке](../quickstart.md) или один из сценариев подготовки инфраструктуры:

* [Установка на серверах Yandex BareMetal](install-on-yc-bms.md).
* [Установка на Yandex BareMetal через PXE](install-on-yc-bms-pxe.md).
* [Установка на виртуальных машинах в Yandex Cloud](install-on-yc-vm.md).