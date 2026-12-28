[Документация Yandex Cloud](../../../../../index.md) > [Yandex Cloud Video](../../../../index.md) > Видеоплеер > [SDK](../../../index.md) > Android > [Справочник API](../index.md) > Создание плеера > DeviceInfoConfig

# DeviceInfoConfig

Позволяет сопоставить сессии воспроизведения на одном устройстве.

Модуль `cloud-video-player-api`. Полное имя `com.yandex.cloud.video.player.api.model.config.DeviceInfoConfig`.

```kotlin
@Serializable
class DeviceInfoConfig
```

Метод `DeviceInfoConfig.serializer()` возвращает `KSerializer<DeviceInfoConfig>` из `kotlinx.serialization`.


## Создание {#create}

```kotlin
fun DeviceInfoConfig(builderAction: DeviceInfoConfig.Builder.() -> Unit = {}): DeviceInfoConfig
```


## Свойства {#properties}

#|
|| **Свойство и тип** | **Описание** ||
|| `val deviceId: String?` | Идентификатор устройства, который задает приложение. По умолчанию `null` ||
|#

Задайте `deviceInfoConfig` в [PlayerInitConfig](PlayerInitConfig.md). Чтобы сгруппировать сессии по пользователю, укажите `clientUserId` в [TrackingConfig](TrackingConfig.md).


## DeviceInfoConfig.Builder {#builder}

```kotlin
class Builder
fun build(): DeviceInfoConfig
fun setDeviceId(deviceId: String?): DeviceInfoConfig.Builder
var deviceId: String?
```


#### Полезные ссылки {#see-also}

* [Телеметрия плеера](../../analytics-and-tracking.md)
* [Создание объектов в Kotlin и Java](../index.md#builders)