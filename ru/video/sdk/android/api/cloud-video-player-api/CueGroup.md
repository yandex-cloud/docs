---
title: CueGroup в SDK видеоплеера для Android
description: Объединяет субтитры, которые должны отображаться одновременно.
alternate:
  - href: ru/video/sdk/android/api/cloud-video-player-api/CueGroup.md
    type: text/markdown
    title: Markdown version
---

# CueGroup

Объединяет субтитры, которые должны отображаться одновременно.

Модуль `cloud-video-player-api`. Полное имя `com.yandex.cloud.video.player.api.model.text.CueGroup`.

```kotlin
class CueGroup
constructor(cues: List<Cue>, presentationTimeUs: Long)
```

Метод `player.getCurrentCues()` возвращает текущую группу. Для получения новых групп реализуйте `PlayerListener.onCues`. Пустая группа означает, что предыдущие субтитры нужно убрать.

#|
|| **Поле или метод** | **Описание** ||
|| `val cues: ImmutableList<Cue>` | Список элементов [Cue](Cue.md). Передайте его в `SubtitleView.setCues` ||
|| `val presentationTimeUs: Long` | Время показа группы в микросекундах от начала текущего периода воспроизведения ||
|| `val EMPTY_TIME_ZERO: CueGroup` | Пустая группа с нулевым временем показа ||
|| `fun toBundle(): Bundle` | Сохраняет время и текстовые субтитры. Элементы с изображениями пропускаются ||
|| `fun fromBundle(bundle: Bundle): CueGroup` | Восстанавливает группу из сохраненных данных ||
|#


#### Полезные ссылки {#see-also}

* [Интерфейс плеера и оформление субтитров](../../player-ui-and-subtitles.md)
* [Справочник SDK для Android](../index.md)
