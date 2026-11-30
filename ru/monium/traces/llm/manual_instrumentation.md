---
title: Инструментирование LLM-приложений вручную
description: Руководство по ручной инструментации LLM-приложений атрибутами GenAI для отправки трейсов в {{ traces-name }}.
alternate:
  - href: ru/monium/traces/llm/manual_instrumentation.md
    type: text/markdown
    title: Markdown version
---

# Ручная инструментация LLM-приложений

Ручная инструментация LLM-приложений дает полный контроль над трейсами. Вы можете выбирать, какие операции размечать спанами, какие атрибуты добавлять и как выстраивать иерархию вызовов.

Ручная инструментация полезна в следующих случаях:

- Фреймворк не поддерживается [автоинструментацией](auto_instrumentation.md).
- Нужно добавить бизнес-контекст: ID пользователя, ID сессии, версию промпта, параметры A/B-теста.
- Требуется разметить сложную логику агента: маршрутизацию между LLM, предобработку данных, постобработку ответов.
- Необходимо инструментировать модифицированные инструменты (tools), не покрытые автоинструментацией.

Для ручной инструментации используется [OpenTelemetry SDK](https://opentelemetry.io/docs/languages/) и [семантические конвенции OpenTelemetry для GenAI](https://github.com/open-telemetry/semantic-conventions-genai). В этом разделе приведены примеры разметки для Python.

## Основные соглашения {#conventions}

Следуйте этим соглашениям для корректного отображения трейсов:

1. **Стандарт OpenTelemetry.** Используйте атрибуты из [стандарта OpenTelemetry для GenAI](https://github.com/open-telemetry/semantic-conventions-genai).
2. **Изоляция сервисов.** Каждый LLM-агент должен отправлять спаны с уникальным значением атрибута `service.name`. Это важно для корректной фильтрации данных в системе мониторинга.
3. **Обязательные атрибуты.** Часть атрибутов обязательна для корректной визуализации в интерфейсе — они перечислены в [таблице ниже](#required-attributes).
4. **Доступ к данным.** Если промпты, диалоги или данные вызовов инструментов должны быть доступны не всем пользователям с правами на чтение трейсов, отметьте соответствующие атрибуты как [чувствительные](../operations/sensitive-attributes.md#llm-agents).

## Обязательные атрибуты спанов генерации {#required-attributes}

Чтобы трейсы корректно отображались в специализированном интерфейсе LLM-мониторинга {{ traces-name }}, укажите перечисленные ниже атрибуты. По таблице можно понять, какие данные нужны для отображения каждого элемента интерфейса.

#|
|| **Какие данные** | **Атрибут** | **Тип** | **Комментарий** ||
|| Количество токенов во входных данных | `gen_ai.usage.input_tokens` | int | ||
|| Количество токенов в ответе | `gen_ai.usage.output_tokens` | int | ||
|| Входные сообщения (промпты, история диалога, результаты вызова инструментов) | `gen_ai.input.messages` | JSON array | Формат — подробнее в [разделе «Формат сообщений»](#messages-format) ||
|| Системный промпт | `gen_ai.system_instructions` или элемент с `role == system` в `gen_ai.input.messages` | JSON / string | Системное сообщение отдельно от истории чата. При использовании `gen_ai.input.messages` передавайте в элементе с `role == system` и полем `parts` ||
|| Ответ модели | `gen_ai.output.messages` | JSON array | Формат — подробнее в [разделе «Формат сообщений»](#messages-format) ||
|| Тип операции | `gen_ai.operation.name` | string | Определяет отображение спана. Допустимые значения: `chat`, `text_completion`, `create_agent`, `invoke_agent`, `execute_tool`, `embeddings`, `generate_content` ||
|| Название ответившей модели | `gen_ai.response.model` | string | ||
|| Список доступных инструментов (tools) | `gen_ai.tool.definitions` | JSON array | Сигнатуры тулов для LLM. В интерфейсе отображается блок «Доступные инструменты» ||
|#

Кроме указанных атрибутов в стандарте OpenTelemetry описаны и другие полезные атрибуты для GenAI-спанов, такие как `gen_ai.system`, `gen_ai.request.model`, `gen_ai.tool.definitions` и другие. Полный список с описаниями приведен в [конвенции OpenTelemetry для GenAI](https://github.com/open-telemetry/semantic-conventions-genai).

### Формат сообщений {#messages-format}

Атрибуты `gen_ai.input.messages` и `gen_ai.output.messages` содержат JSON, сериализованный в строку. Не упрощайте структуру до `{role, content}` — используйте поле `parts` с указанием `type`.

**Системный промпт** можно передать двумя способами: элементом с `role == system` внутри `gen_ai.input.messages` (примеры ниже) или отдельным атрибутом `gen_ai.system_instructions` (JSON-массив с объектами `{ "type": "text", "content": "..." }`).

**Входные сообщения** (`gen_ai.input.messages`):

```
[{
    "role": "user",
    "parts": [
      {
        "type": "text",
        "content": "Weather in Paris?"
      }
    ]
  },
  {
    "role": "assistant",
    "parts": [
      {
        "type": "tool_call",
        "id": "call_VSPygqKTWdrhaFErNvMV18Yl",
        "name": "get_weather",
        "arguments": {
          "location": "Paris"
        }
      }
    ]
  },
  {
    "role": "tool",
    "parts": [
      {
        "type": "tool_call_response",
        "id": " call_VSPygqKTWdrhaFErNvMV18Yl",
        "response": "rainy, 57°F"
      }
    ]
  }
]
```
Подробная JSON Schema для входных сообщений доступна в [документации OpenTelemetry](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/model/gen-ai/gen-ai-input-messages.json).

**Выходные сообщения** (`gen_ai.output.messages`):

```json
[
  {
    "role": "assistant",
    "parts": [
      {
        "type": "text",
        "content": "The weather in Paris is currently rainy with a temperature of 57°F."
      }
    ],
    "finish_reason": "stop"
  }
]
ИЛИ
[
  {
    "role": "assistant",
    "parts": [
      {
        "type": "tool_call",
        "id": "call_VSPygqKTWdrhaFErNvMV18Yl",
        "name": "get_weather",
        "arguments": {
          "location": "Paris"
        }
      }
    ],
    "finish_reason": "tool_call"
  }
]
```
Подробная JSON Schema для выходных сообщений доступна в [документации OpenTelemetry](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/model/gen-ai/gen-ai-output-messages.json).

Если модель вызывает инструмент, выходное сообщение должно содержать `parts` с типом `tool_call`:

```json
[
  {
    "role": "assistant",
    "parts": [
      {
        "type": "tool_call",
        "id": "call_abc123",
        "name": "get_weather",
        "arguments": {
          "location": "Paris"
        }
      }
    ],
    "finish_reason": "tool_call"
  }
]
```

Результат выполнения инструмента передается в следующем запросе к модели в `gen_ai.input.messages` с `role == tool`:

```json
[
  {
    "role": "tool",
    "parts": [
      {
        "type": "tool_call_response",
        "id": "call_abc123",
        "response": "rainy, 18°C"
      }
    ]
  }
]
```

{% cut "Пример отображения спана с диалогом с LLM-агентом" %}
       
![image](../../../_assets/monium/llm-span-example.png)
       
{% endcut %}

### Рассуждения модели в спанах {#llm-reasoning-in-spans}

В режиме рассуждений (reasoning) модель строит ответ на основе цепочки рассуждений. Чтобы просматривать эту цепочку отдельно от финального ответа в истории диалога, разметьте ее как часть сообщения с типом `reasoning`. В спане агента эта часть будет выделена меткой ![cpu](../../../_assets/console-icons/cpu.svg) **Размышления**.

#### Формат части сообщения с рассуждениями {#reasoning-part-format}

Чтобы разметить рассуждения, в атрибуте `gen_ai.output.messages` передайте [сообщение](#messages-format) с `role == "assistant"`. В массив `parts` добавьте отдельный элемент:

```json
{
  "type": "reasoning",
  "content": "<текст_рассуждений>"
}
```

Оба поля обязательны:

* `type` — тип части сообщения, всегда `reasoning`.
* `content` — текст рассуждений модели.

В одном сообщении можно передать рассуждения, текст ответа и вызов инструмента отдельными элементами массива `parts`. В интерфейсе все части сообщения отображаются в порядке, в котором они указаны в массиве `parts`.

#### Пример сообщения с рассуждениями {#reasoning-message-example}

Пример значения атрибута `gen_ai.output.messages` с рассуждениями и финальным ответом:

```json
[
  {
    "role": "assistant",
    "parts": [
      {
        "type": "reasoning",
        "content": "**Проверка наличия таблицы**\n\nПроверка показала, что таблица `monthly_sales` отсутствует в схеме `reports` базы данных `analytics`. Перед загрузкой отчета нужно создать таблицу."
      },
      {
        "type": "text",
        "content": "Перед загрузкой отчета создайте таблицу `reports.monthly_sales` в базе данных `analytics`."
      }
    ],
    "finish_reason": "stop"
  }
]
```

### Изображения в спанах {#images}

Изображения из диалога с моделью автоматически отображаются в спане, если они корректно описаны в атрибутах `gen_ai.input.messages` и `gen_ai.output.messages`. Отдельные спаны для изображений не нужны, так как изображения уже входят в историю сообщений.

Изображение описывается в форме объекта, входящего в массив `parts` наряду с текстовыми запросами, ответами модели, вызовами инструментов и их ответами. Изображение может входить в состав как запроса пользователя (`gen_ai.input.messages`), так и ответа модели (`gen_ai.output.messages`).

Структура фрагмента массива `parts` с изображением:

```json
"parts": [
  ...
  {
    "type": "uri",
    "modality": "image",
    "uri": "https://cdn.example.com/some_image.jpg",
    "mime_type": "image/jpeg"
  },
  ...
]
```

Где:

* `type` — для объектов с описанием изображения значение всегда `uri`.
* `modality` — для объектов с описанием изображения значение всегда `image`.
* `uri` — прямая ссылка на изображение со схемой `https://`.
* `mime_type` — [MIME-тип](https://ru.wikipedia.org/wiki/Список_MIME-типов) файла:

    * `image/jpeg`;
    * `image/png`;
    * `image/webp`;
    * `image/gif`;
    * `image/svg+xml`.

{% note info %}

Все четыре параметра являются обязательными.

{% endnote %}

Одно сообщение может содержать несколько частей разных типов, например текст и изображение. В интерфейсе {{ monium-name }} все части отобразятся в спане в той последовательности, в которой они указаны в массиве `parts`. При этом изображения автоматически отображаются внутри спана в виде превью в тот момент, когда соответствующий спан попадает в область видимости на экране. Чтобы открыть полноразмерную версию изображения, нажмите на превью.

Если браузер не отправляет запрос к изображению, проверьте, что атрибут с сообщениями записан в спан, содержит корректный JSON и все четыре обязательных поля изображения. Причину ошибки разметки можно найти в [консоли браузера](#llm-parsing-diagnostics).

#### Требования к ссылке на изображение {#image-link-format}

{{ monium-name }} не проксирует изображения, передаваемые в LLM-трейсах. Браузер пользователя загружает их напрямую из источника, указанного в ссылке. Поэтому URL изображений должны соответствовать следующим требованиям:

* **Схема URL**: допускается только `https://`.

    Ссылки со схемой `http://` браузер заблокирует как `mixed content`. Ссылки на изображения со схемой `data:` и кодированием [Base64]({{ link-base64 }}) не поддерживаются `{{ monium-name }}`.

    {% note tip %}

    Получить ссылку со схемой `https://` вы можете, загрузив изображение в [бакет](*buckets) {{ objstorage-full-name }} или на [ресурс](*cdn_resource) {{ cdn-full-name }}.

    {% endnote %}

* **Доступность из браузера пользователя**: если браузер не имеет доступа к изображению, изображение не отобразится в спане {{ monium-name }}. Например, ссылка на ресурс в интранете не откроется в браузере компьютера, не подключенного к этому интранету.

    [Подписанные URL](*signed_url) будут открываться до тех пор, пока не истечет срок действия подписи.

#### Примеры сообщений с изображениями {#image-containing-examples}

{% list tabs %}

- Изображение в запросе пользователя

  gen_ai.input.messages:

  ```json
  [
    {
      "role": "user",
      "parts": [
        {
          "type": "text",
          "content": "Что изображено на этой картинке?"
        },
        {
          "type": "uri",
          "modality": "image",
          "uri": "https://example.com/photo.jpg",
          "mime_type": "image/jpeg"
        }
      ]
    }
  ]
  ```

  gen_ai.output.messages:

  ```json
  [
    {
      "role": "assistant",
      "parts": [
        {
          "type": "text",
          "content": "На картинке изображен закат над морем с силуэтами яхт."
        }
      ],
      "finish_reason": "stop"
    }
  ]
  ```

- Изображение в ответе агента

  gen_ai.input.messages:

  ```json
  [
    {
      "role": "user",
      "parts": [
        {
          "type": "text",
          "content": "Нарисуй интерфейс идеальной системы Observability"
        }
      ]
    }
  ]
  ```

  gen_ai.output.messages:

  ```json
  [
    {
      "role": "assistant",
      "parts": [
        {
          "type": "uri",
          "modality": "image",
          "uri": "https://cdn.ya.ru/generated/monium.png",
          "mime_type": "image/png"
        }
      ],
      "finish_reason": "stop"
    }
  ]
  ```

{% endlist %}

## Спаны вызова инструментов {#tool-spans}

Для каждого вызова инструмента (tool) создавайте дочерний спан с `gen_ai.operation.name="execute_tool"`. Это позволяет видеть в интерфейсе полную цепочку: запрос → модель решила вызвать tool → tool выполнился → модель получила результат → финальный ответ.

Рекомендуемые атрибуты спана вызова инструмента:

#|
|| **Атрибут** | **Описание** | **Пример** ||
|| `gen_ai.operation.name` | Тип операции. Для спанов инструментов должен быть `execute_tool` | `execute_tool` ||
|| `gen_ai.tool.name` | Имя вызываемого инструмента | `get_weather` ||
|| `gen_ai.tool.description` | Описание функции инструмента | `Get current weather for a city` ||
|| `gen_ai.tool.definitions` | JSON-массив с описанием инструмента в формате JSON Schema (сериализованный в строку) | Пример в коде ||
|| `gen_ai.tool.call.arguments` | Аргументы вызова (сериализованные в строку через `json.dumps()`) | `{"location": "Paris"}` ||
|| `gen_ai.tool.call.result` | Результат выполнения (сериализованный в строку через `json.dumps()`) | `{"temperature": 18, "condition": "cloudy"}` ||
|#

Дополнительные примеры правильной инструментации различных сценариев (вызовы инструментов, стриминг, мультимодальность) приведены в разделе [Examples: LLM Calls](https://github.com/open-telemetry/semantic-conventions-genai/blob/b028dceecdad117461a785c3af35315e7184e813/docs/gen-ai/non-normative/examples-llm-calls.md) документации OpenTelemetry.

{% cut "Пример отображения спана с вызовом инструмента" %}
       
![image](../../../_assets/monium/llm-span-tool-example.png)
       
{% endcut %}


## Пример кода {#example}

Ниже — минимальный рабочий пример ручной инструментации: агент на базе [OpenAI API](https://platform.openai.com/docs/api-reference) с одним инструментом (погода). Цикл вызова модели и инструмента реализован явно, чтобы в коде были видны все атрибуты из [таблицы спанов генерации](#required-attributes) и [таблицы спанов инструментов](#tool-spans).

### Установите зависимости

```bash
pip install opentelemetry-sdk opentelemetry-exporter-otlp-proto-grpc openai
```

### Настройте переменные окружения

Установите переменные для подключения к {{ traces-name }} и ключ OpenAI. Выполняйте команды по одной, подставляя свои значения:

```bash
export OTEL_EXPORTER_OTLP_ENDPOINT="{{ api-host-monium }}:443"
```

{% include [otlp-ipv4-ipv6](../../../_includes/monium/otlp-ipv4-ipv6.md) %}

```bash
export OTEL_EXPORTER_OTLP_HEADERS="Authorization=Api-Key <ваш_API-ключ>,x-monium-project=<имя_проекта>,x-monium-service=my-ai-agent"
```

```bash
export OTEL_SERVICE_NAME="my-ai-agent"
```

```bash
export OPENAI_API_KEY="<ваш_ключ_OpenAI>"
```

Где:
- `<ваш_API-ключ>` — API-ключ сервисного аккаунта с ролью `monium.traces.writer`.
- `<имя_проекта>` — имя проекта в формате `folder__<идентификатор_каталога>`, например `folder__b1g2e3abc4def5ghij6k`.

Подробнее о специальных заголовках {{ monium-name }} в разделе [{#T}](../../collector/otlp-protocol.md#headers).


### Код агента

Сохраните код в файл `agent.py`. В коде по шагам показано, какие атрибуты задавать для спана генерации (диалог) и для спана вызова инструмента.

```python
import json
from openai import OpenAI
from opentelemetry import trace
from opentelemetry.trace import Status, StatusCode
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter

provider = TracerProvider()
provider.add_span_processor(BatchSpanProcessor(OTLPSpanExporter()))
trace.set_tracer_provider(provider)
tracer = trace.get_tracer("my_ai_agent")

TOOL_DEF = {
    "type": "function",
    "name": "get_weather",
    "description": "Get current weather for a city",
    "parameters": {"type": "object", "properties": {"city": {"type": "string"}}, "required": ["city"]},
}


def get_weather(city: str) -> dict:
    return {"temperature": 18, "condition": "cloudy", "city": city}


def to_otel_messages(messages: list) -> list:
    """Формат gen_ai.input.messages / output: parts с type text | tool_call | tool_call_response."""
    out = []
    for m in messages:
        role, content = m["role"], m.get("content") or ""
        if role in ("system", "user"):
            out.append({"role": role, "parts": [{"type": "text", "content": content}]})
        elif role == "assistant":
            parts = [{"type": "text", "content": content}] if content else []
            for tc in m.get("tool_calls", []):
                fn = tc["function"]
                args = json.loads(fn["arguments"]) if isinstance(fn["arguments"], str) else fn["arguments"]
                parts.append({"type": "tool_call", "id": tc["id"], "name": fn["name"], "arguments": args})
            out.append({"role": "assistant", "parts": parts})
        elif role == "tool":
            out.append({"role": "tool", "parts": [{"type": "tool_call_response", "id": m["tool_call_id"], "response": m["content"]}]})
    return out


def run_agent(user_query: str, messages: list | None = None) -> str:
    client = OpenAI()
    model = "gpt-4o-mini"
    tools_spec = [{"type": "function", "function": {"name": "get_weather", "description": TOOL_DEF["description"], "parameters": TOOL_DEF["parameters"]}}]
    if messages is None:
        messages = [
            {"role": "system", "content": "You are a helpful assistant. Use get_weather for weather questions."},
            {"role": "user", "content": user_query},
        ]
    else:
        messages.append({"role": "user", "content": user_query})

    while True:
        with tracer.start_as_current_span("gen_ai.chat") as span:
            span.set_attribute("gen_ai.operation.name", "chat")
            span.set_attribute("gen_ai.system", "openai")
            span.set_attribute("gen_ai.request.model", model)
            span.set_attribute("gen_ai.input.messages", json.dumps(to_otel_messages(messages)))
            span.set_attribute("gen_ai.tool.definitions", json.dumps([TOOL_DEF]))
            try:
                resp = client.chat.completions.create(model=model, messages=messages, tools=tools_spec)
            except Exception as e:
                span.record_exception(e)
                span.set_status(Status(StatusCode.ERROR, str(e)))
                return ""

            msg = resp.choices[0].message
            usage = resp.usage
            span.set_attribute("gen_ai.response.model", resp.model)
            span.set_attribute("gen_ai.usage.input_tokens", usage.prompt_tokens)
            span.set_attribute("gen_ai.usage.output_tokens", usage.completion_tokens)
            out_msg = [{"role": "assistant", "parts": [], "finish_reason": "stop"}]
            if msg.content:
                out_msg[0]["parts"].append({"type": "text", "content": msg.content})
            for tc in msg.tool_calls or []:
                args = json.loads(tc.function.arguments) if isinstance(tc.function.arguments, str) else tc.function.arguments
                out_msg[0]["parts"].append({"type": "tool_call", "id": tc.id, "name": tc.function.name, "arguments": args})
            if out_msg[0]["parts"] and out_msg[0]["parts"][-1].get("type") == "tool_call":
                out_msg[0]["finish_reason"] = "tool_call"
            span.set_attribute("gen_ai.output.messages", json.dumps(out_msg))

            if not msg.tool_calls:
                messages.append({"role": "assistant", "content": msg.content or ""})
                return (msg.content or "").strip()

            # Следующий запрос к API — ответ модели и результаты tool
            messages.append({
                "role": "assistant",
                "content": msg.content or "",
                "tool_calls": [{"id": t.id, "type": "function", "function": {"name": t.function.name, "arguments": t.function.arguments}} for t in msg.tool_calls],
            })
            for tc in msg.tool_calls:
                args = json.loads(tc.function.arguments) if isinstance(tc.function.arguments, str) else tc.function.arguments
                with tracer.start_as_current_span("gen_ai.execute_tool") as tool_span:
                    tool_span.set_attribute("gen_ai.operation.name", "execute_tool")
                    tool_span.set_attribute("gen_ai.tool.name", tc.function.name)
                    tool_span.set_attribute("gen_ai.tool.description", TOOL_DEF["description"])
                    tool_span.set_attribute("gen_ai.tool.definitions", json.dumps([TOOL_DEF]))
                    tool_span.set_attribute("gen_ai.tool.call.arguments", json.dumps(args))
                    try:
                        result = get_weather(args.get("city", ""))
                        tool_span.set_attribute("gen_ai.tool.call.result", json.dumps(result))
                    except Exception as e:
                        tool_span.record_exception(e)
                        tool_span.set_status(Status(StatusCode.ERROR, str(e)))
                        raise
                messages.append({"role": "tool", "tool_call_id": tc.id, "content": json.dumps(result)})


if __name__ == "__main__":
    history = [
        {"role": "system", "content": "You are a helpful assistant. Use get_weather for weather questions."},
    ]
    with tracer.start_as_current_span("agent.demo"):
        print("Ответ:", run_agent("Привет! Кто ты?", history))
        print("Погода:", run_agent("Какая погода в Париже?", history))
```

### Запустите агента

```bash
python agent.py
```

После выполнения в интерфейсе {{ traces-name }} появится один трейс с корневым спаном `agent.demo`: внутри него — спаны генерации (диалог) и при запросе погоды — дочерние спаны вызова инструмента. В атрибуте `gen_ai.input.messages` последнего спана генерации будет вся накопленная история диалога (системный промпт, оба запроса пользователя и ответы модели). Подробнее о работе с интерфейсом — в разделе [{#T}](./traces.md).

## Совместимость с автоинструментацией {#compatibility}

Ручные спаны корректно объединяются с автоматически созданными спанами в рамках одного трейса. Это позволяет комбинировать подходы: использовать автоинструментацию для базового покрытия и добавлять ручные спаны в местах, где нужен дополнительный контекст.

Например, если ваш агент использует OpenAI SDK с автоинструментацией, вы можете создать корневой спан вручную для всей операции агента, а вызовы к LLM будут автоматически размечены дочерними спанами. Это обеспечит полную картину работы агента от запроса пользователя до финального ответа.

## Диагностика ошибок разметки {#llm-parsing-diagnostics}

Если данные LLM-спана отображаются не полностью, причиной могут быть ошибки разметки. Предупреждения о них {{ traces-name }} выводит только в консоль браузера. Это вкладка **Console** в инструментах разработчика браузера для просмотра сообщений и ошибок веб-страницы.

Предупреждения начинаются с `[monium-tracing]` и содержат подсказки по исправлению. Корректно разобранные данные отображаются как обычно. Тексты промптов и результаты инструментов в предупреждения не включаются.

### Как посмотреть предупреждения {#view-parsing-warnings}

Чтобы найти и исправить ошибку разметки:

1. Откройте [LLM-трейс](traces.md).
1. Откройте инструменты разработчика браузера и перейдите на вкладку **Console**. Отфильтруйте сообщения по `[monium-tracing]`.
1. Перезагрузите страницу: атрибуты разбираются при каждой загрузке трейса.
1. Исправьте инструментацию, отправьте новый трейс и проверьте его.

Предупреждения выводятся отдельно для каждого спана на языке интерфейса. В объекте рядом с сообщением указаны ID трейса, ID спана и название атрибута. Путь к ошибке внутри значения атрибута указывается, если его удалось определить.

Пример предупреждения:

```text
[monium-tracing] Не удалось полностью разобрать атрибут спана «gen_ai.input.messages»: Некорректный JSON. Сериализуйте значение атрибута в JSON с двойными кавычками для ключей и строк.
```

### Причины предупреждений {#parsing-warning-reasons}

Исправьте разметку в зависимости от причины предупреждения:

#|
|| **Причина** | **Что исправить** ||
|| Некорректный JSON | Сериализуйте значение атрибута через `json.dumps()` или аналогичную функцию. Используйте двойные кавычки для ключей и строк. `str(messages)` возвращает представление списка Python, а не JSON. ||
|| Ожидается JSON-массив | Передайте элементы в массиве `[]`, даже если элемент один. Например, значение `gen_ai.output.messages` должно быть массивом. ||
|| Некорректные сообщения или роль | Укажите `role`: `system`, `user`, `assistant` или `tool`. Части сообщения передайте в массиве `parts`. ||
|| Некорректная часть сообщения |
Укажите `type` и поля для выбранного типа:

* `text` и `reasoning` — строка `content`, а не `text`;
* `uri` — строки `uri` и `modality`;
* `tool_call_response` — поле `response`.
||
|| Некорректные определения инструментов | Каждый инструмент в `gen_ai.tool.definitions` должен содержать непустое `name` и объект `parameters`. Разместите поля на верхнем уровне, без вложенного `function` из формата OpenAI. ||
|| Инструмент пропущен: нет `name` | Добавьте непустое поле `name` в индексированные атрибуты `llm.request.functions.[i].*` и `gen_ai.tool.[i].*`. ||
|| Вызовы инструментов пропущены: нет `id` | Добавьте непустое поле `id` в индексированные атрибуты `gen_ai.prompt.[i].tool_calls.[j].*` и `gen_ai.completion.[i].tool_calls.[j].*`. ||
|| Некорректный формат LiteLLM | Укажите `role`, а также `content` или `tool_calls`. В `content` передайте строку или массив частей. Для частей `text` используйте поле `text`, для `image_url` — `image_url.url`. В `tool_calls` передайте массив объектов. Каждый вызов должен содержать объект `function` и строку `id` или `function.name`. ||
|#

[*buckets]: Бакет — это часть хранилища {{ objstorage-full-name }}, выделенная для данных пользователя. Подробнее читайте в разделе [{#T}](../../../storage/concepts/bucket.md).

[*cdn_resource]: Ресурс — это основная логическая сущность сервиса {{ cdn-full-name }}, позволяющая настраивать и управлять распространением контента из источников через точки присутствия. Подробнее читайте в разделе [{#T}](../../../cdn/concepts/resource.md).

[*signed_url]: Подписанный URL — это URL, содержащий в своих параметрах данные для авторизации запроса. Подробнее о реализации подписанных ссылок в сервисе {{ objstorage-full-name }} читайте в разделе [{#T}](../../../storage/concepts/pre-signed-urls.md).

[*cors_cdn]: {{ cdn-full-name }} поддерживает кросс-доменные запросы по механизму CORS (cross-origin resource sharing). Подробнее читайте в разделе [{#T}](../../../cdn/concepts/cors.md).

[*cors]: CORS — это стандарт, позволяющий предоставлять веб-страницам доступ к объектам на сторонних интернет-ресурсах. Сторонним считается любой интернет-ресурс, который отличается от текущего схемой, доменом или портом. Подробнее читайте в разделе [{#T}](../../../glossary/cors.md).