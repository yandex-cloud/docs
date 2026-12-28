---
title: Интерфейс плеера и оформление субтитров
description: Добавьте готовый интерфейс или собственные кнопки, настройте масштабирование видео и вывод субтитров.
alternate:
  - href: ru/video/sdk/android/player-ui-and-subtitles.md
    type: text/markdown
    title: Markdown version
---

# Интерфейс плеера и оформление субтитров

Для вывода видео в модуле `cloud-video-player-ui` есть два компонента. [CloudVideoPlayerSkinView](api/cloud-video-player-ui/CloudVideoPlayerSkinView.md) показывает кнопки воспроизведения, шкалу времени, настройки дорожек и сообщения об ошибках. Выберите [CloudVideoPlayerView](api/cloud-video-player-ui/CloudVideoPlayerView.md), если хотите разместить свои кнопки.


## Разместите плеер в разметке {#layout}

Вместо создания `CloudVideoPlayerSkinView` в коде, как в [начальном примере](getting-started.md), сохраните разметку в `res/layout/activity_main.xml`.

```xml
<com.yandex.cloud.video.player.ui.CloudVideoPlayerSkinView
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:id="@+id/player_view"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    app:first_frame="true"
    app:keep_content_on_player_reset="false"
    app:resize_mode="fit"
    app:surface_type="surface_view" />
```

В `onCreate` замените строки создания и установки `playerView` следующими вызовами. После создания плеера сохраните строку `playerView.player = player`.

```kotlin
setContentView(R.layout.activity_main)
playerView = findViewById(R.id.player_view)
```

При `resize_mode="fit"` весь кадр помещается в область видео. Вариант `zoom` заполняет область с обрезкой краев. Доступны и другие [режимы масштабирования](api/cloud-video-player-ui/CloudVideoPlayerAspectRatioFrameLayout.md). Для вывода через `TextureView` укажите `surface_type="texture_view"`.


## Настройте полноэкранный режим {#fullscreen}

Чтобы показать кнопку полноэкранного режима, задайте `fullscreenButtonClickListener`. В обработчике измените размеры компонента в приложении. Если режим меняется по кнопке «Назад» или при повороте устройства, обновите `playerView.isFullScreen`.


## Покажите субтитры отдельно {#subtitles}

Готовый интерфейс выводит субтитры сам. Чтобы обращаться к полю `cues` объекта [CueGroup](api/cloud-video-player-api/CueGroup.md) из кода приложения, добавьте в `dependencies` библиотеку Guava. Она нужна для работы с типом `ImmutableList<Cue>`.

```kotlin
implementation("com.google.guava:guava:32.1.2-android")
```

Если приложение выводит видео на своей поверхности, разместите [SubtitleView](api/cloud-video-player-ui/SubtitleView.md) поверх нее и передавайте ему группы из `onCues`. В примере `subtitleView` уже добавлен на экран.

```kotlin
subtitleView.setUserDefaultStyle()
subtitleView.setUserDefaultTextSize()

val subtitles = object : PlayerListener {
    override fun onCues(cueGroup: CueGroup) {
        subtitleView.setCues(cueGroup.cues)
    }
}
player.addPlayerListener(subtitles)
```

Так плеер учитывает настройки субтитров Android. Для своего оформления передайте [CaptionStyleCompat](api/cloud-video-player-ui/CaptionStyleCompat.md) в `setStyle`. Когда экран закроется, вызовите `player.removePlayerListener(subtitles)`.


## Проверьте параметры потока {#debug}

Чтобы увидеть битрейт, разрешение и состояние буфера, добавьте в `dependencies` отладочной сборки модуль диагностики.

```kotlin
debugImplementation("com.yandex.cloud.video.player:cloud-video-player-debug-ui:2.3.0")
```

Для обновления показателей дереву представлений нужен `ViewTreeLifecycleOwner`. Его устанавливает, например, `androidx.activity.ComponentActivity`. В начальном примере используется обычная `Activity`. Если добавляете к нему панель, используйте `ComponentActivity` из AndroidX и подключите модуль `androidx.activity:activity`.

После `setContentView` создайте [CloudPlayerDebugView](api/cloud-video-player-debug-ui/CloudPlayerDebugView.md) и вызовите `debugView.attachToPlayerView(playerView)` в главном потоке. Не добавляйте панель в разметку вручную. Метод сам разместит ее поверх видео. Откройте панель в настройках плеера. При закрытии экрана вызовите `debugView.detachFromPlayerView()`. Оставьте код панели в исходниках отладочной сборки.
