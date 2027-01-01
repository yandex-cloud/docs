---
alternate:
  - href: ru/message-queue/instruments/node.md
    type: text/markdown
    title: Markdown version
---
# Пример использования {{ message-queue-full-name }} на Node.js

С помощью AWS SDK для JavaScript v3 в Node.js можно управлять очередями в {{ message-queue-name }}, отправлять и принимать сообщения.

## Установка {#install}

Установите [Node.js 22](https://nodejs.org/en/download). В пустой папке проекта установите клиент SQS и пакет для выбора протокола.

```shell
npm install @aws-sdk/client-sqs@3.1197.0 @aws-sdk/config@3.1197.0
```

## Подготовка к работе {#prepare}

1. [Создайте отдельный каталог](../../resource-manager/operations/folder/create.md) для примера.
1. [Создайте сервисный аккаунт](../../iam/operations/sa/create.md) в этом каталоге.
1. [Назначьте сервисному аккаунту](../../iam/operations/sa/assign-role-for-sa.md) роль [`ymq.admin`](../security/index.md) на каталог.
1. [Создайте статический ключ доступа](../../iam/operations/authentication/manage-access-keys.md#create-access-key) для сервисного аккаунта.

Задайте переменные окружения с идентификатором ключа доступа и секретным ключом.

```shell
export AWS_ACCESS_KEY_ID="<идентификатор_ключа_доступа>"
export AWS_SECRET_ACCESS_KEY="<секретный_ключ>"
```

## Пример {#sample}

Клиент использует [протокол AWS Query](../api-ref/index.md), который поддерживает {{ message-queue-name }}.

Скрипт создает стандартную очередь с уникальным именем и отправляет в нее одно сообщение. Если очередь вернула пустой ответ, скрипт повторяет запрос. Всего он делает до трех попыток с ожиданием до 10 секунд в каждой.

Когда идентификатор и текст полученного сообщения совпадают с отправленными, скрипт выводит их в терминал и удаляет сообщение. В конце скрипт пытается удалить созданную очередь, даже если при обработке сообщения возникла ошибка.

Сохраните код в файл `ymq-example.cjs`.

```javascript
const { randomUUID } = require('node:crypto');
const {
  SQSClient,
  CreateQueueCommand,
  SendMessageCommand,
  ReceiveMessageCommand,
  DeleteMessageCommand,
  DeleteQueueCommand,
} = require('@aws-sdk/client-sqs');
const { AwsQueryProtocol } = require('@aws-sdk/config/protocol');

async function main() {
  const { AWS_ACCESS_KEY_ID: accessKeyId, AWS_SECRET_ACCESS_KEY: secretAccessKey } = process.env;
  if (!accessKeyId || !secretAccessKey) {
    console.error('Задайте AWS_ACCESS_KEY_ID и AWS_SECRET_ACCESS_KEY.');
    process.exitCode = 1;
    return;
  }

  const queueName = `ymq-node-${randomUUID()}`;
  const body = `Сообщение для очереди ${queueName}`;
  const client = new SQSClient({
    region: '{{ region-id }}',
    endpoint: 'https://message-queue.{{ api-host }}',
    credentials: { accessKeyId, secretAccessKey },
    protocol: AwsQueryProtocol,
    maxAttempts: 1,
  });
  let queueUrl;
  let operation = 'CreateQueue';

  try {
    const created = await client.send(new CreateQueueCommand({ QueueName: queueName }));
    queueUrl = created.QueueUrl;
    if (!queueUrl) throw new Error('Сервис не вернул URL очереди.');
    console.log(`Создана очередь ${queueName}.`);

    operation = 'SendMessage';
    const { MessageId: messageId } = await client.send(new SendMessageCommand({
      QueueUrl: queueUrl,
      MessageBody: body,
    }));
    if (!messageId) throw new Error('Сервис не вернул идентификатор сообщения.');
    console.log(`Отправлено сообщение ${messageId}.`);

    operation = 'ReceiveMessage';
    for (let attempt = 0; attempt < 3; attempt++) {
      const { Messages } = await client.send(new ReceiveMessageCommand({
        QueueUrl: queueUrl,
        MaxNumberOfMessages: 1,
        WaitTimeSeconds: 10,
      }));
      const message = Messages?.[0];
      if (!message) continue;
      if (message.MessageId !== messageId || message.Body !== body || !message.ReceiptHandle) {
        throw new Error('Не удалось подтвердить получение отправленного сообщения.');
      }
      console.log(`Получено сообщение ${message.MessageId} с текстом «${message.Body}».`);

      operation = 'DeleteMessage';
      await client.send(new DeleteMessageCommand({
        QueueUrl: queueUrl,
        ReceiptHandle: message.ReceiptHandle,
      }));
      console.log(`Удалено сообщение ${messageId}.`);
      return;
    }
    throw new Error('Сообщение не получено за три попытки.');
  } catch {
    console.error(`Не удалось выполнить ${operation}.`);
    process.exitCode = 1;
  } finally {
    try {
      if (queueUrl) {
        await client.send(new DeleteQueueCommand({ QueueUrl: queueUrl }));
        console.log(`Удалена очередь ${queueName}.`);
      }
    } catch {
      console.error(`Не удалось удалить очередь ${queueName}.`);
      process.exitCode = 1;
    } finally {
      client.destroy();
    }
  }
}

main().catch(() => {
  console.error('Не удалось выполнить пример.');
  process.exitCode = 1;
});
```

Запустите скрипт из рабочей папки.

```shell
node ymq-example.cjs
```

Убедитесь, что в терминале совпадают идентификаторы отправленного, полученного и удаленного сообщения. Последняя строка должна сообщать об удалении очереди.

Если скрипт прервался, проверьте список очередей в каталоге примера и при необходимости [удалите созданную очередь](../operations/message-queue-delete-queue.md). После проверки [удалите статический ключ доступа](../../iam/operations/authentication/manage-access-keys.md#delete-access-key) и [сервисный аккаунт](../../iam/operations/sa/delete.md). Если каталог больше не нужен, [удалите его](../../resource-manager/operations/folder/delete.md).
