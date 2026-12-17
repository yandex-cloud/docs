[Документация Yandex Cloud](../../../index.md) > [Yandex API Gateway](../../index.md) > [Концепции](../index.md) > [Триггер](index.md) > Триггер для Яндекс Формы

# Триггер для Яндекс Формы, который отправляет сообщения в WebSocket-соединения

Триггер отправляет сообщение в WebSocket-соединения Yandex API Gateway при получении ответа из Яндекс Формы.

Триггеру для Яндекс Формы необходим [сервисный аккаунт](../../../iam/concepts/users/service-accounts.md) для отправки сообщений в WebSocket-соединения.

О том, как создать триггер для формы, читайте в инструкции [Создать триггер для Яндекс Формы, который отправляет сообщения в WebSocket-соединения](../../operations/trigger/yandex-forms-trigger-create.md).

## Роли, необходимые для корректной работы триггера {#roles}

* Для создания триггера вам необходимо разрешение на сервисный аккаунт, от имени которого сообщения будут отправляться в WebSocket-соединения. Это разрешение входит в роли [iam.serviceAccounts.user](../../../iam/roles-reference.md#iam-serviceAccounts-user), [editor](../../../iam/roles-reference.md#editor) и выше.
* Сервисному аккаунту необходима роль `api-gateway.websocketBroadcaster` на каталог, в котором находится API-шлюз.

## Формат сообщения от триггера для Яндекс Формы {#format}

Если шаблон преобразования не задан, триггер отправляет в WebSocket-соединения следующее сообщение:

```json
{
  "id": 123456789,
  "created": "2026-12-08T10:15:00Z",
  "survey": {
    "id": "0123456789abcdef01234567"
  },
  "data": {
    "answer_short_text_12345": {
      "value": "Text",
      "question": {
        "slug": "answer_short_text_12345",
        "answer_type": {
          "slug": "answer_short_text"
        }
      }
    }
  }
}
```


#### Полезные ссылки {#see-also}

* [Триггер для Яндекс Формы, который вызывает функцию Cloud Functions](../../../functions/concepts/trigger/yandex-forms-trigger.md)
* [Триггер для Яндекс Формы, который вызывает контейнер Serverless Containers](../../../serverless-containers/concepts/trigger/yandex-forms-trigger.md)