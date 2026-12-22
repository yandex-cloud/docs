[Документация Yandex Cloud](../../../../index.md) > [Yandex Cloud Video](../../../index.md) > Видеоплеер > [SDK](../../index.md) > Flutter > Справочник API > Модели > TelemetryEndpoint

# TelemetryEndpoint

```dart
class TelemetryEndpoint
```

Конфигурация HTTP-эндпоинта для отправки телеметрии.


## Содержание {#contents}

* [Описание](#discussion)
* [Свойства](#properties)
* [Конструкторы](#constructors)
* [Полезные ссылки](#see-also)


## Описание {#discussion}

Чтобы отправлять телеметрию на свой эндпоинт, передайте объект `TelemetryEndpoint` в параметре `telemetryEndpoint` конструктора [TelemetryEnvironment](TelemetryEnvironment.md#constructors).

В версии плагина `0.1.0` на Android плеер использует только схему, хост и путь из `uri`. Параметры `method` и `headers` применяются только на iOS.


## Свойства {#properties}

#|
|| **Имя** | **Тип** | **По умолчанию** | **Описание** ||
|| `uri` | `Uri` | — | URL эндпоинта. Обязательный параметр. ||
|| `method` | [HTTPMethod](HTTPMethod.md) | [HTTPMethod.post](HTTPMethod.md#values) | HTTP-метод запроса. ||
|| `headers` | `Map<String, String>` | `const {"Content-Type": "application/json"}` | Заголовки HTTP-запроса. ||
|#


## Конструкторы {#constructors}

```dart
const TelemetryEndpoint({
  required Uri uri,
  HTTPMethod method = HTTPMethod.post,
  Map<String, String> headers = const {"Content-Type": "application/json"},
})
```


#### Полезные ссылки {#see-also}

[HTTPMethod](HTTPMethod.md)