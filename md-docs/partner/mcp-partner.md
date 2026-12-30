[Документация Yandex Cloud](../index.md) > [Партнерская программа B2B Tech](index.md) > Партнерский портал > MCP-сервер Партнерского портала

# MCP-сервер Партнерского портала

[Model Context Protocol](../glossary/mcp.md) (MCP) — открытый стандарт, который позволяет AI-ассистентам подключаться к внешним системам и вызывать их инструменты. MCP-сервер Партнерского портала предоставляет AI-ассистенту доступ к данным партнера.

С помощью MCP-сервера можно получать данные:

* аккаунтов и сабаккаунтов;
* активностей и сделок;
* заказов и документов;
* баланса и транзакций комаркетинга;
* потребления услуг;
* организаций и подписок Яндекс 360.

Инструменты MCP-сервера выполняют только операции чтения. Доступные данные определяются правами учетной записи, от имени которой получен IAM-токен.

Подключение через `npm`-клиент не поддерживается.

## Подключение {#connection}

### Предварительные требования {#prerequisites}

Чтобы подключить MCP-сервер Партнерского портала, потребуются:

* AI-ассистент с поддержкой MCP и транспорта Streamable HTTP;
* учетная запись с доступом к нужным данным партнера;
* [IAM-токен](../iam/concepts/authorization/iam-token.md) этой учетной записи;
* идентификатор мастер-аккаунта партнера — `masterBAId`.

### Получение IAM-токена {#iam-token}

Для подключения через Streamable HTTP используйте [IAM-токен](../iam/concepts/authorization/iam-token.md), который можно получить с помощью Yandex Cloud CLI:

```bash
yc iam create-token
```

{% note info %}

IAM-токен действует не более 12 часов. После истечения срока действия получите новый токен и замените его в конфигурации MCP-клиента.

{% endnote %}

### Streamable HTTP {#streamable-http}

Укажите URL MCP-сервера Партнерского портала и передайте IAM-токен в заголовке запроса:

* **URL:** `https://partners.api.cloud.yandex.net/mcp`.
* **Транспорт:** Streamable HTTP.
* **Аутентификация:** заголовок `Authorization` со значением `Bearer <IAM-токен>`.

Пример конфигурации:

```json
{
  "mcpServers": {
    "yc-partners-api": {
      "type": "streamableHttp",
      "url": "https://partners.api.cloud.yandex.net/mcp",
      "headers": {
        "Authorization": "Bearer <IAM-токен>"
      }
    }
  }
}
```

Замените `<IAM-токен>` токеном своей учетной записи. `yc-partners-api` — имя подключения в конфигурации клиента; при необходимости его можно изменить.

### Подключение для популярных инструментов {#ide-examples}

Ниже приведены примеры настройки Streamable HTTP для популярных инструментов. Во всех примерах замените `<IAM-токен>` токеном своей учетной записи.

{% list tabs %}

- Sourcecraft Code Assistant

  Sourcecraft Code Assistant поддерживает глобальную и проектную конфигурации. Подробнее — в [документации Code Assistant](https://sourcecraft.dev/portal/docs/ru/code-assistant/operations/agent/mcp/overview).

  1. Нажмите ![image](../_assets/console-icons/ellipsis.svg) в верхней панели чата и выберите MCP-серверы.
  1. Откройте глобальный файл `mcp_settings.json` или проектный файл `.codeassistant/mcp.json`.
  1. Добавьте конфигурацию:

     ```json
     {
       "mcpServers": {
         "yc-partners-api": {
           "type": "streamable-http",
           "url": "https://partners.api.cloud.yandex.net/mcp",
           "headers": {
             "Authorization": "Bearer <IAM-токен>"
           }
         }
       }
     }
     ```

  1. Сохраните файл.

- Claude Code

  [Claude Code](https://claude.com) поддерживает глобальную и проектную конфигурации. Подробнее — в [документации Claude Code](https://code.claude.com/docs/en/mcp).

  1. Откройте файл `.mcp.json` в корне проекта или `~/.claude.json` в домашней директории.
  1. Добавьте конфигурацию:

     ```json
     {
       "mcpServers": {
         "yc-partners-api": {
           "type": "http",
           "url": "https://partners.api.cloud.yandex.net/mcp",
           "headers": {
             "Authorization": "Bearer <IAM-токен>"
           }
         }
       }
     }
     ```

  1. Сохраните файл.

  Проверьте подключение:

  ```bash
  claude mcp get yc-partners-api
  ```

- Cursor (Grok Build)

  Cursor (Grok Build) поддерживает MCP-серверы через файл `mcp.json`. Подробнее — в [документации](https://cursor.com/docs/mcp).

  1. Создайте файл `.cursor/mcp.json` в корне проекта или откройте глобальный `~/.cursor/mcp.json`.
  1. Добавьте конфигурацию:

     ```json
     {
       "mcpServers": {
         "yc-partners-api": {
           "url": "https://partners.api.cloud.yandex.net/mcp",
           "headers": {
             "Authorization": "Bearer <IAM-токен>"
           }
         }
       }
     }
     ```

  1. Сохраните файл и перезапустите Cursor (Grok Build) или обновите список MCP-серверов в настройках.

- OpenAI Codex

  [Codex](https://github.com/openai/codex) настраивает MCP-серверы в файле `~/.codex/config.toml`. Подробнее — в [документации Codex](https://learn.chatgpt.com/docs/extend/mcp?surface=cli).

  1. Откройте файл `~/.codex/config.toml`.
  1. Добавьте конфигурацию:

     ```toml
     [mcp_servers.yc-partners-api]
     url = "https://partners.api.cloud.yandex.net/mcp"
     http_headers = { Authorization = "Bearer <IAM-токен>" }
     ```

  1. Сохраните файл и перезапустите Codex.

- Zoo Code

  Zoo Code поддерживает глобальную и проектную конфигурации. Подробнее — в [документации Zoo Code](https://docs.zoocode.dev/features/mcp/overview).

  1. Нажмите ![image](../_assets/console-icons/gear.svg) в верхней панели чата.
  1. На панели слева выберите ![image](../_assets/layout-split-rows-dots.svg) **MCP Servers**.
  1. Откройте глобальный файл `mcp_settings.json` или проектный файл `.roo/mcp.json`.
  1. Добавьте конфигурацию:

     ```json
     {
       "mcpServers": {
         "yc-partners-api": {
           "type": "streamable-http",
           "url": "https://partners.api.cloud.yandex.net/mcp",
           "headers": {
             "Authorization": "Bearer <IAM-токен>"
           }
         }
       }
     }
     ```

  1. Сохраните файл.

{% endlist %}

## Проверка работы {#testing}

После подключения попросите AI-ассистента выполнить запрос к данным своего мастер-аккаунта. Например:

> Покажи один заказ для мастер-аккаунта `<masterBAId>`. Используй инструмент `orders_list` с `limit: 1`.

Замените `<masterBAId>` идентификатором своего мастер-аккаунта.

Другие примеры запросов:

* «Покажи сабаккаунты мастер-аккаунта `<masterBAId>`».
* «Найди активности со статусом `awaiting_decision` для мастер-аккаунта `<masterBAId>`».
* «Покажи баланс комаркетинга для мастер-аккаунта `<masterBAId>`».

Если подключение настроено, AI-ассистент вызовет соответствующий инструмент MCP-сервера и покажет результат. Если запрос не выполняется, проверьте, что IAM-токен не истек и у учетной записи есть права на запрошенные данные.