[Документация Yandex Cloud](../../../../index.md) > [Yandex Cloud Video](../../../index.md) > Видеоплеер > [SDK](../../index.md) > Flutter > Справочник API > Собственные элементы управления > VideoPlayerSurface

# VideoPlayerSurface

```dart
class VideoPlayerSurface extends StatelessWidget
```

Виджет видеоплеера без встроенных элементов управления.


## Описание {#discussion}

Для управления воспроизведением используйте [VideoPlayerSurfaceController](VideoPlayerSurfaceController.md). Чтобы разместить кнопки поверх видео, добавьте в `Stack` сначала `VideoPlayerSurface`, а затем кнопки.


## Пример {#examples}

В примере `player` — контроллер `VideoPlayerSurfaceController`. Дождитесь завершения вызовов `player.initialize()` и `player.setSource()`, затем передайте контроллер виджету. Кнопка в центре плеера запускает видео.

```dart
Stack(
  fit: StackFit.expand,
  children: [
    VideoPlayerSurface(player),
    Center(
      child: IconButton.filled(
        tooltip: 'Воспроизвести',
        icon: const Icon(Icons.play_arrow),
        onPressed: player.play,
      ),
    ),
  ],
)
```

В [инструкции по настройке элементов управления](../../flutter-sdk.md#custom-controls) показано, как переключать кнопку между воспроизведением и паузой.