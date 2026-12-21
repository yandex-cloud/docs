[Документация Yandex Cloud](../../index.md) > [Yandex SIEM](../index.md) > [Пошаговые инструкции](index.md) > Мониторинг

# Мониторинг

{% note info %}

Функциональность находится на стадии [Preview](../../overview/concepts/launch-stages.md). Чтобы получить доступ, обратитесь в [техническую поддержку](https://center.yandex.cloud/support) или к вашему аккаунт-менеджеру.

{% endnote %}

В этом разделе описано, как просматривать графики в Yandex SIEM.

## Перед началом работы {#before-you-begin}

Раздел Yandex SIEM появится в интерфейсе Cloud Center на вкладке **Security** после одобрения заявки на доступ.

Для работы с сервисом вам потребуется [роль](../../iam/roles-reference.md#ycdr-admin) `ycem.editor`.

## Просмотр графиков {#view}

Чтобы просмотреть графики:

{% list tabs group=instructions %}

- Интерфейс Cloud Center {#cloud-center}

  1. Войдите в [Cloud Center](https://center.yandex.cloud) и перейдите на вкладку [Security](https://center.yandex.cloud/security/).
  1. На панели слева выберите ![siem](../../_assets/siem/siem.svg) **SIEM**.
  1. Перейдите на вкладку **Мониторинг**.
  1. Выберите период из списка или укажите произвольный диапазон дат.

      Метрики дашборда пересчитаются автоматически с учетом выбранного периода.

  Вы можете выбрать клиента в выпадающем списке рядом с графиками. Графики пересчитаются автоматически с учетом выбранного клиента.

  Чтобы открыть график в Monium, нажмите на название нужного графика. Подробнее о возможностях работы с графиками смотрите в разделе [Дашборды в Monium](../../monium/concepts/visualization/dashboard.md).

{% endlist %}


#### Полезные ссылки {#see-also}

* [Мониторинг](../concepts/monitoring.md)
* [Расследования](../concepts/investigations.md)
* [Как начать работать с Yandex SIEM](../quickstart/quickstart.md)
* [Создание алерта в Monium](../../monium/operations/alert/create-alert.md)