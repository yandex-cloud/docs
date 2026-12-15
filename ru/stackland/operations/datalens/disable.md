---
alternate:
  - href: ru/stackland/operations/datalens/disable.md
    type: text/markdown
    title: Markdown version
---
# Отключить {{ datalens-platform-name }}

Для отключения всего модуля сначала отключите {{ datalens-name }}, дождитесь удаления его ресурсов, затем отключите {{ datacatalog-name }}. Изменение `DataLensConfig` не отключает {{ datacatalog-name }} автоматически.

{% note warning %}

Отключение компонента удаляет его ресурсы и пространство имён, включая базы данных, PVC и Secrets. Сохраните независимые резервные копии данных {{ datalens-name }} и {{ datacatalog-name }}, файловых бакетов и ключей шифрования до отключения. Сохранение данных на томах и резервных копий в объектном хранилище зависит от настроек хранилища и политики удаления; отключение не гарантирует их сохранность.

{% endnote %}

## Через консоль {{ stackland-name }} {#console}

1. Откройте каталог компонентов и карточку **{{ datalens-platform-name }}**.
1. Перейдите на вкладку **Компоненты** и выключите переключатель {{ datalens-name }}.
1. Дождитесь удаления пространства имён `stackland-datalens`.
1. Выключите переключатель {{ datacatalog-name }} и дождитесь удаления пространства имён `stackland-datacatalog`.

Проверить удаление пространств имён можно командами из следующего раздела.

## Через Kubernetes API {#disable}

1. Отключите {{ datalens-name }}, сохранив остальные настройки ресурса:

   ```bash
   kubectl patch datalensconfig main --type=merge \
     -p '{"spec":{"enabled":false}}'
   ```

1. Дождитесь удаления пространства имён {{ datalens-name }}:

   ```bash
   kubectl get namespace stackland-datalens
   ```

   Пока пространство имён существует или находится в состоянии `Terminating`, удаление продолжается. Ответ `NotFound` означает, что оно удалено.

1. Отключите {{ datacatalog-name }}:

   ```bash
   kubectl patch datacatalogconfig main --type=merge \
     -p '{"spec":{"enabled":false}}'
   ```

1. Дождитесь удаления пространства имён {{ datacatalog-name }}:

   ```bash
   kubectl get namespace stackland-datacatalog
   ```

   Команда должна вернуть `NotFound`.

Оставьте общие зависимости модуля включёнными до завершения удаления. После отключения модуля PostgreSQL, OpenSearch, {{ objstorage-name }}, Connection Manager и другие общие компоненты могут использоваться другими сервисами; отключайте их отдельно только после проверки зависимостей.

## Что дальше {#whats-next}

* [{#T}](configure.md) — включение компонентов модуля.
