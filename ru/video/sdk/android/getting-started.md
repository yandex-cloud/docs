---
title: Начало работы с SDK видеоплеера для Android
description: Подключите SDK видеоплеера из Maven Central, добавьте плеер в приложение на Kotlin и запустите видео.
alternate:
  - href: ru/video/sdk/android/getting-started.md
    type: text/markdown
    title: Markdown version
---

# Начало работы с SDK видеоплеера для Android

С помощью SDK {{ video-name }} версии `2.3.0` вы добавите в приложение на Android видеоплеер с кнопками управления, шкалой времени и меню выбора качества.


## Подготовьте проект и ссылку на видео {#before-you-start}

1. Откройте проект Android на Kotlin с `minSdk` не ниже `23`. В примере используется `compileSdk 36`.
1. В {{ video-name }} откройте опубликованное видео без защиты DRM. Выберите формат `link` и [скопируйте прямую ссылку на видео](../../operations/video/get-link.md).
1. Убедитесь, что ссылка начинается с `https://runtime.video.cloud.yandex.net/player/video/`.

Для примера подойдет [постоянная или временная ссылка](../../concepts/videos.md#access-types). Временная ссылка действует не более 12 часов.


## Подключите библиотеки {#dependencies}

В `settings.gradle.kts` проверьте, что в списке репозиториев для зависимостей есть Google Maven и Maven Central.

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
    }
}
```

В файле `build.gradle.kts` модуля приложения добавьте зависимости. Для всех модулей SDK укажите одну версию. [Список версий SDK для Android](https://central.sonatype.com/artifact/com.yandex.cloud.video.player/cloud-video-player/versions) доступен в Maven Central.

```kotlin
dependencies {
    implementation("com.yandex.cloud.video.player:cloud-video-player:2.3.0")
    implementation("com.yandex.cloud.video.player:cloud-video-player-ui:2.3.0")
    implementation("androidx.constraintlayout:constraintlayout:2.1.4")
}
```

Модуль `cloud-video-player` подключает API и реализацию плеера. Модуль `cloud-video-player-ui` содержит готовый интерфейс.

Компонент [CloudVideoPlayerSkinView](api/cloud-video-player-ui/CloudVideoPlayerSkinView.md) наследует `ConstraintLayout`. Чтобы скомпилировать пример с SDK 2.3.0, добавьте `androidx.constraintlayout:constraintlayout`, если в приложении еще нет этой зависимости.

Убедитесь, что в `gradle.properties` включена поддержка AndroidX (`android.useAndroidX=true`). Синхронизируйте проект с Gradle. В файле `AndroidManifest.xml` внутри `manifest` перед `application` добавьте разрешение на доступ в интернет.

```xml
<uses-permission android:name="android.permission.INTERNET" />
```


## Добавьте плеер на экран {#player}

Добавьте код из примера в файл `MainActivity.kt`. Сохраните имя пакета своего приложения. В параметре `contentUrl` замените `<прямая_ссылка_на_видео>` на скопированную ссылку со всеми параметрами запроса.

При вызове `setSource` SDK сам получит сведения о видео и выберет поток. Ссылки на файлы `.m3u8` и `.mpd` для этого примера не подходят.

В манифесте укажите `MainActivity` как стартовый экран. В примере для приложения задана тема `Theme.MaterialComponents.DayNight.NoActionBar`.

```kotlin
package example.player

import android.app.Activity
import android.os.Bundle
import com.yandex.cloud.video.player.api.domain.CloudVideoPlayer
import com.yandex.cloud.video.player.api.domain.factory.CloudVideoPlayerFactory
import com.yandex.cloud.video.player.api.model.config.PlaybackConfig
import com.yandex.cloud.video.player.api.model.config.PlayerInitConfig
import com.yandex.cloud.video.player.getInstance
import com.yandex.cloud.video.player.ui.CloudVideoPlayerSkinView

class MainActivity : Activity() {
    private lateinit var playerView: CloudVideoPlayerSkinView
    private lateinit var player: CloudVideoPlayer

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        playerView = CloudVideoPlayerSkinView(this)
        setContentView(playerView)

        player = CloudVideoPlayerFactory.getInstance().createPlayer(
            context = this,
            config = PlayerInitConfig(usePlayerInitThread = false)
        )
        playerView.player = player
        player.setSource(
            PlaybackConfig(contentUrl = "<прямая_ссылка_на_видео>") {
                autoPlay = true
            }
        )
    }

    override fun onStop() {
        player.pause()
        super.onStop()
    }

    override fun onDestroy() {
        playerView.player = null
        player.destroy()
        super.onDestroy()
    }
}
```

Чтобы получить [CloudVideoPlayerFactory](api/cloud-video-player-api/CloudVideoPlayerFactory.md), импортируйте функцию расширения `com.yandex.cloud.video.player.getInstance`.

Компонент `CloudVideoPlayerSkinView` требует, чтобы плеер [работал в главном потоке](api/cloud-video-player-api/PlayerInitConfig.md#properties). Для этого в примере задано `usePlayerInitThread = false`.

Когда экран скрыт, `onStop()` ставит видео на паузу. Чтобы продолжить просмотр после возврата, нажмите кнопку воспроизведения. При уничтожении экрана приложение отключает плеер от `playerView` и вызывает `destroy()`. Если звук должен воспроизводиться и после сворачивания приложения, используйте [фоновое воспроизведение](background-playback.md).


## Проверьте воспроизведение {#check}

Запустите приложение на устройстве или эмуляторе. После загрузки начнется воспроизведение. Поставьте его на паузу и возобновите просмотр.

Чтобы видео запускалось только после нажатия кнопки воспроизведения, в [PlaybackConfig](api/cloud-video-player-api/PlaybackConfig.md) укажите `autoPlay = false`.

Если видео не запускается, убедитесь, что передали полную ссылку. Если срок действия временной ссылки истек, замените ее в коде на новую. Чтобы узнать причину ошибки, [добавьте обработчик](error-handling.md#listen).


#### Полезные ссылки {#see-also}

* [Подпишитесь на события воспроизведения](playback-and-events.md).
* [Выберите качество видео, аудиодорожку и субтитры](track-selection.md).
* [Настройте интерфейс и субтитры](player-ui-and-subtitles.md).
* [Добавьте режим «Картинка в картинке»](pip-integration.md).
* [Настройте отправку телеметрии](analytics-and-tracking.md).
* [Настройте фоновое воспроизведение](background-playback.md).
* [Разберитесь с ошибками воспроизведения](error-handling.md).
* [Справочник API](api/index.md).
