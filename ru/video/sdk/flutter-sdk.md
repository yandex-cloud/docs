---
title: Как добавить видеоплеер {{ video-full-name }} в приложение на Flutter
description: Подключите плагин cloud_video_player, запустите видео из {{ video-name }} на Android и iOS и настройте элементы управления.
alternate:
  - href: ru/video/sdk/flutter-sdk.md
    type: text/markdown
    title: Markdown version
---

# SDK видеоплеера для Flutter

Плагин [cloud_video_player](https://github.com/yandex-cloud/cloud-video-player-flutter-sdk) позволяет воспроизводить видео из {{ video-name }} в приложениях на Flutter для Android и iOS.

Чтобы добавить плеер со встроенными элементами управления, используйте виджет [VideoPlayerSkin](./CloudVideoPlayerFlutterSDK/Skin/VideoPlayerSkin.md). Если хотите оформить кнопки в стиле приложения, [создайте свои элементы управления](#custom-controls) поверх [VideoPlayerSurface](./CloudVideoPlayerFlutterSDK/Surface/VideoPlayerSurface.md).


## Перед началом работы {#before-you-start}

Для плагина `cloud_video_player` версии `0.1.0` нужны [Flutter](https://docs.flutter.dev/install) версии 3.41.0 или выше и Dart версии 3.11.0 или выше.

Создайте или откройте тестовый проект Flutter. В нем вы замените содержимое файла `lib/main.dart`. Проверьте настройки проекта для платформы, на которой будете запускать приложение.


### Android {#android}

Убедитесь, что в настройках Gradle подключен репозиторий Maven Central (`mavenCentral()`). Для плагина требуется `minSdk` не ниже 23. Если для вашей версии Flutter требуется более высокое значение, оставьте его.

В режиме отладки приложение может подключаться к интернету без явного указания разрешения в основном манифесте. Чтобы видео загружалось и в релизной сборке, проверьте файл `android/app/src/main/AndroidManifest.xml`. Если в элементе `<manifest>` нет разрешения `android.permission.INTERNET`, добавьте строку:

```xml
<uses-permission android:name="android.permission.INTERNET" />
```


### iOS {#ios}

В Xcode для **iOS Deployment Target** укажите `15.0` или выше.

Плагин использует [Swift Package Manager](https://docs.flutter.dev/packages-and-plugins/swift-package-manager/for-app-developers). Начиная с Flutter 3.44 он включен по умолчанию. Если вы используете более раннюю версию Flutter или отключали Swift Package Manager для всех проектов, выполните команду:

```bash
flutter config --enable-swift-package-manager
```

Если в файле `pubspec.yaml` в разделе `flutter` → `config` для параметра `enable-swift-package-manager` задано значение `false`, замените его на `true`.


## Подключите плагин {#install}

1. В файле `pubspec.yaml` добавьте плагин в раздел `dependencies`:

   ```yaml
   dependencies:
     cloud_video_player:
       git:
         url: https://github.com/yandex-cloud/cloud-video-player-flutter-sdk.git
         ref: 0.1.0
   ```

1. В корневом каталоге проекта выполните команду:

   ```bash
   flutter pub get
   ```


## Запустите видео {#play-video}

В {{ video-name }} откройте опубликованное видео, выберите формат `link` и [скопируйте прямую ссылку на видео](../operations/video/get-link.md). Ссылка должна начинаться с `https://runtime.video.cloud.yandex.net/player/`.

Для примера подойдет [постоянная или временная ссылка](../concepts/videos.md#access-types). Временная ссылка действует не более 12 часов. Если срок ее действия истек, скопируйте новую ссылку и замените старую в коде.

Замените содержимое файла `lib/main.dart` в тестовом проекте кодом из примера. Подставьте свои значения:

* В `Uri.parse` передайте полную ссылку на видео.
* В параметре `from` задайте идентификатор приложения для [телеметрии](./CloudVideoPlayerFlutterSDK/Models/TelemetryEnvironment.md), например `'weather-app'`.

Приложение показывает плеер после инициализации [контроллера](./CloudVideoPlayerFlutterSDK/Skin/VideoPlayerSkinController.md) и завершения вызова `setSource()`. При закрытии экрана приложение освобождает ресурсы плеера.

```dart
import 'dart:async';

import 'package:cloud_video_player/cloud_video_player.dart';
import 'package:flutter/material.dart';

void main() {
  runApp(const MaterialApp(home: PlayerScreen()));
}

class PlayerScreen extends StatefulWidget {
  const PlayerScreen({super.key});

  @override
  State<PlayerScreen> createState() => _PlayerScreenState();
}

class _PlayerScreenState extends State<PlayerScreen> {
  VideoPlayerSkinController? _player;
  bool _failed = false;

  @override
  void initState() {
    super.initState();
    unawaited(_openVideo());
  }

  Future<void> _openVideo() async {
    final player = VideoPlayerSkinController.environment(
      const TelemetryEnvironment(from: '<идентификатор_приложения>'),
    );

    try {
      await player.initialize();
      if (!mounted) return;

      await player.setSource(
        Uri.parse('<ссылка_на_видео>'),
        const PlaybackConfig(autoplay: true),
      );
      if (!mounted) return;

      setState(() => _player = player);
    } catch (_) {
      if (mounted) setState(() => _failed = true);
    } finally {
      // Освобождаем контроллер при ошибке или закрытии экрана во время загрузки.
      if (_player == null) await player.dispose();
    }
  }

  @override
  void dispose() {
    unawaited(_player?.dispose());
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    final player = _player;
    if (_failed) {
      return const Scaffold(
        body: Center(child: Text('Не удалось открыть видео')),
      );
    }
    return Scaffold(
      body: Center(
        child: player == null
            ? const CircularProgressIndicator()
            : AspectRatio(aspectRatio: 16 / 9, child: buildPlayer(player)),
      ),
    );
  }
}

Widget buildPlayer(VideoPlayerSkinController player) {
  return ValueListenableBuilder<VideoPlayerValue>(
    valueListenable: player,
    child: VideoPlayerSkin(player),
    builder: (context, value, child) {
      if (value.hasError) {
        return const Center(child: Text('Не удалось воспроизвести видео'));
      }
      return child!;
    },
  );
}
```

Блок `catch` обрабатывает исключения при инициализации плеера и вызове `setSource()`. Плеер может сообщить об ошибке загрузки и после завершения вызова. Поэтому `ValueListenableBuilder` отслеживает [состояние плеера](./CloudVideoPlayerFlutterSDK/Models/VideoPlayerValue.md#properties) и выводит сообщение об ошибке, если `hasError` равно `true`.

Запустите приложение на устройстве с Android или iOS:

```bash
flutter run
```

Видео начнет воспроизводиться автоматически. Коснитесь видео, чтобы открыть элементы управления.


## Настройте воспроизведение {#playback}

Второй аргумент метода `setSource` задает [параметры воспроизведения](./CloudVideoPlayerFlutterSDK/Models/PlaybackConfig.md). Например, чтобы запустить видео без звука с отметки 30 секунд, замените `const PlaybackConfig(autoplay: true)` в примере следующим выражением:

```dart
const PlaybackConfig(
  autoplay: true,
  isMuted: true,
  startPosition: Duration(seconds: 30),
)
```

Если пользователь должен сам запустить видео, передайте `const PlaybackConfig()`.


## Добавьте свои элементы управления {#custom-controls}

Виджет `VideoPlayerSurface` выводит видео без встроенных кнопок. Чтобы добавить собственную кнопку воспроизведения и паузы, измените файл `lib/main.dart` из [примера](#play-video):

1. Замените все вхождения `VideoPlayerSkinController` на [VideoPlayerSurfaceController](./CloudVideoPlayerFlutterSDK/Surface/VideoPlayerSurfaceController.md).
1. Замените функцию `buildPlayer` в конце файла кодом из примера ниже.

```dart
Widget buildPlayer(VideoPlayerSurfaceController player) {
  return Stack(
    fit: StackFit.expand,
    children: [
      VideoPlayerSurface(player),
      Center(
        child: ValueListenableBuilder<VideoPlayerValue>(
          valueListenable: player,
          builder: (context, value, child) {
            if (value.hasError) {
              return const Text('Не удалось воспроизвести видео');
            }
            if (value.isBuffering) {
              return const CircularProgressIndicator();
            }
            return IconButton.filled(
              tooltip: value.isPlaying ? 'Пауза' : 'Воспроизвести',
              icon: Icon(value.isPlaying ? Icons.pause : Icons.play_arrow),
              onPressed: value.isPlaying ? player.pause : player.play,
            );
          },
        ),
      ),
    ],
  );
}
```

В центре видео появится кнопка воспроизведения или паузы. Виджет `ValueListenableBuilder` обновляет кнопку при изменении состояния плеера. Из объекта [VideoPlayerValue](./CloudVideoPlayerFlutterSDK/Models/VideoPlayerValue.md) также можно получить текущую позицию `position`, длительность `duration` и описание ошибки `errorDescription`.


## Пример приложения {#example}

На GitHub доступен [пример приложения](https://github.com/yandex-cloud/cloud-video-player-flutter-sdk/tree/0.1.0/example) с плагином версии `0.1.0`.
