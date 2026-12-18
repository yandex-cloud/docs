---
title: Трансляции и эпизоды в {{ video-full-name }}
description: Как в {{ video-name }} выбрать тип эпизода и режим задержки, опубликовать эфир, сохранить запись и проверить качество входящего сигнала.
alternate:
  - href: ru/video/concepts/streams.md
    type: text/markdown
    title: Markdown version
---

# Трансляции в {{ video-name }}

Для прямого эфира на [канале](index.md#channels) нужны _трансляция_ и хотя бы один _эпизод_. В настройках трансляции вы указываете, откуда и как {{ video-name }} получает видеосигнал. От настроек эпизода зависит, какую часть эфира увидят зрители и сохранится ли запись.

Например, для онлайн-конференции можно создать одну трансляцию и отдельный [эпизод](#episodes) для каждого доклада. У каждого эпизода будет своя ссылка.


## Прием видеосигнала {#streams}

При [создании трансляции](../operations/streams/create.md) выберите протокол передачи видеосигнала — [RTMP](https://ru.wikipedia.org/wiki/RTMP) или [SRT](https://en.wikipedia.org/wiki/Secure_Reliable_Transport).

Способ подключения зависит от источника сигнала:

{% include [push-pull](../../_includes/video/push-pull.md) %}

Для трансляции из OBS Studio достаточно [настроить один поток](../operations/streams/start.md#configure-obs). {{ video-name }} [подготовит варианты трансляции разного качества](index.md#processing), а плеер выберет подходящий для каждого зрителя.

{% include [streams-limits-notice](../../_includes/video/streams-limits-notice.md) %}


### Режим задержки {#latency}

_Задержка_ — время от захвата видео до его воспроизведения у зрителя. В [настройках трансляции](../operations/streams/update.md) доступны два режима:

* `{{ ui-key.yacloud_video.streams.option_segment-duration-standart }}` — 15–20 секунд. Действует по умолчанию и помогает сгладить перебои в сети.
* `{{ ui-key.yacloud_video.streams.option_segment-duration-low }}` — 4–5 секунд. Подходит, например, для ответов на вопросы в прямом эфире. Зрителям потребуется стабильное интернет-соединение.


## Эпизоды {#episodes}

При [создании эпизода](../operations/streams/create.md#create-episode) выберите один из двух типов:

* `{{ ui-key.yacloud_video.streams.label_episode-type-live }}` — время окончания задавать не нужно. Запись не сохраняется. Пока идет эфир, зрители могут перематывать его назад в пределах [буфера перемотки](*rewind-buffer).

* `{{ ui-key.yacloud_video.streams.label_episode-type-broadcast }}` — вы задаете время начала и окончания эпизода. Зрители могут посмотреть этот фрагмент трансляции в прямом эфире и [в записи](#recording).


### Запуск и статусы эпизода {#statuses}

Чтобы [начать трансляцию](../operations/streams/start.md#start-stream), включите опцию **{{ ui-key.yacloud_video.streams.label_enable-broadcast }}** и запустите передачу видеосигнала. Если включена опция **{{ ui-key.yacloud_video.streams.label_auto-publish-streams }}**, сервис опубликует эпизоды при поступлении сигнала.

В блоке **{{ ui-key.yacloud_video.streams.title_stream-episodes }}** отображается статус каждого эпизода:

* `{{ ui-key.yacloud_video.streams.status_offline }}` — эфир еще не начался или уже завершился.
* `{{ ui-key.yacloud_video.streams.status_preparing }}` — за несколько минут до начала эфира сервис готовится к обработке потока и ожидает видеосигнал.
* `{{ ui-key.yacloud_video.streams.status_ready }}` — сервис получил сигнал. Если автозапуск выключен, нажмите ![play](../../_assets/console-icons/circle-play.svg) **{{ ui-key.yacloud_video.streams.label_start-broadcast }}**.
* `{{ ui-key.yacloud_video.streams.status_on-air }}` — эфир идет. Вы можете [проверить, доступен ли он зрителям](../operations/streams/start.md#test).

Эфир завершится в указанное время или когда вы выключите опцию **{{ ui-key.yacloud_video.streams.label_enable-broadcast }}**.


### Публикация и доступ {#stream-parameters}

Для каждого эпизода можно [получить прямую ссылку или код вставки](../operations/streams/get-link.md). Ссылку можно отправить зрителям, а код — добавить на страницу сайта.

В [настройках эпизода](../operations/streams/update.md#update-episode) можно выбрать постоянную или временную ссылку. Срок действия временной ссылки — не более 12 часов. Вы можете [отозвать доступ](../operations/streams/revoke-access.md), не удаляя эпизод.

При получении ссылки или кода вставки можно скрыть элементы управления [плеером](player.md). Также доступны две настройки воспроизведения:

{% include [publication-parameters](../_includes/video/publication-parameters.md) %}

Автозапуск в плеере не влияет на время публикации эпизода. Браузер может [ограничить автозапуск](../autoplay-policy.md), особенно если звук включен.

Для эпизода можно выбрать [шаблон плеера](presets.md) и [добавить обложку](../operations/streams/add-thumbnail.md). Обложка отображается в интерфейсе {{ video-name }} и в плеере.

{% include [image-characteristic](../../_includes/video/image-characteristic.md) %}

{% include [iframe-settings](../../_includes/video/iframe-settings.md) %}


### Запись эпизода {#recording}

Если вы выбрали тип `{{ ui-key.yacloud_video.streams.label_episode-type-broadcast }}`, после эфира зрители смогут посмотреть запись по ссылке на эпизод. Загружать запись как отдельное видео не нужно.

Завершенный эпизод можно [добавить в плейлист](../operations/streams/add-to-playlist.md) вместе с [загруженными видео](videos.md).

Чтобы [скачать запись эпизода](../operations/streams/download.md), дождитесь, пока сервис сохранит запись всей трансляции.


## ИИ-возможности {#ai-capabilities}

При создании или изменении трансляции через API можно включить суммаризацию, нейроперевод и автоматическую генерацию субтитров. В [режиме низкой задержки](#latency) нейроперевод и автоматическая генерация субтитров недоступны.

Укажите настройки обработки в поле `processingSettings` в [REST API](../api-ref/StreamLine/create.md#yandex.cloud.video.v1.StreamLineProcessingSettings) или `processing_settings` в [gRPC API](../api-ref/grpc/StreamLine/create.md#yandex.cloud.video.v1.StreamLineProcessingSettings).


## Резервный источник видеосигнала {#backup-source}

_Резервный источник видеосигнала_ позволяет продолжить эфир при потере основного сигнала. {{ video-name }} поддерживает резервирование для трансляций по протоколам RTMP и SRT.

Для [настройки резервирования](../operations/streams/start.md#configure-backup) в режиме `RTMP Push` нужны резервный адрес сервера и ключ. Основной и резервный источники одновременно передают одно и то же видео со звуком. Каждый использует свой адрес и ключ.

{{ video-name }} обрабатывает один из сигналов. Отдельный эпизод для резервного сигнала не нужен.

```mermaid
flowchart LR
    main["Основной отправитель"] --> mainInput["Основной вход"]
    backup["Резервный отправитель"] --> backupInput["Резервный вход"]
    mainInput --> line["Одна трансляция"]
    backupInput --> line
    line --> episode["Эпизод"]
    episode --> player["Плеер"]
```

Режим выбора источника задает параметр `inputSource` в REST API или `input_source` в gRPC API:

* `MAIN` — только основной источник. Используется по умолчанию при создании трансляции через API.
* `BACKUP` — только резервный источник.
* `ANY` — любой доступный источник. При потере основного сигнала сервис продолжит эфир с резервного источника, если тот доступен.

Если оба сигнала передает одна программа, при сбое программы или компьютера эфир прервется. Чтобы снизить риск, используйте два независимых компьютера или аппаратных кодировщика с разными интернет-подключениями и резервным питанием.

Если оба источника используют одну камеру, видеомикшер или разветвитель, сбой общего устройства может прервать эфир.


## Проверка состояния трансляции {#streams-monitoring}

Чтобы [проверить качество входящего сигнала](../operations/streams/monitoring.md), сопоставьте изменения на графиках с ошибками в журнале событий за тот же период.

В {{ video-name }} доступны следующие метрики:

* `FPS видео и аудио` — количество кадров в секунду в каждой дорожке. Если значение снижается, оборудованию может не хватать производительности.

* `Битрейт видео и аудио` — объем данных, которые поступают за секунду. Резкое снижение битрейта может указывать на проблемы с сетью или источником сигнала.

* `Stream drift` — отставание передачи видео и аудио от реального времени.

* `Stream drift semaphore` — индикатор отклонения `Stream drift` от среднего значения за последние 30 секунд:

  * `Зеленый` — до 500 мс. Показатель в пределах нормы.
  * `Желтый` — от 500 до 1 000 мс. Проверьте источник сигнала и сеть.
  * `Красный` — более 1 000 мс. Возможны прерывания трансляции.

В журнале для каждого события указаны дата, время, описание и тип — `{{ ui-key.yacloud_video.streams.label_severity-info }}` или `{{ ui-key.yacloud_video.streams.label_severity-error }}`.


## Статистика просмотров {#streams-statistics}

[Статистика просмотров](../operations/streams/get-statistics.md) доступна для всей трансляции и каждого эпизода. Например, можно сравнить число зрителей на разных докладах конференции.

{% include [statistics-description](../_includes/video/statistics-description.md) %}


## Трансляции и эпизоды в API {#api}

Трансляции в интерфейсе {{ video-name }} соответствует ресурс `StreamLine` типа `autoLine`. Ресурс `Stream` и тип линии `manualLine` в интерфейсе не отображаются.

Эпизоду соответствует ресурс `Episode`. При создании эпизода укажите идентификатор трансляции в поле `lineId` в REST API или `line_id` в gRPC API.


## Примеры использования {#examples}

* [Как провести трансляцию с помощью OBS Studio](../streaming.md)
* [Как настроить резервный источник видеосигнала](../operations/streams/start.md#configure-backup)
* [Как проверить переключение на резервный источник](../operations/streams/start.md#test-backup)


#### Полезные ссылки {#see-also}

* [{#T}](../operations/streams/obs-config-help.md)
* [{#T}](../operations/playlists/get-link.md)
* [Как начать работать с API](../api-ref/quickstart.md)

[*rewind-buffer]: {% include notitle [rewind-buffer](../../_popups/video/streams.md#rewind-buffer) %}
