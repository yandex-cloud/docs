[Документация Yandex Cloud](../../../../index.md) > [Yandex Cloud Video](../../../index.md) > Видеоплеер > [SDK](../../index.md) > Flutter > Справочник API > Встроенные элементы управления > VideoPlayerSkin

# VideoPlayerSkin

```dart
class VideoPlayerSkin extends StatefulWidget
```

Виджет видеоплеера со встроенными элементами управления.


## Описание {#discussion}

С помощью [VideoPlayerSkinController](VideoPlayerSkinController.md) можно добавить логотип, а на Android — также переключать полноэкранный режим.


## Пример {#examples}

В примере `player` — контроллер `VideoPlayerSkinController`. Дождитесь завершения вызовов `player.initialize()` и `player.setSource()`, затем передайте контроллер виджету. Если создать виджет до инициализации контроллера, плеер может не отобразиться.

```dart
AspectRatio(
  aspectRatio: 16 / 9,
  child: VideoPlayerSkin(player),
)
```

В [полном примере](../../flutter-sdk.md#play-video) приложение показывает индикатор загрузки, пока готовится плеер, и освобождает его ресурсы при закрытии экрана.