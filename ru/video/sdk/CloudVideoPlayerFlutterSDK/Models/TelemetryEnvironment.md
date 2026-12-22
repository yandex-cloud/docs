---
title: TelemetryEnvironment — SDK видеоплеера {{ video-full-name }} для Flutter
description: Настройки отправки телеметрии плеера.
alternate:
  - href: ru/video/sdk/CloudVideoPlayerFlutterSDK/Models/TelemetryEnvironment.md
    type: text/markdown
    title: Markdown version
---

# TelemetryEnvironment

```dart
class TelemetryEnvironment
```

Настройки отправки телеметрии плеера.


## Содержание {#contents}

* [Описание](#discussion)
* [Свойства](#properties)
* [Конструкторы](#constructors)
* [Полезные ссылки](#see-also)


## Описание {#discussion}

При создании контроллера передайте настройки телеметрии в конструктор `environment`. В параметре `from` укажите идентификатор приложения, например `'weather-app'`.

Параметр `from` обязателен на обеих платформах. Плагин версии `0.1.0` передает его значение в настройках телеметрии только на iOS.


## Свойства {#properties}

#|
|| **Имя** | **Тип** | **По умолчанию** | **Описание** ||
|| `from` | `String` | — | Идентификатор приложения. ||
|| `userId` | `String?` | `null` | Идентификатор пользователя. ||
|| `telemetryEndpoint` | [TelemetryEndpoint?](./TelemetryEndpoint.md) | `null` | Настройки эндпоинта. Если параметр не задан, плеер использует эндпоинт по умолчанию. ||
|#


## Конструкторы {#constructors}

```dart
const TelemetryEnvironment({
  required String from,
  String? userId,
  TelemetryEndpoint? telemetryEndpoint,
})
```


#### Полезные ссылки {#see-also}

[TelemetryEndpoint](./TelemetryEndpoint.md)
