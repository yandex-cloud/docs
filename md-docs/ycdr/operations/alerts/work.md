[Документация Yandex Cloud](../../../index.md) > [Yandex Cloud Detection and Response](../../index.md) > [Пошаговые инструкции](../index.md) > [Алерты](index.md) > Работа с алертами

# Работа с алертами

{% note tip %}

Для настройки видимости столбцов в правой части шапки таблицы нажмите значок ![gear](../../../_assets/console-icons/gear.svg). Выберите необходимые значения и нажмите **Применить**.

{% endnote %}

## Изменить статус алерта {#status}

{% list tabs group=instructions %}

- Интерфейс Cloud Center {#cloud-center}

  1. Перейдите на вкладку [Security](https://center.yandex.cloud/security/).
  1. На панели слева выберите ![alerts](../../../_assets/security-deck/alerts.svg) **Алерты** → ![list-check](../../../_assets/console-icons/list-check.svg) **Очередь алертов**.
  1. В верхней части окна выберите окружение.
  1. В фильтре **Источник** выберите `YCDR`.
  1. Нажмите на строку таблицы с именем [алерта](../../concepts/alerts.md).
  1. В открывшемся окне в левом верхнем углу выберите статус.

- API {#api}

  Чтобы изменить статус [алерта](../../concepts/alerts.md), воспользуйтесь методом REST API [Alert.Update](../../api-ref/Alert/update.md) для ресурса [Alert](../../api-ref/Alert/index.md) или вызовом gRPC API [AlertService/Update](../../api-ref/grpc/Alert/update.md).

{% endlist %}

## Изменить несколько алертов {#update-batch}

{% list tabs group=instructions %}

- Интерфейс Cloud Center {#cloud-center}

  1. Перейдите на вкладку [Security](https://center.yandex.cloud/security/).
  1. На панели слева выберите ![alerts](../../../_assets/security-deck/alerts.svg) **Алерты** → ![list-check](../../../_assets/console-icons/list-check.svg) **Очередь алертов**.
  1. В верхней части окна выберите окружение.
  1. В фильтре **Источник** выберите `YCDR`.
  1. Выберите один или несколько алертов с помощью опций слева от названий алертов.
  1. На панели внизу выберите действие.
  1. В открывшемся окне внесите изменения и нажмите **Сохранить**.

{% endlist %}

## Оставить комментарий к алерту {#comment}

{% list tabs group=instructions %}

- Интерфейс Cloud Center {#cloud-center}

  1. Перейдите на вкладку [Security](https://center.yandex.cloud/security/).
  1. На панели слева выберите ![alerts](../../../_assets/security-deck/alerts.svg) **Алерты** → ![list-check](../../../_assets/console-icons/list-check.svg) **Очередь алертов**.
  1. В верхней части окна выберите окружение.
  1. В фильтре **Источник** выберите `YCDR`.
  1. Нажмите на строку таблицы с именем алерта.
  1. В открывшемся окне перейдите на вкладку **Комментарии**.
  1. Введите и оформите комментарий, затем нажмите ![paper-plane](../../../_assets/console-icons/paper-plane.svg) **Отправить**.

- API {#api}

  Чтобы оставить комментарий к алерту, воспользуйтесь методом REST API [Comment.Create](../../api-ref/Comment/create.md) для ресурса [Comment](../../api-ref/Comment/index.md).

{% endlist %}