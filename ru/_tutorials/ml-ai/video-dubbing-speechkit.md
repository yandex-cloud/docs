# Озвучка видео по субтитрам с помощью {{ speechkit-full-name }}


С помощью [API v3]({{ link-docs-ai }}speechkit/tts/api/tts-v3-rest) {{ speechkit-name }} можно озвучить видео по готовым субтитрам: например, добавить русскую звуковую дорожку к обучающему видео на другом языке, для которого есть перевод субтитров на русский. В этом руководстве скрипт на Python читает файл субтитров в формате SRT, синтезирует речь для каждой фразы, расставляет фразы по времени субтитров и добавляет получившуюся дорожку в видео с помощью [FFmpeg](https://ffmpeg.org). Видео и оригинальная звуковая дорожка при этом не перекодируются.

Чтобы озвучить видео:

1. [Подготовьте облако к работе](#before-you-begin).
1. [Создайте сервисный аккаунт и API-ключ](#create-sa).
1. [Подготовьте скрипт](#prepare-script).
1. [Оцените стоимость озвучки](#estimate).
1. [Озвучьте видео](#dub).
1. [Проверьте результат](#check-out).

Если созданные ресурсы вам больше не нужны, [удалите их](#clear-out).


## Перед началом работы {#before-you-begin}

{% include [before-you-begin](../_tutorials_includes/before-you-begin.md) %}

Также вам понадобятся:

* [Python](https://www.python.org/downloads/) версии 3.9 или выше. Скрипт использует только стандартную библиотеку.
* [FFmpeg](https://ffmpeg.org/download.html), доступный в переменной окружения `PATH`.
* Видеофайл и файл субтитров к нему на русском языке в формате SRT.


### Необходимые платные ресурсы {#paid-resources}

В стоимость озвучки входит плата за запросы на синтез речи в {{ speechkit-name }} ([тарифы {{ speechkit-name }}]({{ link-docs-ai }}speechkit/pricing)).

В API v3 тарифицируется каждый запрос на синтез. Запрос длиной до 250 символов — одна единица тарификации, длиннее — по единице за каждые начатые 250 символов. Поэтому стоимость зависит от того, как текст разбит на запросы: если отправлять каждую реплику субтитров отдельным запросом, короткие реплики по 50–100 символов оплачиваются как полные 250 символов. Скрипт из этого руководства склеивает реплики в фразы до конца предложения, но не длиннее 250 символов, и сохраняет синтезированные фразы в кэш, чтобы повторный запуск не оплачивать заново.

Запросы, завершившиеся внутренней ошибкой сервера, не тарифицируются.


## Создайте сервисный аккаунт и API-ключ {#create-sa}

1. [Создайте](../../iam/operations/sa/create.md) сервисный аккаунт с именем `dubbing-sa`.
1. [Назначьте](../../iam/operations/sa/assign-role-for-sa.md) сервисному аккаунту [роль]({{ link-docs-ai }}ai-studio/security/#ai-speechkit-tts-user) `ai.speechkit-tts.user` на каталог, в котором он создан.
1. [Создайте](../../iam/operations/authentication/manage-api-keys.md#create-api-key) API-ключ для сервисного аккаунта с областью действия `yc.ai.speechkitTts.execute`.
1. Сохраните секретный ключ в переменную окружения `API_KEY`:

   {% list tabs group=operating_system %}

   - Linux/macOS {#linux-macos}

     ```bash
     export API_KEY=<секретный_ключ>
     ```

   - Windows (PowerShell) {#windows}

     ```powershell
     $env:API_KEY = "<секретный_ключ>"
     ```

   {% endlist %}


## Подготовьте скрипт {#prepare-script}

Создайте файл `dub.py` и добавьте в него код:

```python
"""Озвучка видео по русским субтитрам с помощью SpeechKit API v3.

Запуск:
  python dub.py <видео> <субтитры.srt> <результат.mkv> [--estimate]
"""
import array
import base64
import hashlib
import json
import math
import os
import re
import subprocess
import sys
import time
import urllib.error
import urllib.request
import wave
from pathlib import Path

API_URL = "https://tts.api.cloud.yandex.net/tts/v3/utteranceSynthesis"
MODEL = "livetts"       # модель синтеза
VOICE = "sergey"        # голос модели livetts
ROLE = "support"        # амплуа голоса
PRICE = 0.25            # цена запроса для модели livetts, ₽
RATE = 48000            # частота дискретизации, Гц
MAX_CHARS = 250         # размер одной единицы тарификации, символов
GAP = 0.15              # минимальная пауза между фразами, с
SILENCE = 328           # порог тишины, примерно −40 дБ
CACHE = Path("tts-cache")

STAMP = re.compile(r"(\d+):(\d+):(\d+)[,.](\d+)\s*-->\s*(\d+):(\d+):(\d+)[,.](\d+)")
SENTENCE_END = re.compile(r"[.!?…][»\")]*$")


def to_seconds(h, m, s, ms):
    return int(h) * 3600 + int(m) * 60 + int(s) + int(ms) / 1000


def read_srt(path):
    """Возвращает список реплик: (начало, конец, текст)."""
    cues = []
    text = Path(path).read_text(encoding="utf-8-sig").strip()
    for block in re.split(r"\n\s*\n", text):
        lines = block.splitlines()
        for i, line in enumerate(lines):
            match = STAMP.search(line)
            if match:
                words = " ".join(lines[i + 1:]).strip()
                if words:
                    times = match.groups()
                    cues.append((to_seconds(*times[:4]), to_seconds(*times[4:]), words))
                break
    return cues


def group_cues(cues):
    """Склеивает реплики до конца предложения, но не длиннее MAX_CHARS символов."""
    groups, current = [], []
    for cue in cues:
        joined = " ".join(c[2] for c in current + [cue])
        if current and len(joined) > MAX_CHARS:
            groups.append(current)
            current = []
        current.append(cue)
        if SENTENCE_END.search(cue[2]):
            groups.append(current)
            current = []
    if current:
        groups.append(current)
    return [(g[0][0], g[-1][1], " ".join(c[2] for c in g)) for g in groups]


def billing_units(text):
    return max(1, math.ceil(len(text) / MAX_CHARS))


def request_body(text):
    return {
        "text": text,
        "model": MODEL,
        "hints": [{"voice": VOICE}, {"role": ROLE}],
        "outputAudioSpec": {"rawAudio": {"audioEncoding": "LINEAR16_PCM", "sampleRateHertz": str(RATE)}},
        "loudnessNormalizationType": "LUFS",
        "unsafeMode": True,
    }


def call_api(body, api_key):
    """Отправляет запрос и собирает аудио из потокового ответа."""
    request = urllib.request.Request(
        API_URL,
        data=json.dumps(body).encode(),
        headers={"Authorization": f"Api-Key {api_key}", "Content-Type": "application/json"},
    )
    for delay in (2, 5, 15, None):
        try:
            with urllib.request.urlopen(request, timeout=120) as response:
                payload = response.read().decode()
            break
        except urllib.error.HTTPError as error:
            if delay is None or not (error.code == 429 or error.code >= 500):
                raise
            time.sleep(delay)
    audio = bytearray()
    for line in payload.splitlines():
        if line.strip():
            chunk = json.loads(line).get("result", {}).get("audioChunk")
            if chunk:
                audio += base64.b64decode(chunk["data"])
    return bytes(audio)


def synthesize(text, api_key):
    """Возвращает PCM фразы. Оплаченные фразы берутся из кэша."""
    body = request_body(text)
    digest = hashlib.sha256(json.dumps(body, sort_keys=True, ensure_ascii=False).encode()).hexdigest()
    cached = CACHE / f"{digest}.pcm"
    if cached.exists():
        return cached.read_bytes()
    audio = call_api(body, api_key)
    CACHE.mkdir(exist_ok=True)
    cached.write_bytes(audio)
    return audio


def trim_silence(pcm):
    """Убирает тишину в начале и в конце фразы."""
    samples = array.array("h")
    samples.frombytes(pcm)
    loud = [i for i, value in enumerate(samples) if abs(value) > SILENCE]
    if not loud:
        return samples
    return samples[loud[0]:loud[-1] + 1]


def build_track(groups, phrases, wav_path):
    """Ставит каждую фразу на время её субтитров и пишет WAV."""
    track = array.array("h")
    for (start, _, text), samples in zip(groups, phrases):
        begin = start if not track else max(start, len(track) / RATE + GAP)
        if begin - start > 1:
            print(f"Фраза отстаёт на {begin - start:.1f} с: {text[:60]}")
        offset = round(begin * RATE)
        track.extend(array.array("h", bytes(2 * (offset - len(track)))))
        track.extend(samples)
    with wave.open(str(wav_path), "wb") as out:
        out.setnchannels(1)
        out.setsampwidth(2)
        out.setframerate(RATE)
        out.writeframes(track.tobytes())


def mux(video, wav_path, result):
    """Добавляет русскую дорожку первой, оригинальную оставляет второй."""
    subprocess.run([
        "ffmpeg", "-v", "error", "-y", "-i", str(video), "-i", str(wav_path),
        "-map", "0:v", "-map", "1:a", "-map", "0:a?",
        "-c", "copy", "-c:a:0", "aac", "-b:a:0", "128k",
        "-metadata:s:a:0", "language=rus", "-disposition:a", "0", "-disposition:a:0", "default",
        str(result),
    ], check=True)


def main():
    sys.stdout.reconfigure(encoding="utf-8")
    args = [a for a in sys.argv[1:] if a != "--estimate"]
    if len(args) != 3:
        sys.exit(__doc__)
    video, srt, result = args
    groups = group_cues(read_srt(srt))
    units = sum(billing_units(text) for _, _, text in groups)
    print(f"Фраз: {len(groups)}, единиц тарификации: {units}, стоимость: {units * PRICE:.2f} ₽")
    if "--estimate" in sys.argv:
        return
    api_key = os.environ["API_KEY"]
    phrases = []
    for number, (_, _, text) in enumerate(groups, 1):
        print(f"Синтез {number}/{len(groups)}")
        phrases.append(trim_silence(synthesize(text, api_key)))
    wav_path = Path(result).with_suffix(".ru.wav")
    build_track(groups, phrases, wav_path)
    mux(video, wav_path, result)
    print(f"Готово: {result}")


if __name__ == "__main__":
    main()
```

Где:

* `MODEL`, `VOICE`, `ROLE` — [модель синтеза]({{ link-docs-ai }}speechkit/tts/models), [голос и амплуа]({{ link-docs-ai }}speechkit/tts/voices). В примере используется модель `livetts`, которая воспроизводит естественный темп и интонации речи. Модель `general` дешевле, но работает с другим набором голосов: при смене модели выберите совместимый голос и измените цену запроса в константе `PRICE`.
* `PRICE` — цена одного запроса для выбранной модели. Используется только для оценки стоимости.
* `MAX_CHARS` — наибольшая длина фразы. Значение 250 совпадает с размером единицы тарификации.
* `GAP` — минимальная пауза между фразами в секундах.
* `CACHE` — каталог, в который сохраняются синтезированные фразы.

Как работает скрипт:

1. Функция `read_srt` читает реплики из файла субтитров, а `group_cues` склеивает соседние реплики в фразы: фраза заканчивается на конце предложения или раньше, если следующая реплика сделает ее длиннее 250 символов.
1. Функция `synthesize` отправляет фразу в метод [UtteranceSynthesis]({{ link-docs-ai }}speechkit/tts-v3/api-ref/Synthesizer/utteranceSynthesis) и получает аудио в формате LPCM 16 бит с частотой 48 кГц. Ответ приходит потоком: каждая строка содержит JSON с фрагментом аудио в кодировке Base64. Параметр `unsafeMode` разрешает синтез фраз длиннее 250 символов, если такая реплика встретится в субтитрах. Громкость всех фраз выравнивается по стандарту EBU R 128 (`"loudnessNormalizationType": "LUFS"`). При ответах с кодами `429` и `5xx` запрос повторяется с паузой.
1. Синтезированная фраза сохраняется в каталог `tts-cache` под именем, вычисленным из текста и параметров запроса. Если фраза уже есть в кэше, повторный запрос не отправляется.
1. Функция `trim_silence` убирает тишину в начале и в конце фразы, а `build_track` ставит каждую фразу на время начала ее субтитров. Если предыдущая фраза еще звучит, следующая начинается после нее с паузой `GAP`, а скрипт предупреждает об отставании больше секунды.
1. Функция `mux` с помощью FFmpeg собирает файл MKV: видео и оригинальная дорожка копируются без перекодирования, русская дорожка кодируется в AAC и становится дорожкой по умолчанию.


## Оцените стоимость озвучки {#estimate}

Запустите скрипт с флагом `--estimate`. В этом режиме запросы к API не отправляются:

```bash
python dub.py lesson.mp4 lesson.ru.srt lesson.dubbed.mkv --estimate
```

Результат:

```text
Фраз: 96, единиц тарификации: 96, стоимость: 24.00 ₽
```

Число единиц тарификации обычно совпадает с числом фраз: каждая фраза короче 250 символов, кроме отдельных реплик, которые длиннее сами по себе.


## Озвучьте видео {#dub}

Запустите скрипт без флага `--estimate`:

```bash
python dub.py lesson.mp4 lesson.ru.srt lesson.dubbed.mkv
```

Результат:

```text
Фраз: 96, единиц тарификации: 96, стоимость: 24.00 ₽
Синтез 1/96
...
Синтез 96/96
Готово: lesson.dubbed.mkv
```

Если скрипт прервался, запустите его снова: уже синтезированные фразы будут взяты из каталога `tts-cache` и не будут оплачены повторно.


## Проверьте результат {#check-out}

1. Откройте файл `lesson.dubbed.mkv` в видеоплеере, который поддерживает выбор звуковой дорожки, например в [VLC](https://www.videolan.org/vlc/). По умолчанию воспроизводится русская дорожка, оригинальную можно выбрать в меню звуковых дорожек.
1. Если скрипт предупредил об отставании фраз, сократите текст субтитров в этих местах или увеличьте длительность реплик и запустите скрипт снова. Оплачены будут только измененные фразы.

Отдельная звуковая дорожка сохраняется рядом с результатом в файле `lesson.dubbed.ru.wav`.


## Как удалить созданные ресурсы {#clear-out}

Синтез речи тарифицируется только за отправленные запросы, поэтому созданные ресурсы не требуют оплаты. Если они вам больше не нужны:

* [Удалите API-ключ](../../iam/operations/authentication/manage-api-keys.md#delete-api-key).
* [Удалите сервисный аккаунт](../../iam/operations/sa/delete.md).


#### Полезные ссылки {#see-also}

* [Синтез речи в API v3 REST]({{ link-docs-ai }}speechkit/tts/api/tts-v3-rest)
* [Модели синтеза речи]({{ link-docs-ai }}speechkit/tts/models)
* [Список голосов]({{ link-docs-ai }}speechkit/tts/voices)
* [Правила тарификации {{ speechkit-name }}]({{ link-docs-ai }}speechkit/pricing)
