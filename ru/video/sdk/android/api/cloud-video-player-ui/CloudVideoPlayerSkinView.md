---
title: CloudVideoPlayerSkinView в SDK видеоплеера для Android
description: Выводит видео, элементы управления, настройки дорожек и сообщения об ошибках.
alternate:
  - href: ru/video/sdk/android/api/cloud-video-player-ui/CloudVideoPlayerSkinView.md
    type: text/markdown
    title: Markdown version
---

# CloudVideoPlayerSkinView

Выводит видео, элементы управления, настройки дорожек и сообщения об ошибках.

Модуль `cloud-video-player-ui`. Полное имя `com.yandex.cloud.video.player.ui.CloudVideoPlayerSkinView`.

```kotlin
class CloudVideoPlayerSkinView(context: Context?, attrs: AttributeSet? = null, defStyleAttr: Int = 0, defStyleRes: Int = 0) : ConstraintLayout
```

Компонент наследует `ConstraintLayout`. Для SDK 2.3.0 [подключите библиотеку `androidx.constraintlayout:constraintlayout`](../../getting-started.md#dependencies) в модуле приложения.

Создайте компонент через `CloudVideoPlayerSkinView(context)` или добавьте его в XML-разметку. Плеер должен [работать в главном потоке](../cloud-video-player-api/PlayerInitConfig.md#properties). В этом же потоке присвойте свойству `player` экземпляр [CloudVideoPlayer](../cloud-video-player-api/CloudVideoPlayer.md).

Когда экран закроется, отсоедините плеер. Сам компонент не вызывает `destroy()`.


## Свойства {#properties}

#|
|| **Свойство** | **Описание** ||
|| `var player: CloudVideoPlayer?` | Текущий плеер. При замене или присваивании `null` компонент снимает подписки с предыдущего плеера ||
|| `var isFullScreen: Boolean` | Показывает, открыт ли плеер на весь экран. Обновляйте свойство, если меняете режим из приложения ||
|| `var fullscreenButtonClickListener: CloudVideoPlayerSkinView.FullscreenButtonClickListener?` | Обработчик кнопки полноэкранного режима. Без него кнопка скрыта ||
|| `var isInPipMode: Boolean` | Установите `true` при переходе в режим «Картинка в картинке», чтобы скрыть элементы управления. При выходе верните `false` ||
|| `var logoDrawable: Drawable?` | Логотип на панели управления. Значение `null` скрывает логотип ||
|| `var fatalErrorVsidClickListener: ((vsid: String) -> Unit)?` | Обработчик нажатия на [идентификатор сессии воспроизведения](../../analytics-and-tracking.md#vsid) при ошибке. Получает строку VSID. По умолчанию нажатие копирует ее в буфер обмена ||
|#


## Методы и обработчики {#methods}

```kotlin
fun interface FullscreenButtonClickListener
fun interface OnPlayerChangeListener
```

```kotlin
fun addOnPlayerChangeListener(onPlayerChangeListener: CloudVideoPlayerSkinView.OnPlayerChangeListener)
fun removeOnPlayerChangeListener(onPlayerChangeListener: CloudVideoPlayerSkinView.OnPlayerChangeListener)
```

#|
|| **Метод** | **Описание** ||
|| `fun onFullscreenButtonClick(isFullScreen: Boolean)` | Пользователь нажал кнопку смены режима. Измените размер или положение компонента в приложении ||
|| `fun onPlayerChangeListener(oldPlayer: CloudVideoPlayer?, newPlayer: CloudVideoPlayer?)` | Метод `OnPlayerChangeListener` сообщает о смене плеера. Он получает предыдущий и новый экземпляры ||
|| `addOnPlayerChangeListener` | Подписывает на смену плеера ||
|| `removeOnPlayerChangeListener` | Отменяет подписку ||
|| `fun setDebugView(debugView: View?)` | Добавляет диагностическую панель поверх видео. Передайте `null`, чтобы убрать ее. О подключении панели читайте в разделе [CloudPlayerDebugView](../cloud-video-player-debug-ui/CloudPlayerDebugView.md) ||
|#


## События Android {#android}

#|
|| **Сигнатура** | **Описание** ||
|| `fun performClick(): Boolean` | Обрабатывает нажатие на компонент ||
|| `fun onConfigurationChanged(newConfig: Configuration?)` | Реагирует на изменение конфигурации экрана ||
|#


#### Полезные ссылки {#see-also}

* [Интерфейс плеера и оформление субтитров](../../player-ui-and-subtitles.md)
* [Справочник SDK для Android](../index.md)
