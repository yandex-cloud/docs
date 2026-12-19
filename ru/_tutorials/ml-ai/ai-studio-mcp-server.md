# MCP-сервер для {{ ai-studio-full-name }} на Python

В этом руководстве вы напишете локальный [MCP-сервер](../../glossary/mcp.md) на Python и подключите его к MCP-клиенту, например к VS Code. Сервер предоставляет AI-агенту инструменты на основе моделей {{ ai-studio-full-name }}:

* `yandexgpt_generate` — генерация текста моделью {{ yagpt-name }};
* `yandex_embed` и `yandex_rank` — [эмбеддинги]({{ link-docs-ai }}ai-studio/concepts/embeddings) и ранжирование документов;
* `yandexart_generate` — генерация изображений моделью YandexART.

Чтобы настроить сервер:

1. [Создайте сервисный аккаунт и API-ключ](#create-sa).
1. [Подготовьте окружение Python](#prepare-env).
1. [Напишите MCP-сервер](#write-server).
1. [Подключите сервер к VS Code](#connect-vscode).
1. [Проверьте работу](#check).
1. [Устраните возможные ошибки](#troubleshooting).

## Перед началом работы {#before-you-begin}

{% include [before-you-begin](../_tutorials_includes/before-you-begin.md) %}

Для работы понадобится утилита командной строки `yc`, настроенная на ваш каталог. Проверить настройки можно командой `yc config list`.

## Необходимые платные ресурсы {#paid-resources}

В стоимость решения входит плата за генерацию текста, создание эмбеддингов и генерацию изображений в {{ ai-studio-full-name }}. Тарифы приведены в [правилах тарификации {{ ai-studio-full-name }}]({{ link-docs-ai }}ai-studio/pricing).

Во время проверки сервер выполняет несколько запросов к моделям: один вызов `yandexgpt_generate` расходует десятки токенов, вызов `yandexart_generate` генерирует одно изображение.

## Создайте сервисный аккаунт и API-ключ {#create-sa}

1. Создайте [сервисный аккаунт](../../iam/concepts/users/service-accounts.md):

    ```bash
    yc iam service-account create --name ai-mcp-server
    ```

1. Назначьте сервисному аккаунту роли на каталог. Выполните команду для каждой роли:

    ```bash
    yc resource-manager folder add-access-binding <идентификатор_каталога> \
      --role ai.languageModels.user \
      --service-account-name ai-mcp-server
    ```

    Нужные роли:

    * `ai.languageModels.user` — доступ к моделям YandexGPT;
    * `ai.embeddings.user` — доступ к эмбеддингам;
    * `ai.imageGeneration.user` — доступ к генерации изображений YandexART.

1. Создайте API-ключ сервисного аккаунта:

    ```bash
    yc iam api-key create --service-account-name ai-mcp-server
    ```

    Скопируйте значение поля `secret` — оно показывается один раз.

{% note warning %}

API-ключ должен принадлежать сервисному аккаунту из того же каталога, идентификатор которого вы укажете в `YC_FOLDER_ID`. Иначе запросы завершатся ошибкой `INVALID_ARGUMENT: Specified folder ID ... does not match with service account folder ID ...`.

{% endnote %}

## Подготовьте окружение Python {#prepare-env}

1. Создайте виртуальное окружение и активируйте его:

    ```bash
    python -m venv .venv
    source .venv/bin/activate
    ```

    В Windows окружение активируется командой `.venv\Scripts\activate`.

1. Установите зависимости:

    ```bash
    pip install mcp yandex-ai-studio-sdk python-dotenv
    ```

    Пакет `yandex-ai-studio-sdk` — актуальный SDK для {{ ai-studio-full-name }}. Пакет `yandex-cloud-ml-sdk` устарел, используйте его только в старых проектах.

1. Создайте в папке проекта файл `.env`:

    ```text
    YC_FOLDER_ID=b1g...
    YC_API_KEY=AQVN...
    ```

    Где `YC_FOLDER_ID` — идентификатор каталога, а `YC_API_KEY` — сохранённый секрет API-ключа.

## Напишите MCP-сервер {#write-server}

Создайте файл `server.py`:

```python
from __future__ import annotations

import base64
import functools
import json
import math
from pathlib import Path

from dotenv import load_dotenv
from mcp.types import ImageContent, TextContent

try:  # mcp >= 2.0
    from mcp.server.mcpserver import MCPServer as _Server
except ImportError:  # mcp 1.x
    from mcp.server.fastmcp import FastMCP as _Server

load_dotenv()
mcp = _Server("yandex-ai-studio")


def _client():
    from yandex_ai_studio_sdk import AIStudio

    return AIStudio()  # берёт YC_FOLDER_ID и YC_API_KEY из переменных окружения


def guarded(fn):
    """Возвращает ошибки инструмента как JSON, а не общее «Error executing tool»."""

    @functools.wraps(fn)
    def wrapper(*args, **kwargs):
        try:
            return fn(*args, **kwargs)
        except Exception as exc:
            return json.dumps({"error": str(exc)}, ensure_ascii=False)

    return wrapper


@mcp.tool()
@guarded
def yandexgpt_generate(
    prompt: str,
    system_prompt: str | None = None,
    model: str = "yandexgpt-lite",
    temperature: float = 0.3,
    max_tokens: int = 2000,
) -> str:
    """Сгенерировать текст моделью YandexGPT."""
    messages = []
    if system_prompt:
        messages.append({"role": "system", "text": system_prompt})
    messages.append({"role": "user", "text": prompt})

    result = (
        _client()
        .models.completions(model)
        .configure(temperature=temperature, max_tokens=max_tokens)
        .run(messages)
    )
    return json.dumps(
        {
            "text": result[0].text,
            "usage": {
                "input_tokens": result.usage.input_text_tokens,
                "output_tokens": result.usage.completion_tokens,
            },
        },
        ensure_ascii=False,
        indent=2,
    )


@mcp.tool()
@guarded
def yandex_embed(text: str, kind: str = "doc") -> str:
    """Получить эмбеддинг текста: kind — doc или query."""
    result = _client().models.text_embeddings(kind).run(text)
    return json.dumps({"dimensions": len(result.embedding), "embedding": list(result.embedding)})


@mcp.tool()
@guarded
def yandex_rank(query: str, documents: list[str], top_k: int = 3) -> str:
    """Отранжировать документы по смысловой близости к запросу."""
    sdk = _client()
    query_vector = list(sdk.models.text_embeddings("query").run(query).embedding)
    doc_model = sdk.models.text_embeddings("doc")

    scored = []
    for index, document in enumerate(documents):
        vector = list(doc_model.run(document).embedding)
        dot = sum(a * b for a, b in zip(query_vector, vector))
        norm = math.sqrt(sum(a * a for a in query_vector)) * math.sqrt(sum(b * b for b in vector))
        scored.append({"score": round(dot / norm if norm else 0.0, 4), "index": index, "document": document})

    scored.sort(key=lambda item: item["score"], reverse=True)
    return json.dumps(scored[: max(1, top_k)], ensure_ascii=False, indent=2)


@mcp.tool()
@guarded
def yandexart_generate(prompt: str, aspect_ratio: str = "1:1") -> list[TextContent | ImageContent]:
    """Сгенерировать изображение моделью YandexART и вернуть его клиенту."""
    ratios = {"1:1": (1, 1), "3:4": (3, 4), "4:3": (4, 3), "9:16": (9, 16), "16:9": (16, 9)}
    width_ratio, height_ratio = ratios[aspect_ratio]

    model = _client().models.image_generation("yandex-art").configure(
        width_ratio=width_ratio, height_ratio=height_ratio
    )
    result = model.run_deferred(prompt).wait(timeout=300)

    output_dir = Path("output")
    output_dir.mkdir(exist_ok=True)
    path = output_dir / "image.jpg"
    path.write_bytes(result.image_bytes)

    return [
        TextContent(type="text", text=json.dumps({"saved_to": str(path)})),
        ImageContent(
            type="image",
            data=base64.b64encode(result.image_bytes).decode("ascii"),
            mimeType="image/jpeg",
        ),
    ]


if __name__ == "__main__":
    mcp.run()
```

Клиент SDK создаётся при первом вызове инструмента и читает `YC_FOLDER_ID` и `YC_API_KEY` из окружения. Декоратор `@mcp.tool()` регистрирует функцию как инструмент MCP, а обёртка `guarded` возвращает ошибки в виде JSON с полем `error` — так агенту видна причина сбоя.

## Подключите сервер к VS Code {#connect-vscode}

1. Создайте в корне проекта файл `.vscode/mcp.json`:

    ```json
    {
      "servers": {
        "yandex-ai-studio": {
          "type": "stdio",
          "command": "C:\\Projects\\ai-mcp-server\\.venv\\Scripts\\python.exe",
          "args": ["C:\\Projects\\ai-mcp-server\\server.py"]
        }
      }
    }
    ```

    В `command` укажите путь к интерпретатору Python из виртуального окружения, в `args` — путь к файлу `server.py`.

1. Откройте командную строку: `Ctrl+Shift+P` → **MCP: List Servers** → `yandex-ai-studio` → **Start** (или **Restart**, если сервер уже запущен).

1. В настройках VS Code включите `chat.agentHost.byokModels.enabled`, чтобы модели и инструменты были доступны и в агентных сессиях.

Для других MCP-клиентов используйте тот же запуск через `stdio` в разделе `mcpServers`:

```json
{
  "mcpServers": {
    "yandex-ai-studio": {
      "command": "/path/to/project/.venv/bin/python",
      "args": ["/path/to/project/server.py"]
    }
  }
}
```

## Проверьте работу {#check}

Откройте чат AI-агента и попросите его выполнить запрос, например: «Придумай три названия для сервиса доставки кофе». Агент вызовет инструмент `yandexgpt_generate` и вернёт ответ вида:

```json
{
  "text": "1. ...\n2. ...\n3. ...",
  "usage": {
    "input_tokens": 25,
    "output_tokens": 117
  }
}
```

Чтобы проверить ранжирование, попросите агента вызвать `yandex_rank` с запросом и списком документов. Чтобы проверить генерацию изображения — вызовите `yandexart_generate`: инструмент вернёт изображение и JSON с путём к сохранённому файлу `output/image.jpg`.

## Устраните возможные ошибки {#troubleshooting}

* `INVALID_ARGUMENT: Specified folder ID ... does not match with service account folder ID ...` — значение `YC_FOLDER_ID` не совпадает с каталогом сервисного аккаунта, которому принадлежит API-ключ. Укажите каталог из текста ошибки.
* `PERMISSION_DENIED: Access to model art://yandex-art/latest denied` — у сервисного аккаунта нет роли `ai.imageGeneration.user` на каталог. Назначьте роль и повторите запрос.
* `UNAUTHENTICATED` или `401` — проверьте значение `YC_API_KEY` и что ключ не удалён.
* Инструмент вернул JSON с полем `error` — текст ошибки содержит причину сбоя со стороны API.

## Удалите созданные ресурсы {#clear-out}

Если созданные ресурсы больше не нужны, удалите API-ключ и сервисный аккаунт:

```bash
yc iam api-key delete <идентификатор_API-ключа>
yc iam service-account delete ai-mcp-server
```
