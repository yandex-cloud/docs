[Документация Yandex Cloud](../../../../../index.md) > [Yandex Cloud Video](../../../../index.md) > Видеоплеер > [SDK](../../../index.md) > Android > [Справочник API](../index.md) > Фоновое воспроизведение и режим «Картинка в картинке» > CloudMedia

# CloudMedia

Определяет дополнительные действия в уведомлении и окне «Картинка в картинке».

Модуль `cloud-video-player-mediasession`. Полное имя `com.yandex.cloud.video.player.mediasession.api.model.CloudMedia`.

```kotlin
class CloudMedia
```

Передайте набор констант типа `Long` в свойство `availableMediaActions` объекта [CloudMediaConfig](CloudMediaConfig.md).

#|
|| **Константа** | **Действие** ||
|| `const val ACTION_REWIND: Long` | Перемотать назад ||
|| `const val ACTION_FAST_FORWARD: Long` | Перемотать вперед ||
|| `const val ACTION_SKIP_TO_PREVIOUS: Long` | Перейти к предыдущему видео. Задайте `skipToPreviousMediaActionIntent` ||
|| `const val ACTION_SKIP_TO_NEXT: Long` | Перейти к следующему видео. Задайте `skipToNextMediaActionIntent` ||
|#

Перемотку выполняет плеер. Логику перехода между видео определяет приложение через `PendingIntent`.


## Константы и типы {#values}

```kotlin
annotation class CloudMediaAction
```


#### Полезные ссылки {#see-also}

* [Фоновое воспроизведение](../../background-playback.md)
* [Справочник SDK для Android](../index.md)