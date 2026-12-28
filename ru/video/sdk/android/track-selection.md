---
title: Выбор качества видео, аудиодорожки и субтитров
description: Узнайте, как получить список дорожек, выбрать качество видео и аудиодорожку, включить или отключить субтитры в приложении для Android.
alternate:
  - href: ru/video/sdk/android/track-selection.md
    type: text/markdown
    title: Markdown version
---

# Выбор качества видео, аудиодорожки и субтитров

В готовом интерфейсе [CloudVideoPlayerSkinView](api/cloud-video-player-ui/CloudVideoPlayerSkinView.md) пользователь выбирает качество видео, аудиодорожку и субтитры в настройках. Если вы создаете свое меню, получите варианты у плеера.


## Получите список дорожек {#available}

Сразу после `setSource` список может быть пустым. Плеер заполняет его по мере загрузки манифеста. Чтобы обновить меню, подпишитесь на события [PlayerListener](api/cloud-video-player-api/PlayerListener.md) до вызова `setSource`.

```kotlin
val trackListener = object : PlayerListener {
    override fun onAvailableTracksChanged(
        trackType: Int,
        availableTracks: List<TrackVariant>
    ) {
        if (trackType == TrackType.AUDIO) {
            val names = availableTracks.map { it.title }
            Log.d("Video", "Аудиодорожки: $names")
        }
    }

    override fun onTrackChanged(trackType: Int, newTrackVariant: TrackVariant) {
        Log.d("Video", "Выбран вариант: " + newTrackVariant.title)
    }
}
player.addPlayerListener(trackListener)
```

Для подписи пункта меню используйте `title`, для отметки текущего варианта используйте `selected`. Свойство `format` содержит параметры [Format](api/cloud-video-player-api/Format.md) и может быть равно `null`. После смены источника запросите список заново.


## Выберите качество видео {#quality}

Вызовите `getAvailableTracks` с типом `TrackType.VIDEO`. В примере плеер выбирает вариант высотой 720 пикселей, только если он есть в потоке.

```kotlin
val qualities = player.getAvailableTracks(TrackType.VIDEO)
val quality = qualities.firstOrNull {
    it.type == TrackVariant.Type.FIXED && it.format?.height == 720
}
if (quality != null) {
    player.setTrack(quality)
}
```

Метод `setTrack` возвращает `false`, если вариант больше недоступен. Узнать текущую дорожку можно через `player.getCurrentTrack(TrackType.VIDEO)`. Для возврата к автоматическому выбору найдите вариант `AUTO`.

```kotlin
player.getAvailableTracks(TrackType.VIDEO)
    .firstOrNull { it.type == TrackVariant.Type.AUTO }
    ?.let { player.setTrack(it) }
```


## Выберите аудиодорожку и субтитры {#language}

Чтобы получить список аудиодорожек, вызовите `player.getAvailableTracks(TrackType.AUDIO)`. Если на одном языке доступно несколько вариантов озвучивания, выберите нужный по названию `title`.

Чтобы включить субтитры, вызовите `player.getAvailableTracks(TrackType.TEXT)`. Найдите вариант `TrackVariant.Type.FIXED` по названию `title` или языковому тегу `format?.language` и передайте его в метод `setTrack`.

Чтобы отключить субтитры, выберите вариант `TrackVariant.Type.DISABLED`. В примере плеер выбирает первую аудиодорожку с языковым тегом `ru` и отключает субтитры.

```kotlin
player.getAvailableTracks(TrackType.AUDIO)
    .firstOrNull { it.type == TrackVariant.Type.FIXED && it.format?.language == "ru" }
    ?.let { player.setTrack(it) }

player.getAvailableTracks(TrackType.TEXT)
    .firstOrNull { it.type == TrackVariant.Type.DISABLED }
    ?.let { player.setTrack(it) }
```

Когда меню больше не нужно, вызовите `player.removePlayerListener(trackListener)`. Все [режимы выбора дорожек](api/cloud-video-player-api/TrackVariant.md#type) описаны в справочнике API.
