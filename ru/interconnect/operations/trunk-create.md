---
title: Как создать транковое подключение в {{ interconnect-full-name }}
description: Узнайте, как подать заявку на транковое подключение в {{ interconnect-name }}, согласовать ее с технической поддержкой и завершить подключение.
alternate:
  - href: ru/interconnect/operations/trunk-create.md
    type: text/markdown
    title: Markdown version
---

# Создать транковое подключение

Чтобы создать [транковое подключение](../concepts/trunk.md), подайте заявку в {{ interconnect-name }}. Сервис автоматически создаст обращение в техническую поддержку. Обсуждать параметры подключения с поддержкой можно прямо в заявке.

Для подачи заявки нужна роль [cic.editor](../security/index.md#cic-editor) на каталог, в котором вы хотите создать подключение. В одном каталоге на рассмотрении может быть только одна заявка.


Вы можете подключить оборудование [напрямую через один порт](#direct), [через партнера](#partner) или [напрямую через несколько портов с агрегацией каналов (LAG)](#lag). Для отказоустойчивости рекомендуем организовать подключения в двух разных [точках присутствия](../concepts/pops.md).



## Создать прямое транковое подключение {#direct}
### Перед началом работы {#direct-before-you-begin}

1. Выберите [точку присутствия](../concepts/pops.md) и [емкость подключения](../concepts/capacity.md).
1. Если в выбранной точке присутствия нет вашего оборудования, договоритесь с [оператором связи](../concepts/trunk.md#sp-link) о подключении до этой точки.
1. Выберите [тип оптического трансивера](../concepts/transceivers.md). На вашем оборудовании или оборудовании оператора связи должен быть установлен совместимый трансивер.


### Подайте заявку {#direct-create}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. Откройте форму заявки на транковое подключение.

     {% include [open-trunk-ticket-form](../../_includes/interconnect/open-trunk-ticket-form.md) %}

  1. Задайте общие параметры подключения.

     {% include [trunk-ticket-parameters](../../_includes/interconnect/trunk-ticket-parameters.md) %}

  1. В поле **{{ ui-key.yacloud.interconnect.trunk-connection.connection-type_23Twp }}** выберите `{{ ui-key.yacloud.interconnect.trunk-connection.connection-type-single-port-direct_1QHVe }}`. Оставьте опцию **{{ ui-key.yacloud.interconnect.trunk-connection.connection-type-lag_nkLCb }}** выключенной.
  1. В поле **{{ ui-key.yacloud.interconnect.trunk-connection.transceiver-type_2WtM8 }}** выберите тип трансивера, совместимый с вашим оборудованием или оборудованием оператора связи.
  1. Нажмите кнопку **Создать заявку**.

{% endlist %}

[Проверьте статус заявки](#ticket-status) и дождитесь ее одобрения. Поддержка сообщит вам идентификатор транкового подключения и сведения о выделенном порте.


### Организуйте физическое подключение {#direct-physical-connection}

1. [Получите информацию](trunk-get-info.md) о подключении. Сохраните его идентификатор, точку присутствия и сведения о выделенных портах.


1. Создайте [обращение в поддержку]({{ link-console-support }}) и укажите идентификатор транкового подключения. Запросите [шаблон согласительного письма](../concepts/pops.md#letter) для выбранной точки присутствия и недостающие сведения о размещении оборудования.
1. Заполните шаблон данными вашей компании, приложите его к обращению и запросите подписание согласительного письма со стороны {{ yandex-cloud }}.
1. После получения подписанного письма закажите кроссировку между вашим оборудованием или оборудованием оператора связи и оборудованием {{ yandex-cloud }}.

{% note info %}

Если вы подключаетесь [через оператора связи](../concepts/trunk.md#sp-link), оформите согласительное письмо от имени юридического лица оператора. В разделе «Сторона А» укажите сведения об оборудовании оператора, к которому нужно подключить кроссировку. Организацию кроссировки с техническим персоналом точки присутствия согласует оператор.

{% endnote %}



Подключать кроссировку к оборудованию {{ yandex-cloud }} должен технический персонал точки присутствия. Отслеживайте состояние физического подключения с помощью [мониторинга](../concepts/monitoring.md#trunk-mon).


#### Что дальше {#direct-next}

Когда физический порт перейдет в рабочее состояние, [создайте приватное](priv-con-create.md) или [публичное соединение](pub-con-create.md).



## Создать транковое подключение через партнера {#partner}
### Перед началом работы {#partner-before-you-begin}

1. Выберите [точку присутствия](../concepts/pops.md) и [емкость подключения](../concepts/capacity.md).
1. [Найдите партнера](partner-get-info.md), который поддерживает нужную емкость в выбранной точке присутствия. Согласуйте с ним условия подключения.


### Подайте заявку {#partner-create}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. Откройте форму заявки на транковое подключение.

     {% include [open-trunk-ticket-form](../../_includes/interconnect/open-trunk-ticket-form.md) %}

  1. Задайте общие параметры подключения.

     {% include [trunk-ticket-parameters](../../_includes/interconnect/trunk-ticket-parameters.md) %}

  1. В поле **{{ ui-key.yacloud.interconnect.trunk-connection.connection-type_23Twp }}** выберите `{{ ui-key.yacloud.interconnect.trunk-connection.connection-type-partner_tsPPf }}`.
  1. В блоке **{{ ui-key.yacloud.interconnect.trunk-connection.TrunkConnectionFormBase.components.PartnerRow.partner-section-title_kv4uf }}** выберите карточку партнера. В карточке указаны точки присутствия и максимальная емкость подключения.

     При изменении точки присутствия или емкости подключения список доступных партнеров обновляется автоматически.

  1. Нажмите кнопку **Создать заявку**.

{% endlist %}

[Проверьте статус заявки](#ticket-status) и дождитесь ее одобрения. Поддержка сообщит вам идентификатор транкового подключения и сервисный ключ, а также передаст партнеру параметры подключения.


### Активируйте подключение у партнера {#partner-activate}

1. [Получите информацию](trunk-get-info.md) о подключении и сохраните сервисный ключ `service_key`.
1. Обратитесь к партнеру и согласуйте активацию подключения на его стороне. Передайте партнеру сервисный ключ.
1. Дождитесь подтверждения партнера и завершите организацию подключения между оборудованием партнера и вашим оборудованием.

Метрики транковых подключений через партнера не предоставляются. Метрики созданных в них приватных и публичных соединений доступны в [{{ monium-full-name }}](../concepts/monitoring.md#private-metrics).


#### Что дальше {#partner-next}

После активации подключения [создайте приватное](priv-con-create.md) или [публичное соединение](pub-con-create.md).




## Создать агрегированное (LAG) прямое транковое подключение {#lag}
### Перед началом работы {#lag-before-you-begin}

1. Выберите [точку присутствия](../concepts/pops.md) и [емкость подключения](../concepts/capacity.md).
1. Определите, сколько физических портов нужно объединить в [агрегированный канал (LAG)](../concepts/trunk.md#lag).
1. Выберите [тип оптического трансивера](../concepts/transceivers.md). Для всех портов LAG используйте трансиверы одного типа.


### Подайте заявку {#lag-create}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. Откройте форму заявки на транковое подключение.

     {% include [open-trunk-ticket-form](../../_includes/interconnect/open-trunk-ticket-form.md) %}

  1. Задайте общие параметры подключения.

     {% include [trunk-ticket-parameters](../../_includes/interconnect/trunk-ticket-parameters.md) %}

  1. В поле **{{ ui-key.yacloud.interconnect.trunk-connection.connection-type_23Twp }}** выберите `{{ ui-key.yacloud.interconnect.trunk-connection.connection-type-single-port-direct_1QHVe }}`.
  1. Включите опцию **{{ ui-key.yacloud.interconnect.trunk-connection.connection-type-lag_nkLCb }}**.
  1. В поле **{{ ui-key.yacloud.interconnect.trunk-connection.DirectConnectionFields.ports-count_d9Zds }}** укажите количество физических портов в LAG.
  1. В поле **{{ ui-key.yacloud.interconnect.trunk-connection.transceiver-type_2WtM8 }}** выберите тип трансивера для всех портов LAG.
  1. Нажмите кнопку **Создать заявку**.

{% endlist %}

[Проверьте статус заявки](#ticket-status) и дождитесь ее одобрения. Поддержка сообщит вам идентификаторы транкового подключения и LAG, а также список выделенных портов.

[Организуйте физическое подключение](#direct-physical-connection) для каждого порта. Для каждой кроссировки оформите отдельное [согласительное письмо](../concepts/pops.md#letter).



## Проверить статус заявки {#ticket-status}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором вы подали заявку.
  1. Выберите сервис **{{ ui-key.yacloud.ui.constants.label_interconnect_aUMcv }}**.
  1. На панели слева выберите ![pipeline](../../_assets/console-icons/pipeline.svg) **{{ ui-key.yacloud.interconnect.trunk-connection.trunk-connections_kBGNL }}**.
  1. Перейдите на вкладку **Заявки** и откройте нужную заявку.

     Пока поддержка рассматривает заявку, вы можете отправлять сообщения и прикладывать файлы. Если поддержка отклонит заявку, причину можно узнать из переписки.

{% endlist %}

В одобренной заявке перейдите к [созданному транковому подключению](trunk-get-info.md). Для прямого подключения [организуйте кроссировку](#direct-physical-connection) для каждого выделенного порта. Для подключения через партнера [согласуйте с ним активацию](#partner-activate).
