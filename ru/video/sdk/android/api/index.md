---
title: Справочник API видеоплеера для Android
description: Классы и интерфейсы SDK для Android. Создание плеера, управление воспроизведением и обработка событий.
alternate:
  - href: ru/video/sdk/android/api/index.md
    type: text/markdown
    title: Markdown version
---

# Справочник API видеоплеера для Android

Чтобы подключить SDK к приложению, перейдите к разделу [Начало работы](../getting-started.md). В справочнике приведены сигнатуры классов и методов SDK версии 2.3.0 на языке Kotlin.


## Создание объектов в Kotlin и Java {#builders}

Для некоторых классов SDK предоставляет одноименную функцию и вложенный класс `Builder`. В примерах ниже `videoUrl` — прямая ссылка на видео, а [PlaybackConfig](cloud-video-player-api/PlaybackConfig.md#create) задает автоматический запуск воспроизведения.

* В Kotlin передайте обязательные параметры в функцию из раздела «Создание», а остальные свойства задайте в блоке настройки. Например, `PlaybackConfig(videoUrl) { autoPlay = true }`.
* В Java передайте обязательные параметры в конструктор `Builder`, задайте остальные свойства методами `set…` и вызовите `build()`. Например, `new PlaybackConfig.Builder(videoUrl).setAutoPlay(true).build()`.

Чтобы вызывать `serializer()` у классов с аннотацией `@Serializable`, добавьте `org.jetbrains.kotlinx:kotlinx-serialization-core` в зависимости модуля приложения, если этой библиотеки еще нет в проекте.


## Создание плеера {#player-creation-and-lifecycle}

* [AudioConfig](cloud-video-player-api/AudioConfig.md). Определяет, как плеер реагирует на смену аудиофокуса и отключение наушников.
* [CloudVideoPlayer](cloud-video-player-api/CloudVideoPlayer.md). Управляет воспроизведением одного источника видео.
* [CloudVideoPlayerFactory](cloud-video-player-api/CloudVideoPlayerFactory.md). Создает независимые экземпляры плеера.
* [CloudVideoPlayerUtil](cloud-video-player/CloudVideoPlayerUtil.md). Предоставляет точку входа в SDK для приложений на Java.
* [Credentials](cloud-video-player-api/Credentials.md). Задает данные для аутентификации при воспроизведении видео.
* [DeviceInfoConfig](cloud-video-player-api/DeviceInfoConfig.md). Позволяет сопоставить сессии воспроизведения на одном устройстве.
* [DrmConfig](cloud-video-player-api/DrmConfig.md). Задает настройки Widevine DRM для воспроизведения защищенного видео.
* [PlayerInitConfig](cloud-video-player-api/PlayerInitConfig.md). Задает настройки плеера при его создании.


## Воспроизведение {#playback-control-and-content}

* [PlaybackConfig](cloud-video-player-api/PlaybackConfig.md). Задает источник видео и параметры начала воспроизведения.
* [PlayerState](cloud-video-player-api/PlayerState.md). Описывает текущее состояние плеера.
* [PositionRange](cloud-video-player-api/PositionRange.md). Задает диапазон позиций воспроизведения. Обе границы входят в диапазон.
* [RepeatMode](cloud-video-player-api/RepeatMode.md). Задает действие после завершения воспроизведения.
* [VideoData](cloud-video-player-api/VideoData.md). Описывает видео, которое подготовил плеер.
* [VideoSize](cloud-video-player-api/VideoSize.md). Описывает размеры и ориентацию видеокадра.
* [VideoType](cloud-video-player-api/VideoType.md). Определяет, от какого момента плеер отсчитывает время.


## События плеера {#player-events}

* [PlayerListener](cloud-video-player-api/PlayerListener.md). Получает события воспроизведения, изменения дорожек и ошибки.
* [PlayerStateListener](cloud-video-player-api/PlayerStateListener.md). Получает уведомления о смене состояния плеера.


## Дорожки и качество {#track-and-quality-selection}

* [Format](cloud-video-player-api/Format.md). Описывает параметры видео, аудиодорожки или субтитров.
* [TrackType](cloud-video-player-api/TrackType.md). Указывает, для какой части потока плеер возвращает дорожки.
* [TrackVariant](cloud-video-player-api/TrackVariant.md). Описывает один вариант в списке доступных дорожек.


## Субтитры {#subtitles-and-text}

* [CaptionStyleCompat](cloud-video-player-ui/CaptionStyleCompat.md). Задает цвета, оформление краев и шрифт субтитров.
* [Cue](cloud-video-player-api/Cue.md). Описывает текст или изображение субтитров, их размер и положение в кадре.
* [CueGroup](cloud-video-player-api/CueGroup.md). Объединяет субтитры, которые должны отображаться одновременно.
* [SubtitleView](cloud-video-player-ui/SubtitleView.md). Показывает текстовые и графические субтитры поверх видео.


## Интерфейс плеера {#player-ui}

* [CloudPlayerDebugView](cloud-video-player-debug-ui/CloudPlayerDebugView.md). Показывает поверх видео битрейт, разрешение, сведения о буфере и кодеке.
* [CloudVideoPlayerAspectRatioFrameLayout](cloud-video-player-ui/CloudVideoPlayerAspectRatioFrameLayout.md). Подбирает размеры области видео с учетом пропорций кадра.
* [CloudVideoPlayerSkinView](cloud-video-player-ui/CloudVideoPlayerSkinView.md). Выводит видео, элементы управления, настройки дорожек и сообщения об ошибках.
* [CloudVideoPlayerView](cloud-video-player-ui/CloudVideoPlayerView.md). Выводит видео без готовой панели управления.
* [DoubleClickListener](cloud-video-player-ui/DoubleClickListener.md). Различает одиночное и двойное нажатия на элемент интерфейса.


## Фоновое воспроизведение и режим «Картинка в картинке» {#background-playback-and-pip}

* [CloudMedia](cloud-video-player-mediasession/CloudMedia.md). Определяет дополнительные действия в уведомлении и окне «Картинка в картинке».
* [CloudMediaConfig](cloud-video-player-mediasession/CloudMediaConfig.md). Настраивает уведомление о воспроизведении и кнопки в режиме «Картинка в картинке».
* [CloudPlayerBackgroundManager](cloud-video-player-mediasession/CloudPlayerBackgroundManager.md). Подключает приложение к сервису фонового воспроизведения и управляет общим плеером.


## Телеметрия {#analytics-and-tracking}

* [TrackingConfig](cloud-video-player-api/TrackingConfig.md). Настраивает отправку телеметрии плеера.
* [TrackingUrlParams](cloud-video-player-api/TrackingUrlParams.md). Задает адрес сервера, который принимает телеметрию плеера.


## Ошибки {#errors}

Если плеер перешел в состояние `FATAL`, определите причину остановки по [подклассу PlaybackException](cloud-video-player-api/PlaybackException.md#types). Как получить исключение и повторить попытку воспроизведения, читайте в разделе [Обработка ошибок](../error-handling.md).
