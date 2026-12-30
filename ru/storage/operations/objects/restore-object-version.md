---
title: Восстановить версию объекта в версионируемом бакете в {{ objstorage-full-name }}
description: Следуя данной инструкции, вы сможете восстановить версию объекта в версионируемом бакете в {{ objstorage-name }}.
alternate:
  - href: ru/storage/operations/objects/restore-object-version.md
    type: text/markdown
    title: Markdown version
---

# Восстановить версию объекта

Для восстановления версий объектов бакет должен быть [версионируемым](../../concepts/versioning.md). Восстановить можно только те версии, которые были загружены при включенном версионировании. Чтобы включить версионирование, воспользуйтесь [инструкцией](../buckets/versioning.md).

{% list tabs group=instructions %}

- Консоль управления {#console}

  {% note warning %}

  На восстановление версии объекта через консоль управления отводится 25 секунд. Большие версии могут не успеть восстановиться за это время.
  
  Консоль управления восстанавливает объекты одним запросом, на который действуют [лимиты](../../concepts/limits.md#storage-limits). Размер версии объекта не может превышать 5 ГБ.
  
  Если восстановление закончилось ошибкой, или размер версии объекта превышает допустимое значение, рекомендуем использовать другие инструменты, например AWS CLI или S3 API.

  {% endnote %}

  Чтобы восстановить версию объекта:

  1. В [консоли управления]({{ link-console-main }}) выберите каталог.
  1. [Перейдите]({{ link-console-main }}/link/storage) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_storage }}**.
  1. Выберите нужный бакет из списка и перейдите на вкладку **{{ ui-key.yacloud.storage.bucket.switch_files }}**.
  1. Выберите объект, версию которого вы хотите восстановить.
  1. На панели сверху нажмите ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![clock](../../../_assets/console-icons/clock.svg) **{{ ui-key.yacloud.storage.bucket.menu_version-history }}**.
  1. В списке версий в строке с нужной версией нажмите ![clock-arrow-rotate-left](../../../_assets/console-icons/clock-arrow-rotate-left.svg) **{{ ui-key.yacloud.storage.file.action_file-restore }}**. Выбранная версия будет восстановлена и отображена как текущая.

  Чтобы посмотреть историю изменений всех объектов в списке, включите опцию **{{ ui-key.yacloud.storage.bucket.switch_file-versions }}**.

- AWS CLI {#cli}

  Чтобы восстановить версию объекта с помощью [AWS CLI](../../tools/aws-cli.md):

  1. Получите идентификатор нужной версии объекта:

     ```bash
     aws s3api list-object-versions \
       --endpoint-url https://{{ s3-storage-host }} \
       --bucket <имя_бакета> \
       --prefix <префикс_ключа_объекта>
     ```

     В результате отобразится список версий всех объектов, ключи которых начинаются с указанного префикса. Идентификаторы версий содержатся в параметрах `VersionId`.

     {% cut "Пример получения списка версий" %}

     Команда:

     ```bash
     aws s3api list-object-versions \
       --endpoint-url https://{{ s3-storage-host }} \
       --bucket my-bucket \
       --prefix index.html
     ```

     Результат:

     ```text
     {
        "Versions": [
            {
                "LastModified": "2015-11-10T00:20:11.000Z",
                "VersionId": "Rb_l2T8UHDkFEwCgJjhlgPOZ********",
                "ETag": "\"0622528de826c0df5db1258a********\"",
                "StorageClass": "STANDARD",
                "Key": "index.html",
                "Owner": {
                    "DisplayName": "my-username",
                    "ID": "7009a8971cd660687538875e7c86c5b672fe116bd438f46db45460dd********"
                },
                "IsLatest": true,
                "Size": 38
            },
            {
                "LastModified": "2015-11-09T23:26:41.000Z",
                "VersionId": "rasWWGpgk9E4s0LyTJgusGeR********",
                "ETag": "\"06225825b8028de826c0df5d********\"",
                "StorageClass": "STANDARD",
                "Key": "index.html",
                "Owner": {
                    "DisplayName": "my-username",
                    "ID": "7009a8971cd660687538875e7c86c5b672fe116bd438f46db45460dd********"
                },
                "IsLatest": false,
                "Size": 38
            }
        ]
     }
     ```

     {% endcut %}

     Чтобы выбрать только один объект:

     1. Установите и инициализируйте [jq](https://stedolan.github.io/jq/download/).
     1. Отфильтруйте результат:

        ```bash
        aws s3api list-object-versions \
          --endpoint-url https://{{ s3-storage-host }} \
          --bucket <имя_бакета> \
          --prefix <префикс_ключа_объекта> \
        | jq '.Versions | map(select(.Key == "<ключ_объекта>"))'
        ```

     Подробнее о команде читайте в ее описании в [документации Amazon](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/s3api/list-object-versions.html).

  1. (Опционально) Проверьте содержимое выбранной версии перед восстановлением. Скачайте ее в отдельный файл с помощью команды `get-object`. Текущая версия в бакете при этом не изменится.

     ```bash
     aws s3api get-object \
       --endpoint-url https://{{ s3-storage-host }} \
       --bucket <имя_бакета> \
       --key "<ключ_объекта>" \
       --version-id "<идентификатор_версии>" \
       "<путь_к_новому_файлу>"
     ```

     Укажите значения `Key` и `VersionId` из одной записи массива `Versions`. Для последнего аргумента выберите имя файла, которого еще нет на диске. Например, чтобы проверить одну из версий `index.html`, сохраните ее как `index.preview.html`.

     Проверьте содержимое файла. Если вы выбрали нужную версию, используйте ее идентификатор на следующем шаге.

  1. Скопируйте версию объекта в тот же бакет с тем же ключом, чтобы она стала текущей версией объекта:

     ```bash
     aws s3api copy-object \
       --endpoint-url https://{{ s3-storage-host }} \
       --bucket <имя_бакета> \
       --copy-source <имя_бакета>/<ключ_объекта>?versionId=<идентификатор_версии> \
       --key <ключ_объекта>
     ```

     Где:

     * `--bucket` – имя бакета.
     * `--copy-source` – исходный объект для копирования с указанием идентификатора нужной версии.
     * `--key` – ключ целевого объекта. Чтобы восстановить версию объекта, ключи целевого и исходного объектов должны совпадать.

     Результат:

     ```text
     {
       "CopyObjectResult": {
         "LastModified": "<дата_и_время_последнего_изменения_объекта>",
         "ETag": "\"589c8b79c230a6ecd5a7e1d040a9a030\""
       },
       "VersionId": "<идентификатор_восстановленной_версии_объекта>"
     }
     ```

     Подробнее о команде читайте в ее описании в [документации Amazon](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/s3api/copy-object.html).

- API {#api}

  Чтобы восстановить версию объекта:

  1. Получите идентификатор нужной версии объекта с помощью метода S3 API [listObjectVersions](../../s3/api-ref/bucket/listObjectVersions.md).
  1. Скопируйте версию объекта в тот же бакет с тем же ключом с помощью метода S3 API [copy](../../s3/api-ref/object/copy.md).

{% endlist %}
