---
title: Как оптимизировать изображения в {{ cdn-full-name }}
description: Как подключить обработку изображений в {{ cdn-name }}, задать параметры в URL, подписать ссылку и проверить результат.
alternate:
  - href: ru/cdn/operations/resources/optimize-images.md
    type: text/markdown
    title: Markdown version
---

# Оптимизировать изображения в {{ cdn-full-name }}

{% include [image-optimization-intro](../../../_includes/cdn/image-optimization-intro.md) %}

[Подробнее об оптимизации изображений](../../concepts/image-optimization.md)

Чтобы попробовать обработку до подключения, откройте ссылки из раздела [Примеры запросов](#request-examples).


## Настроить обработку изображений для нового ресурса {#enable-new}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором хотите создать CDN-ресурс.
  1. [Перейдите]({{ link-console-main }}/link/cdn) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_cdn }}**.
  1. На вкладке ![nodes-right](../../../_assets/console-icons/nodes-right.svg) **{{ ui-key.yacloud.cdn.label_resources-list }}** нажмите **{{ ui-key.yacloud.cdn.button_resource-create }}**.
  1. Задайте [основные настройки ресурса](./create-resource.md), параметры кеширования и HTTP-заголовки. Нажмите **{{ ui-key.yacloud.cdn.button_wizard-create }}**.
  1. На шаге **{{ ui-key.yacloud.cdn.value_stepper-additional }}** в блоке **{{ ui-key.yacloud.cdn.label_shielding-section }}** включите опцию **{{ ui-key.yacloud.cdn.label_shielding-settings-title }}**.
  1. В поле **{{ ui-key.yacloud.cdn.label_shielding-location }}** выберите локацию экранирующего сервера, например `Russia / Moscow / msk`.
  1. В блоке **Настройка конвертера и ресайзера изображений**:
      1. Включите опцию **Конвертер и ресайзер изображений**. Без экранирования источников эта опция недоступна.
      1. Чтобы разрешить обработку только по [подписанным ссылкам](#sign-url), включите опцию **Доступ к оригиналу изображений по защищенному токену**. В обязательном поле **{{ ui-key.yacloud.cdn.field_secure-key }}** введите ключ подписи.
  1. Нажмите **{{ ui-key.yacloud.common.continue }}**.

- REST API {#api}

    1. Чтобы [создать CDN-ресурс](./create-resource.md), вызовите метод [create](../../api-ref/Resource/create.md) для ресурса [Resource](../../api-ref/Resource/index.md). Дождитесь завершения операции и сохраните идентификатор ресурса из поля `metadata.resourceId`.
    1. В консоли управления [включите экранирование источников](./enable-shielding.md) для созданного ресурса.
    1. [Включите обработку изображений](#enable) методом [update](../../api-ref/Resource/update.md). Задайте для `options.imageResizer.enabled` значение `true`. Чтобы разрешить обработку только по [подписанным ссылкам](#sign-url), укажите ключи подписи в `options.imageResizer.secrets.values`.

- gRPC API {#grpc-api}

    1. Чтобы [создать CDN-ресурс](./create-resource.md), вызовите [ResourceService/Create](../../api-ref/grpc/Resource/create.md). Дождитесь завершения операции и сохраните идентификатор ресурса из поля `resource_id` в метаданных `CreateResourceMetadata`.
    1. Получите список локаций экранирующих серверов вызовом [ShieldingService/ListAvailableLocations](../../api-ref/grpc/Shielding/listAvailableLocations.md). Передайте идентификаторы каталога `folder_id` и ресурса `resource_id`.
    1. Чтобы включить [экранирование источников](../../concepts/origins-shielding.md), вызовите [ShieldingService/Activate](../../api-ref/grpc/Shielding/activate.md). Передайте идентификатор ресурса `resource_id` и идентификатор выбранной локации `location_id`. Дождитесь завершения операции.
    1. [Включите обработку изображений](#enable) вызовом [ResourceService/Update](../../api-ref/grpc/Resource/update.md). Задайте для `options.image_resizer.enabled` значение `true`. Чтобы разрешить обработку только по [подписанным ссылкам](#sign-url), укажите ключи подписи в `options.image_resizer.secrets.values`.

{% endlist %}

Дождитесь [применения настроек](../../concepts/resource.md#delay). Это может занять до 15 минут. Затем [запросите обработанное изображение](#transform).


## Настроить обработку изображений для существующего ресурса {#enable}

Убедитесь, что для CDN-ресурса [включено экранирование источников](./enable-shielding.md).

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором находится CDN-ресурс.
  1. [Перейдите]({{ link-console-main }}/link/cdn) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_cdn }}**.
  1. На вкладке ![nodes-right](../../../_assets/console-icons/nodes-right.svg) **{{ ui-key.yacloud.cdn.label_resources-list }}** выберите нужный ресурс.
  1. На вкладке ![box](../../../_assets/console-icons/box.svg) **{{ ui-key.yacloud.cdn.label_resource-content }}** нажмите ![pencil](../../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.common.edit }}**.
  1. На странице **{{ ui-key.yacloud.cdn.label_edit-resource-content-title }}** в блоке **{{ ui-key.yacloud.cdn.label_additional }}** включите опцию **Конвертер и ресайзер изображений**.
  1. Чтобы разрешить обработку только по [подписанным ссылкам](#sign-url), включите опцию **Доступ к оригиналу изображений по защищенному токену**. В обязательном поле **{{ ui-key.yacloud.cdn.field_secure-key }}** введите ключ подписи.
  1. Нажмите **{{ ui-key.yacloud.common.save }}**.

  Чтобы отключить обработку, на странице **{{ ui-key.yacloud.cdn.label_edit-resource-content-title }}** выключите опцию **Конвертер и ресайзер изображений** и нажмите **{{ ui-key.yacloud.common.save }}**.

- REST API {#api}

    1. [Получите идентификатор CDN-ресурса](./get-resources-info.md) и [IAM-токен](../../api-ref/authentication.md).
    1. Воспользуйтесь методом [update](../../api-ref/Resource/update.md) для ресурса [Resource](../../api-ref/Resource/index.md). Чтобы изменить только настройки обработки изображений, укажите в `updateMask` путь `options.imageResizer`.

        Следующий запрос включает обработку изображений с проверкой подписи.

        ```http
        PATCH https://cdn.{{ api-host }}/cdn/v1/resources/<идентификатор_ресурса>
        Authorization: Bearer <iam_токен>
        Content-Type: application/json

        {
          "updateMask": "options.imageResizer",
          "options": {
            "imageResizer": {
              "enabled": true,
              "secrets": {
                "values": ["<ключ_подписи>"]
              }
            }
          }
        }
        ```

        Где:
        * `enabled` — задайте `true`, чтобы включить обработку, или `false`, чтобы отключить.
        * `secrets.values` — полный список ключей подписи. Можно указать до четырех ключей длиной до 256 байт каждый. Новый список заменяет предыдущий, поэтому включите в него все ключи, которые хотите сохранить.

        При первом включении без проверки подписи не передавайте блок `secrets`. Если при обновлении настроек опустить этот блок, действующие ключи сохранятся даже при отключении обработки. Чтобы удалить все ключи, передайте `"secrets": {"values": []}`.

    1. Дождитесь завершения операции и запросите настройки ресурса методом [get](../../api-ref/Resource/get.md). Если обработка включена, поле `options.imageResizer.enabled` имеет значение `true`.

- gRPC API {#grpc-api}

    1. [Получите идентификатор CDN-ресурса](./get-resources-info.md) и [IAM-токен](../../api-ref/authentication.md). Передайте токен в метаданных запроса `authorization: Bearer <iam_токен>`.
    1. Вызовите [ResourceService/Update](../../api-ref/grpc/Resource/update.md). Чтобы изменить только настройки обработки изображений, добавьте путь `options.image_resizer` в `update_mask.paths`.

        Следующий запрос `UpdateResourceRequest` в текстовом формате Protobuf включает обработку изображений с проверкой подписи.

        ```text
        resource_id: "<идентификатор_ресурса>"
        update_mask {
          paths: "options.image_resizer"
        }
        options {
          image_resizer {
            enabled { value: true }
            secrets {
              values: "<ключ_подписи>"
            }
          }
        }
        ```

        Где:
        * `enabled.value` — задайте `true`, чтобы включить обработку, или `false`, чтобы отключить.
        * `secrets.values` — полный список ключей подписи. Передайте до четырех ключей длиной до 256 байт каждый. Для каждого ключа повторите поле `values`. Новый список заменяет предыдущий, поэтому включите в него все ключи, которые хотите сохранить.

        При первом включении без проверки подписи не передавайте блок `secrets`. Если при обновлении настроек опустить этот блок, действующие ключи сохранятся даже при отключении обработки. Чтобы удалить все ключи, передайте `secrets {}`.

    1. Дождитесь завершения операции и запросите настройки ресурса вызовом [ResourceService/Get](../../api-ref/grpc/Resource/get.md). Если обработка включена, поле `options.image_resizer.enabled` имеет значение `true`.

{% endlist %}

На [применение настроек](../../concepts/resource.md#delay) может потребоваться до 15 минут.

Если вы включили проверку подписи или отозвали ключ, [очистите кеш](./purge-cache.md) ранее полученных вариантов изображения. Иначе CDN может [вернуть их без проверки подписи](../../concepts/image-optimization.md#signed-parameters).


## Запросить обработанное изображение {#transform}

В {{ cdn-name }} проверяется подпись только в запросах с сегментом `ycimg(...)`. Доступ к [оригиналу по прямой ссылке](#original) регулируется в настройках CDN-ресурса.

1. Возьмите URL изображения на домене CDN-ресурса. В примере используется [изображение JPEG размером 2 205 × 1 240 пикселей](https://demo.yccdn.ru/img/1mb.jpg).
1. Добавьте сегмент `ycimg(...)` в начало пути URL. В скобках перечислите через запятую [параметры обработки](../../concepts/image-optimization.md#parameters) в формате `имя=значение`. Если для ресурса заданы ключи, [подпишите ссылку](#sign-url).

    ```text
    https://<домен_ресурса>/ycimg(<параметры>)/<путь_к_файлу>
    ```

1. Отправьте GET-запрос по полученному URL. Пример URL:

    > <https://demo.yccdn.ru/ycimg(w=320,h=240,rt=fill,gravity=top,fmt=webp)/img/1mb.jpg>

    При успешной обработке {{ cdn-name }} вернет изображение WebP размером 320 × 240 пикселей с обрезкой относительно верхнего края.

## Примеры запросов {#request-examples}

Откройте ссылку из примера, чтобы посмотреть результат на демонстрационном ресурсе `demo.yccdn.ru`.

Для обработки своего изображения замените `demo.yccdn.ru` на доменное имя вашего CDN-ресурса, а `/img/1mb.jpg` — на путь к файлу. Если для ресурса заданы ключи подписи, добавьте [`img_sig`](#sign-url) в каждый запрос с сегментом `ycimg(...)`.

### Предпросмотр шириной до 640 пикселей {#preview}

> <https://demo.yccdn.ru/ycimg(w=640,fmt=webp)/img/1mb.jpg>

В режиме по умолчанию `fit-down` изображение масштабируется пропорционально, без увеличения. Результат для демонстрационного изображения — WebP размером 640 × 360 пикселей.

### Квадратная миниатюра {#square-thumbnail}

> <https://demo.yccdn.ru/ycimg(w=300,h=300,rt=fill,gravity=center,fmt=webp)/img/1mb.jpg>

Изображение заполняет область 300 × 300 пикселей. Лишнее обрезается относительно центра.

### Обложка с привязкой к верхнему краю {#cover}

> <https://demo.yccdn.ru/ycimg(w=1200,h=630,rt=fill,gravity=top,fmt=avif,quality=balanced)/img/1mb.jpg>

Изображение преобразуется в AVIF размером 1 200 × 630 пикселей с обрезкой относительно верхнего края.

### Конвертация в WebP {#webp}

> <https://demo.yccdn.ru/ycimg(fmt=webp,quality=high)/img/1mb.jpg>

Запрос задает формат и качество без изменения размеров изображения. Результат для демонстрационного изображения — WebP размером 2 205 × 1 240 пикселей.

### Запрос оригинала {#original}

Чтобы получить исходное изображение, используйте прямую ссылку на файл без сегмента `ycimg(...)`.

> <https://demo.yccdn.ru/img/1mb.jpg>

Доступ по прямой ссылке определяется настройками доступа CDN-ресурса. Подпись `img_sig` применяется только к запросам с сегментом `ycimg(...)`.

## Подписать ссылку {#sign-url}

Если для CDN-ресурса задан ключ подписи, формируйте ссылку на сервере приложения. Подставьте в пример доменное имя вашего CDN-ресурса и путь к изображению:

```text
https://cdn.example.com/ycimg(w=320,fmt=webp,img_sig=<подпись>)/images/cat-one.jpg
```

1. Возьмите URL-кодированный путь к оригиналу с начальным `/` в том же виде, в каком он войдет в ссылку. Например, `/images/cat-one.jpg`. Используйте только путь к оригиналу, без домена, сегмента `ycimg(...)` и строки запроса после `?`.
1. Отсортируйте переданные параметры обработки по имени, исключив сам `img_sig`. Примените процентное кодирование значений в UTF-8. Латинские буквы, цифры и символы `-`, `_`, `.` и `~` оставьте без изменений. В кодах вида `%HH` используйте прописные шестнадцатеричные цифры. Соедините пары `имя=значение` запятыми без пробелов.
1. Запишите подряд путь, один символ перевода строки LF (`\n`) и строку параметров.

    ```text
    /images/cat-one.jpg
    fmt=webp,w=320
    ```

1. Вычислите HMAC-SHA256 от полученной строки в UTF-8 с действующим ключом подписи ресурса. Закодируйте результат в base64url и удалите завершающие символы `=`.
1. Добавьте результат как значение `img_sig` внутри `ycimg(...)`. В ссылке используйте те же закодированные значения параметров. Порядок параметров в ссылке произвольный. Если поменяли путь, набор параметров или их значения, вычислите подпись заново.

### Пример на Python {#sign-python}

Передайте ключ подписи CDN-ресурса в переменной окружения `CDN_IMAGE_SIGNING_KEY`.

```python
import base64
import hmac
import os
from urllib.parse import quote

image_path = "/images/cat-one.jpg"
params = {"w": "320", "fmt": "webp"}
encoded_params = [
    f"{name}={quote(value, safe='')}" for name, value in sorted(params.items())
]
canonical_params = ",".join(encoded_params)

message = f"{image_path}\n{canonical_params}".encode("utf-8")
key = os.environ["CDN_IMAGE_SIGNING_KEY"].encode("utf-8")
digest = hmac.digest(key, message, "sha256")
signature = base64.urlsafe_b64encode(digest).decode("ascii").rstrip("=")

encoded_params.append(f"img_sig={signature}")
url_params = ",".join(encoded_params)
print(f"https://cdn.example.com/ycimg({url_params}){image_path}")
```

### Пример с OpenSSL {#sign-openssl}

Для локальной проверки используйте демонстрационный ключ `example-key`. Чтобы сравнить результат с примером на Python, задайте там тот же ключ. OpenSSL получает ключ в аргументе командной строки. Для рабочего ключа используйте пример на Python.

```bash
set -euo pipefail

image_path='/images/cat-one.jpg'
canonical_params='fmt=webp,w=320'

signature=$(
  printf '%s\n%s' "$image_path" "$canonical_params" |
    openssl dgst -sha256 -hmac 'example-key' -binary |
    openssl base64 -A |
    tr '/+' '_-' |
    tr -d '='
)

printf 'https://cdn.example.com/ycimg(%s,img_sig=%s)%s\n' \
  "$canonical_params" "$signature" "$image_path"
```

### Подписанная ссылка на оригинал {#sign-original}

Чтобы запросить оригинал через `ycimg(...)`, подпишите путь с завершающим переводом строки LF. В примере на Python для этого задайте `params = {}`. В скобках передайте только `img_sig`.

```text
https://cdn.example.com/ycimg(img_sig=<подпись>)/images/cat-one.jpg
```

## Проверить результат {#verify}

Успешный HTTP-статус может означать, что CDN вернул обработанное изображение или оригинал. Чтобы получить заголовки ответа, выполните GET-запрос с помощью `curl`. Если для вашего ресурса задан ключ подписи, передайте подписанный URL.

```bash
curl --silent --show-error --dump-header - --output /dev/null \
  'https://demo.yccdn.ru/ycimg(w=640,fmt=webp)/img/1mb.jpg'
```

Для обработанного изображения из примера CDN вернет следующие заголовки.

```text
X-YC-Image-Processed: yes
X-YC-Image-Source: transformed
X-YC-Image-Format: webp
X-YC-Image-Width: 640
X-YC-Image-Height: 360
```

Для проверки результата используйте заголовки из таблицы.

#|
|| **Заголовок** | **Значение** ||
|| `X-YC-Image-Processed` | `yes` — результат обработки. `no` — оригинал или ответ без изображения. ||
|| `X-YC-Image-Source` | `transformed` — результат обработки. `original` — оригинал. `none` — ответ без изображения. ||
|| `X-YC-Image-Fallback` | `yes` — CDN вернул оригинал вместо запрошенного преобразования. При успешном запросе оригинала через `ycimg(...)` значение равно `no`. ||
|| `X-YC-Image-Format` | Фактический формат изображения, если доступны метаданные. ||
|| `X-YC-Image-Width`, `X-YC-Image-Height` | Фактические размеры в пикселях, если доступны метаданные. При пропорциональном масштабировании размеры могут отличаться от запрошенных. ||
|| `X-YC-Image-Reason` | Причина возврата оригинала или отказа в обработке, если она известна. ||
|| `X-YC-Image-Error` | Числовой код ошибки обработки. Может отличаться от HTTP-статуса ответа. ||
|| `X-YC-Image-Error-Parameter` | Имя параметра, вызвавшего ошибку, если его удалось определить. ||
|| `X-YC-Image-Duration-Us` | Суммарное время выполнения задач в пуле обработки ресайзера в микросекундах. Заголовок может присутствовать, если ресайзер сгенерировал изображение для этого запроса. ||
|#

Например, при [запросе с недопустимой шириной](<https://demo.yccdn.ru/ycimg(w=0)/img/1mb.jpg>) (`w=0`) CDN возвращает демонстрационный оригинал с кодом HTTP 200 и заголовком `X-YC-Image-Fallback: yes`. На ошибку указывают заголовки `X-YC-Image-Error: 400` и `X-YC-Image-Error-Parameter: w`. Если получили оригинал вместо обработанного изображения или ответ без изображения, воспользуйтесь [рекомендациями по диагностике](../../troubleshooting.md#image-optimization).

Чтобы оценить нагрузку, количество ошибок и время обработки на всем ресурсе, [посмотрите графики мониторинга](./get-stats.md#image-optimization).

#### Полезные ссылки {#see-also}

* [{#T}](../../concepts/image-optimization.md)
