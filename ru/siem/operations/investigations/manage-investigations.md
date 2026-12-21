---
title: Управление расследованиями в {{ yandex-siem-full-name }}
description: Следуя данной инструкции, вы научитесь создавать, изменять, копировать и удалять расследования в {{ yandex-siem-full-name }}.
alternate:
  - href: ru/siem/operations/investigations/manage-investigations.md
    type: text/markdown
    title: Markdown version
---

# Управление расследованиями

{% include [connect-to-siem](../../../_includes/yandex-siem/connect-to-siem.md) %}

В этом разделе описано, как создавать расследования, управлять их параметрами и выполнять основные операции.

## Перед началом работы {#before-you-begin}

{% include [before-you-begin](../../../_includes/yandex-siem/before-you-begin.md) %}

## Создание расследования {#create}

Чтобы создать расследование:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в [{{ cloud-center }}]({{ cloud-center-link }}) и перейдите на вкладку [{{ security-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![image](../../../_assets/siem-icon.svg) **{{ ui-key.yacloud_org.security-center.label_siem }}**.
  1. Перейдите на вкладку **{{ ui-key.yacloud_org.security.ycdr.YcdrPageLayout.investigations_wYxSe }}**.
  1. Нажмите **{{ ui-key.yacloud_org.security.siem.InvestigationsPage.create-investigation_iCPUP }}**.
  1. Введите название расследования в поле заголовка.
  1. (Опционально) В поле **{{ ui-key.yacloud_org.security.siem.InvestigationPageLayout.fieldDescription_wiAxw }}** добавьте описание расследования.
  1. (Опционально) Добавьте метки для группировки и поиска расследований.

  {% note tip %}

  Используйте понятные названия, отражающие цель расследования. Например: «Анализ неудачных входов за февраль» или «Подозрительная активность в prod-кластере».

  {% endnote %}

{% endlist %}

## Изменение расследования {#edit}

### Переименование расследования {#rename}

Чтобы переименовать расследование:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Откройте расследование.
  1. Нажмите на название расследования в верхней части страницы.
  1. Введите новое название.
  1. Нажмите **Enter** или кликните вне поля ввода.

{% endlist %}

### Редактирование описания {#edit-description}

Чтобы изменить описание расследования:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Откройте расследование.
  1. В блоке **{{ ui-key.yacloud_org.security.siem.InvestigationPageLayout.information_cZr8L }}** нажмите на поле **{{ ui-key.yacloud_org.security.siem.InvestigationPageLayout.fieldDescription_wiAxw }}**.
  1. Введите новое описание.
  1. Нажмите клавишу **Enter** или кликните вне поля ввода.

{% endlist %}

### Управление метками {#manage-labels}

Метки позволяют группировать расследования по категориям и упрощают поиск.

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  Чтобы добавить метку:

  1. Откройте расследование.
  1. В блоке **{{ ui-key.yacloud_org.security.siem.InvestigationPageLayout.information_cZr8L }}** нажмите на поле меток.
  1. Введите название метки.
  1. Нажмите клавишу **Enter**.

  Чтобы удалить метку:

  1. Откройте расследование.
  1. В блоке **{{ ui-key.yacloud_org.security.siem.InvestigationPageLayout.information_cZr8L }}** нажмите ![xmark](../../../_assets/console-icons/xmark.svg) рядом с меткой.

{% endlist %}

## Копирование расследования {#copy}

Чтобы создать копию расследования:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Откройте расследование.
  1. В меню действий выберите **Создать копию**.
  1. Дождитесь создания копии.

  Копия расследования содержит все запросы и настройки оригинала.

{% endlist %}

## Удаление расследования {#delete}

Чтобы удалить расследование:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Откройте расследование.
  1. В меню действий выберите **{{ ui-key.yacloud_org.security.siem.action_delete_wM5k5 }}**.
  1. Подтвердите удаление.

  {% note warning %}

  Удаление расследования необратимо. Все запросы и результаты будут удалены.

  {% endnote %}

{% endlist %}

#### Полезные ссылки {#see-also}

* [{#T}](../../concepts/investigations.md)
* [{#T}](../../concepts/queries.md)
* [{#T}](investigations-list.md)
* [{#T}](../queries/index.md)
