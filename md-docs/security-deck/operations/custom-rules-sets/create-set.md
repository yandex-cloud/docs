[Документация Yandex Cloud](../../../index.md) > [Yandex Security Deck](../../index.md) > [Пошаговые инструкции](../index.md) > [Пользовательские наборы правил](index.md) > Создать пользовательский набор правил

# Создать пользовательский набор правил

Пользовательские [наборы правил](../../concepts/standard-compliance/index.md) содержат правила контроля безопасности модулей [Контроля конфигурации (CSPM)](../../concepts/cspm.md#rules), [Контроля Kubernetes (KSPM)](../../concepts/kspm.md) и [Обнаружения угроз (TD)](../../concepts/threat-detector.md#rules) и используются в [окружениях](../../concepts/workspace.md) Security Deck. Если у вас еще нет окружения, [создайте](../workspaces/create.md) его.

{% note info %}

Для операций с пользовательскими наборами правил нужна [роль](../../security/index.md#security-deck-editor) `security-deck.editor` или выше.

{% endnote %}

{% list tabs group=instructions %}

- Интерфейс Security Deck {#cloud-sd}

  1. Перейдите в сервис [Yandex Security Deck](https://center.yandex.cloud/security/).
  1. На панели слева выберите ![alt](../../../_assets/console-icons/shield.svg) **Security Deck** → ![seal-check](../../../_assets/console-icons/seal-check.svg) **Соответствие требованиям**.
  1. В верхней части окна выберите окружение.
  1. На открывшейся странице нажмите ![plus](../../../_assets/console-icons/plus.svg) **Создать набор**.
  1. Укажите имя и (опционально) описание набора.
  1. (Опционально) Отключите активацию набора, если не хотите использовать его сразу.
  1. (Опционально) Загрузите иконку набора.
  1. В разделе **Правила контроля безопасности** выберите правила, которые нужно включить в набор.

      Используйте фильтры, чтобы найти нужные правила.

  1. Нажмите **Сохранить**.

{% endlist %}


#### Полезные ссылки {#see-also}

* [Посмотреть правила контроля безопасности модуля CSPM и их нарушения](../cspm/view-rules.md)
* [Посмотреть правила контроля Kubernetes](../kspm/view-rules.md)
* [Посмотреть правила контроля безопасности модуля Обнаружение угроз (TD)](../td/view-rules.md)