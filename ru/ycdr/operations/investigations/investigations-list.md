---
title: Работа со списком расследований в {{ ycdr-full-name }}
description: Следуя данной инструкции, вы научитесь фильтровать, искать и сортировать расследования в {{ ycdr-name }}.
alternate:
  - href: ru/ycdr/operations/investigations/investigations-list.md
    type: text/markdown
    title: Markdown version
---

# Работа со списком расследований

{% include [connect-to-ycdr](../../_includes/ycdr/connect-to-ycdr.md) %}

В этом разделе описано, как работать со списком расследований: фильтровать по дате, искать по названию и тегам, сортировать по дате изменения.

## Перед началом работы {#before-you-begin}

{% include [before-you-begin](../../../_includes/ycdr/before-you-begin.md) %}

## Открытие списка расследований {#open-list}

Чтобы открыть список расследований:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в [{{ cloud-center }}]({{ cloud-center-link }}) и перейдите на вкладку [{{ security-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![image](../../../_assets/ycdr-icon.svg) **{{ ui-key.yacloud_org.security-center.label_ycdr }}**.
  1. Перейдите на вкладку **{{ ui-key.yacloud_org.security.ycdr.YcdrPageLayout.investigations_wYxSe }}**.

  В списке отображаются все расследования, доступные вам в соответствии с правами доступа.

{% endlist %}

## Фильтрация по дате создания {#filter-date}

Чтобы отфильтровать расследования по дате создания:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Перейдите в раздел **{{ ui-key.yacloud_org.security.ycdr.YcdrPageLayout.investigations_wYxSe }}**.
  1. Нажмите на фильтр даты.
  1. Выберите период:
     * конкретную дату;
     * диапазон дат.
  1. Примените фильтр.

  Список обновится и отобразит только расследования, созданные в выбранный период.

{% endlist %}

## Поиск по имени или тегу {#search}

Чтобы найти расследование:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Перейдите в раздел **{{ ui-key.yacloud_org.security.ycdr.YcdrPageLayout.investigations_wYxSe }}**.
  1. Введите поисковый запрос в поле поиска.
  1. Результаты отобразятся автоматически.

  Поиск выполняется по следующим полям:
  * название расследования;
  * описание расследования;
  * теги.

  {% note tip %}

  Используйте теги для быстрого поиска расследований по категориям. Например, теги `prod`, `security-incident`, `february-2024`.

  {% endnote %}

{% endlist %}

## Сортировка по дате изменения {#sort}

Чтобы отсортировать расследования:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Перейдите в раздел **{{ ui-key.yacloud_org.security.ycdr.YcdrPageLayout.investigations_wYxSe }}**.
  1. Нажмите на заголовок столбца **{{ ui-key.yacloud_org.security.siem.InvestigationPageLayout.fieldModified }}**.
  1. Выберите порядок сортировки:
     * по возрастанию — от старых к новым;
     * по убыванию — от новых к старым.

  По умолчанию расследования отсортированы по дате изменения от новых к старым.

{% endlist %}

## Просмотр информации о расследовании {#view-info}

В списке расследований для каждого расследования отображается:

* **Название** — краткое описание цели расследования.
* **Дата создания** — время создания расследования.
* **Дата изменения** — время последнего изменения расследования.
* **Теги** — ключевые слова для группировки и поиска.

Чтобы открыть расследование, нажмите на его название в списке.

#### Полезные ссылки {#see-also}

* [{#T}](../../concepts/investigations.md)
* [{#T}](../../concepts/queries.md)
* [{#T}](manage-investigations.md)
* [{#T}](../queries/index.md)
