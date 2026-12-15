[Документация Yandex Cloud](../../../index.md) > [Yandex Cloud Stackland](../../index.md) > [Пошаговые инструкции](../index.md) > DataLens Platform > Отключить DataLens Platform

# Отключить DataLens Platform

Для отключения всего модуля сначала отключите DataLens, дождитесь удаления его ресурсов, затем отключите DataCatalog. Изменение `DataLensConfig` не отключает DataCatalog автоматически.

{% note warning %}

Отключение компонента удаляет его ресурсы и пространство имён, включая базы данных, PVC и Secrets. Сохраните независимые резервные копии данных DataLens и DataCatalog, файловых бакетов и ключей шифрования до отключения. Сохранение данных на томах и резервных копий в объектном хранилище зависит от настроек хранилища и политики удаления; отключение не гарантирует их сохранность.

{% endnote %}

## Через консоль Stackland {#console}

1. Откройте каталог компонентов и карточку **DataLens Platform**.
1. Перейдите на вкладку **Компоненты** и выключите переключатель DataLens.
1. Дождитесь удаления пространства имён `stackland-datalens`.
1. Выключите переключатель DataCatalog и дождитесь удаления пространства имён `stackland-datacatalog`.

Проверить удаление пространств имён можно командами из следующего раздела.

## Через Kubernetes API {#disable}

1. Отключите DataLens, сохранив остальные настройки ресурса:

   ```bash
   kubectl patch datalensconfig main --type=merge \
     -p '{"spec":{"enabled":false}}'
   ```

1. Дождитесь удаления пространства имён DataLens:

   ```bash
   kubectl get namespace stackland-datalens
   ```

   Пока пространство имён существует или находится в состоянии `Terminating`, удаление продолжается. Ответ `NotFound` означает, что оно удалено.

1. Отключите DataCatalog:

   ```bash
   kubectl patch datacatalogconfig main --type=merge \
     -p '{"spec":{"enabled":false}}'
   ```

1. Дождитесь удаления пространства имён DataCatalog:

   ```bash
   kubectl get namespace stackland-datacatalog
   ```

   Команда должна вернуть `NotFound`.

Оставьте общие зависимости модуля включёнными до завершения удаления. После отключения модуля PostgreSQL, OpenSearch, Object Storage, Connection Manager и другие общие компоненты могут использоваться другими сервисами; отключайте их отдельно только после проверки зависимостей.

## Что дальше {#whats-next}

* [Включить DataLens Platform](configure.md) — включение компонентов модуля.