---
title: Управлять подпиской в {{ cns-full-name }}
description: Следуя этой инструкции, вы сможете изменить или удалить подписку в {{ cns-name }}.
alternate:
  - href: ru/notifications/operations/topics/subscription-manage.md
    type: text/markdown
    title: Markdown version
---

# Управлять подпиской

## Изменить подписку {#subscribe-update}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором находится топик.
  1. [Перейдите]({{ link-console-main }}/link/cns) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_cns }}**.
  1. Слева выберите раздел **{{ ui-key.yacloud.cns.local.label_topics_vhBR3 }}**.
  1. Выберите топик, в котором находится подписка.
  1. Перейдите на вкладку **{{ ui-key.yacloud.cns.shared.CnsTopicLayout.subscriptions_cp53u }}**.
  1. Выберите подписку и укажите новые параметры.
  1. Нажмите **{{ ui-key.yacloud.common.save-changes }}**.

- AWS CLI {#aws-cli}

  1. Посмотрите список подписок для топика:

     ```bash
     aws sns list-subscriptions-by-topic \
      --topic-arn <ARN_топика>
     ```

  1. Измените подписку:

     ```bash
     aws sns set-subscription-attributes \
      --subscription-arn <ARN_подписки> \
      --attribute-name <имя_атрибута> \
      --attribute-value <значение_атрибута>
     ```

  1. Посмотрите новые параметры подписки:

     ```bash
     aws sns get-subscription-attributes \
      --subscription-arn <ARN_подписки>
     ```

  Подробнее о командах в документации AWS: [list-subscriptions-by-topic](https://docs.aws.amazon.com/cli/latest/reference/sns/list-subscriptions-by-topic.html), [set-subscription-attributes](https://docs.aws.amazon.com/cli/latest/reference/sns/set-subscription-attributes.html) и [get-subscription-attributes](https://docs.aws.amazon.com/cli/latest/reference/sns/get-subscription-attributes.html).

- AWS SDK для Python {#python}

  [Создайте клиент](../../tools/sdk-python.md#aws-sdk) и вызовите метод `set_subscription_attributes`.

  ```python
  client.set_subscription_attributes(
      SubscriptionArn="<ARN_подписки>",
      AttributeName="<имя_атрибута>",
      AttributeValue="<значение_атрибута>",
  )
  ```

{% endlist %}

## Удалить подписку {#subscribe-delete}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором находится топик.
  1. [Перейдите]({{ link-console-main }}/link/cns) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_cns }}**.
  1. Слева выберите раздел **{{ ui-key.yacloud.cns.local.label_topics_vhBR3 }}**.
  1. Выберите топик, в котором находится подписка.
  1. Перейдите на вкладку **{{ ui-key.yacloud.cns.shared.CnsTopicLayout.subscriptions_cp53u }}**.
  1. Напротив нужной подписки нажмите ![image](../../../_assets/console-icons/ellipsis.svg) и выберите **{{ ui-key.yacloud.common.delete }}**.
  1. Подтвердите удаление.

- AWS CLI {#aws-cli}

  Выполните команду:

  ```bash
  aws sns unsubscribe --subscription-arn <ARN_подписки>
  ```

  Подробнее о команде `aws sns unsubscribe` в [документации AWS](https://docs.aws.amazon.com/cli/latest/reference/sns/unsubscribe.html).

- AWS SDK для Python {#python}

  [Создайте клиент](../../tools/sdk-python.md#aws-sdk) и вызовите метод `unsubscribe`.

  ```python
  client.unsubscribe(SubscriptionArn="<ARN_подписки>")
  ```

{% endlist %}

При удалении подписки связанный с ней эндпоинт сохраняется.
