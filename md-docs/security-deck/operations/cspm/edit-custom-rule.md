[Документация Yandex Cloud](../../../index.md) > [Yandex Security Deck](../../index.md) > [Пошаговые инструкции](../index.md) > [Контроль конфигурации (CSPM)](index.md) > Редактировать пользовательское правило

# Редактировать пользовательское правило

Для работы с [пользовательскими правилами](../../concepts/custom-rules.md) необходима [роль](../../security/cspm-roles.md) `security-deck.rules.editor` или выше.

{% list tabs group=instructions %}

- Интерфейс Security Deck {#cloud-sd}

  1. Перейдите в сервис [Yandex Security Deck](https://center.yandex.cloud/security/).
  1. На панели слева выберите ![alt](../../../_assets/console-icons/shield.svg) **Security Deck** → ![file-text](../../../_assets/console-icons/file-text.svg) **Правила и исключения**.
  1. В верхней части окна выберите [окружение](../../concepts/workspace.md).
  1. На вкладке **Пользовательские** в строке с правилом нажмите ![image](../../../_assets/console-icons/ellipsis.svg) и выберите ![image](../../../_assets/console-icons/pencil.svg) **Редактировать**.
  1. В блоке **Основные параметры**:
     
     1. Измените название и описание правила.
     1. Измените критичность правила.
     1. В поле **Рекомендации** измените набор действий, которые необходимо выполнить для исправления проблемы.

  1. В блоке **Настраиваемые параметры** измените специфические для базового правила параметры.
  1. Нажмите кнопку **Сохранить**.

{% endlist %}

#### Полезные ссылки {#see-also}

* [Пользовательские правила](../../concepts/custom-rules.md)
* [Создать пользовательское правило](create-custom-rule.md)
* [Удалить пользовательское правило](delete-custom-rule.md)
* [Пользовательские наборы правил](../custom-rules-sets/index.md)