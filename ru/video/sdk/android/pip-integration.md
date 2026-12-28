---
title: Режим «Картинка в картинке»
description: Настройте переход видео в небольшое окно поверх других приложений и передайте Android кнопки управления плеером.
alternate:
  - href: ru/video/sdk/android/pip-integration.md
    type: text/markdown
    title: Markdown version
---

# Режим «Картинка в картинке»

Пример рассчитан на телефоны с Android 8.0 (API 26) и выше. В нем используется `MainActivity` из [начала работы](getting-started.md). Изменять размер окна будет Android.


## Подготовьте экран {#manifest}

В `AndroidManifest.xml` добавьте атрибуты `android:supportsPictureInPicture` и `android:configChanges` к существующему объявлению `MainActivity`. Сохраните остальные атрибуты и фильтры запуска.

```xml
<activity
    android:name=".MainActivity"
    android:supportsPictureInPicture="true"
    android:configChanges="screenSize|smallestScreenSize|screenLayout|orientation" />
```

Теперь при перечисленных изменениях конфигурации Android передаст их в текущую `Activity`. Проверьте, как приложение перестраивает интерфейс при повороте устройства.


## Откройте окно {#enter}

Вызовите `enterPip()` по нажатию на кнопку. Проверьте версию Android, поддержку режима на устройстве и состояние плеера. Видимая область видео задает начальные границы для анимации.

```kotlin
private fun enterPip() {
    if (Build.VERSION.SDK_INT < Build.VERSION_CODES.O) return
    if (!packageManager.hasSystemFeature(PackageManager.FEATURE_PICTURE_IN_PICTURE)) return
    if (playerView.player?.getPlayerState() != PlayerState.PLAY) return

    val params = PictureInPictureParams.Builder()
    val bounds = Rect()
    if (playerView.getGlobalVisibleRect(bounds)) {
        params.setSourceRectHint(bounds)
    }
    enterPictureInPictureMode(params.build())
}
```

Для автоматического перехода при сворачивании на Android 8–11 вызовите `enterPip()` из `onUserLeaveHint()`. Начиная с Android 12 для автоматического перехода можно заранее передать `setAutoEnterEnabled(true)` в `PictureInPictureParams.Builder` и обновлять параметры через `setPictureInPictureParams`. Отключайте автоматический переход на паузе. Подробности приведены в [документации Android](https://developer.android.com/develop/ui/views/picture-in-picture?hl=ru).


## Скройте элементы управления {#controls}

Сообщите [CloudVideoPlayerSkinView](api/cloud-video-player-ui/CloudVideoPlayerSkinView.md) об изменении режима. При переходе в маленькое окно компонент скроет панель управления, а при возвращении на экран покажет ее.

```kotlin
override fun onPictureInPictureModeChanged(
    isInPictureInPictureMode: Boolean,
    newConfig: Configuration
) {
    super.onPictureInPictureModeChanged(isInPictureInPictureMode, newConfig)
    playerView.isInPipMode = isInPictureInPictureMode
}
```


## Добавьте кнопки в окно {#actions}

Если вы уже [подключили сервис](background-playback.md#connect), он подготовит список действий по настройкам [CloudMediaConfig](api/cloud-video-player-mediasession/CloudMediaConfig.md). Задайте `maxNumPictureInPictureActions` с учетом ограничения устройства. По умолчанию SDK допускает три кнопки, включая запуск или паузу.

Добавьте следующий метод к слушателю [CloudBackgroundManagerListener](api/cloud-video-player-mediasession/CloudPlayerBackgroundManager.md#listener). Передавайте обновленный список в Android, в том числе пустой список, если действия больше недоступны.

```kotlin
override fun onPictureOnPictureRemoteActionsChanged(action: List<RemoteAction>?) {
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O &&
        packageManager.hasSystemFeature(PackageManager.FEATURE_PICTURE_IN_PICTURE)
    ) {
        val params = PictureInPictureParams.Builder()
            .setActions(action.orEmpty())
            .build()
        setPictureInPictureParams(params)
    }
}
```

Если вы задали и кнопки, и параметры анимации или автоматического перехода, собирайте их в одном объекте `PictureInPictureParams`. Проверьте запуск, паузу и возврат из окна на экран приложения.
