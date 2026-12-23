---
title: Управление {{ cloud-shell-name }}
description: В данной инструкции рассматриваются настройки и возможности управления {{ cloud-shell-name }} в интерфейсе консоли.
alternate:
  - href: ru/console/operations/cloud-shell-options.md
    type: text/markdown
    title: Markdown version
---

# Управление {{ cloud-shell-name }}

С помощью {{ cloud-shell-name }} вы можете пользоваться [CLI {{ yandex-cloud }}](../../cli/) и другими терминальными инструментами без предварительной настройки прямо в браузере. Среда окружения {{ cloud-shell-name }} содержит основные инструменты для работы с облаком и популярные SDK для языков программирования.

Чтобы отключить {{ cloud-shell-name }} для организации:

1. В [{{ cloud-center }}]({{ cloud-center-link }}) выберите организацию.
1. В верхней части экрана выберите **Security**.
1. На панели слева выберите **{{ ui-key.yacloud_org.pages.securitySettings }}**.
1. Перейдите на вкладку **{{ ui-key.yacloud_org.organization.security-settings.SecuritySettingsPageLayout.tab_ssh_p5mfs }}**.
1. В блоке **{{ ui-key.yacloud_org.organization.osLogin.OsLoginSettingsForm.title_cloud-shell-management_rvdiy }}** включите опцию **{{ ui-key.yacloud_org.organization.osLogin.OsLoginSettingsForm.title_user-cloud-shell-settings_6Qvi5 }}**.

## Разрешить AI-ассистенту использовать {{ cloud-shell-name }} {#allow-ai-assistant}

Чтобы разрешить AI-ассистенту выполнять команды и скрипты в {{ cloud-shell-name }}:

1. Откройте [{{ cloud-center }}]({{ cloud-center-link }}) и выберите организацию.
1. Перейдите в раздел **{{ ui-key.yacloud_org.center-layout.Layout.overview_f1PcH }}** (**{{ ui-key.yacloud_org.center-layout.Layout.organizationDashboard_7pMPz }}**). 
1. Откройте раздел ![manage-tools](../../_assets/console-icons/wrench.svg) **Управление инструментами** и перейдите на вкладку **Cloud Shell**.
1. В разделе **Действия ассистента в Cloud Shell** включите **Разрешить ассистенту использовать Cloud Shell**.

Если {{ cloud-shell-name }} отключен для организации, вместо этой настройки отображается кнопка **Включить Cloud Shell**. Нажмите кнопку, затем разрешите AI-ассистенту использовать {{ cloud-shell-name }}.

При выполнении команд и скриптов {{ cloud-shell-name }} действуют все разрешения и ограничения, заданные для AI-ассистента. Перед запуском AI-ассистент покажет команды и запросит подтверждение. Если команды изменятся, подтвердите запуск еще раз. Запрещенные действия выполнить нельзя. Подробнее о настройке разрешений в разделе [Настроить разрешения AI-ассистента](./ai-assistant.md#configure-permissions).

## Запустить {{ cloud-shell-name }} {#init}

Чтобы запустить терминал {{ cloud-shell-name }}:

1. Перейдите в [консоль управления]({{ link-console-main }}), затем войдите в {{ yandex-cloud }} или зарегистрируйтесь, если вы еще не зарегистрированы.

1. В меню слева нажмите кнопку ![Cloud Shell](../../_assets/console-icons/cloud-shell.svg) **{{ ui-key.yacloud.cloud-shell.label_service }}**.

    Откроется окно терминала — дождитесь, когда сессия запустится и будет создана среда разработки.

В верхней правой части терминала есть несколько элементов интерфейса. С их помощью вы можете:
* [Настроить интерфейс терминала](#appearance);
* [Провести операции со средой разработки](#operations).

## Настроить интерфейс {#appearance}

Для персонализации внешнего вида терминала вы можете:

* Настроить тему оформления, для этого нажмите ![icon](../../_assets/console-icons/gear.svg) и выберите предпочтительный вариант:
  * Автоматически — тема оформления будет выбрана в соответствии с темой вашего браузера.
  * Всегда темная — тема оформления будет всегда темная вне зависимости от настроек вашего браузера.
* Увеличить размер терминала во всю ширину окна браузера, нажав кнопку ![icon](../../_assets/console-icons/chevrons-expand-up-right.svg). Чтобы вернуть обратно в компактный вид нажмите кнопку ![icon](../../_assets/console-icons/chevrons-collapse-up-right.svg).


  
  <iframe width="640" height="360" src="https://runtime.strm.yandex.ru/player/video/vplv7byoo4tnyq3hyiqe?autoplay=0&mute=0" allow="autoplay; fullscreen; accelerometer; gyroscope; picture-in-picture; encrypted-media" frameborder="0" scrolling="no"></iframe>


## Управлять средой разработки {#operations}

С помощью меню ![icon](../../_assets/console-icons/ellipsis.svg) вы можете:
* ![icon](../../_assets/console-icons/arrow-rotate-left.svg) **Перезагрузить терминал** — все сессии и запущенные процессы будут остановлены. Установленные пакеты сохранятся.
* ![icon](../../_assets/console-icons/trash-bin.svg) **Очистить данные** — все сессии и запущенные процессы будут остановлены. Установленные пакеты будут удалены.

{% note info %}

При выполнении любой из операций все данные, хранящиеся в домашней директории, будут сохранены.

{% endnote %}

Скрытие терминала или перезагрузка страницы не влияет на состояние сессии. Виртуальная машина {{ cloud-shell-name }} будет продолжать работать в фоне, но по прошествии 15 минут будет автоматически остановлена и удалена. Любые системные изменения, включая установленные приложения и пакеты, будут сброшены.
