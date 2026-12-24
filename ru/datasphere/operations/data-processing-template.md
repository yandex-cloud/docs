---
alternate:
  - href: ru/datasphere/operations/data-processing-template.md
    type: text/markdown
    title: Markdown version
---
# Работа с шаблонами {{ dataproc-name }}

[Шаблоны {{ dataproc-name }}](../concepts/data-processing-template.md) позволяют заранее подготовить конфигурацию кластера для проекта и упростить развертывание временных кластеров. Список шаблонов доступен на странице проекта в блоке **Ресурсы проекта** → ![data-proc-template](../../_assets/data-processing/data-processing.svg) **{{ dataproc-full-name }}**, вкладка **Доступные**.

{% include [data-proc-template-presetting](../../_includes/datasphere/settings-for-data-processing.md) %}

## Создать шаблон {{ dataproc-name }} {#create}

1. {% include [ui-find-project](../../_includes/datasphere/ui-find-project.md) %}
1. В блоке **Ресурсы проекта** нажмите ![data-proc-template](../../_assets/data-processing/data-processing.svg) **{{ dataproc-full-name }}**.
1. Нажмите **Создать шаблон**.
1. В поле **Имя шаблона** задайте имя. Требования к имени:

    {% include [name-format](../../_includes/name-format.md) %}

1. Нажмите **Создать**. Откроется страница с информацией о созданном шаблоне.

## Активировать шаблон {{ dataproc-name }} {#activate}

1. {% include [ui-find-project](../../_includes/datasphere/ui-find-project.md) %}
1. В блоке **Ресурсы проекта** нажмите ![data-proc-template](../../_assets/data-processing/data-processing.svg) **{{ dataproc-full-name }}**.
1. Справа от нужного шаблона нажмите ![options](../../_assets/console-icons/ellipsis.svg) и выберите **Активировать**.

Кластер на основе активированного шаблона {{ dataproc-name }} будет создан при запуске проекта в IDE.

## Поделиться шаблоном {{ dataproc-name }} {#share}

1. {% include [ui-find-project](../../_includes/datasphere/ui-find-project.md) %}
1. В блоке **Ресурсы проекта** нажмите ![data-proc-template](../../_assets/data-processing/data-processing.svg) **{{ dataproc-full-name }}**.
1. Выберите нужный шаблон в списке.
1. Перейдите на вкладку **Доступ**.
1. Включите опцию видимости напротив названия сообщества, в котором нужно поделиться шаблоном.

Чтобы шаблон стал доступен для работы в другом проекте, администратор проекта должен [добавить](./projects/use-shared-resource.md) его на вкладке **Доступные**.

## Изменить шаблон {#edit}

Вы можете изменить только имя уже созданного шаблона. Чтобы изменить конфигурацию, [создайте](#create) шаблон заново.

1. {% include [ui-find-project](../../_includes/datasphere/ui-find-project.md) %}
1. В блоке **Ресурсы проекта** нажмите ![data-proc-template](../../_assets/data-processing/data-processing.svg) **{{ dataproc-full-name }}**.
1. Выберите нужный шаблон в списке, нажмите ![options](../../_assets/console-icons/ellipsis.svg) и выберите **Редактировать**.
1. Измените имя и нажмите **Сохранить**.

## Удалить шаблон {{ dataproc-name }} {#delete}

1. {% include [ui-find-project](../../_includes/datasphere/ui-find-project.md) %}
1. В блоке **Ресурсы проекта** нажмите ![data-proc-template](../../_assets/datasphere/data-processing-template.svg) **{{ dataproc-full-name }}**.
1. Выберите в списке шаблон, который нужно удалить.
1. Нажмите ![options](../../_assets/console-icons/ellipsis.svg) и выберите **Удалить**.
1. Нажмите **Подтвердить**.

{% include [deletion-time](../../_includes/datasphere/deletion-time.md) %}
