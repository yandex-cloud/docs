---
title: DoubleClickListener в SDK видеоплеера для Android
description: Различает одиночное и двойное нажатия на элемент интерфейса.
alternate:
  - href: ru/video/sdk/android/api/cloud-video-player-ui/DoubleClickListener.md
    type: text/markdown
    title: Markdown version
---

# DoubleClickListener

Различает одиночное и двойное нажатия на элемент интерфейса.

Модуль `cloud-video-player-ui`. Полное имя `com.yandex.cloud.video.player.ui.util.DoubleClickListener`.

```kotlin
interface DoubleClickListener
```

#|
|| **Метод** | **Событие** ||
|| `fun onSingleClick(view: View?)` | Пользователь нажал один раз ||
|| `fun onDoubleClick(view: View?)` | Пользователь нажал дважды ||
|#

Параметр `view` указывает на элемент интерфейса, который получил нажатие. Перед обращением к нему проверьте `view` на `null`.


#### Полезные ссылки {#see-also}

* [Интерфейс плеера и оформление субтитров](../../player-ui-and-subtitles.md)
* [Справочник SDK для Android](../index.md)
