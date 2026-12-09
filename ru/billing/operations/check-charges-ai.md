---
title: Как анализировать детализацию использования сервисов с помощью AI-ассистента
description: Следуя инструкции, вы сможете анализировать сведения об использовании сервисов с помощью AI-ассистента.
alternate:
  - href: ru/billing/operations/check-charges-ai.md
    type: text/markdown
    title: Markdown version
---

# Анализировать детализацию использования сервисов с помощью AI-ассистента

В {{ billing-name }} можно анализировать сведения об использовании сервисов {{ yandex-cloud }} с помощью AI-ассистента. Вы можете задать вопрос самостоятельно или выбрать готовый промпт.

{% note info %}

{% include [view-required-roles](../_includes/view-required-roles.md) %}

{% endnote %}

Чтобы задать вопрос AI-ассистенту:

{% list tabs group=instructions %}

- {{ billing-interface }} {#billing}

  1. {% include [move-to-billing-step](../_includes/move-to-billing-step.md) %}
  1. Выберите аккаунт, данные которого хотите проанализировать.
  1. На панели слева выберите ![image](../../_assets/console-icons/square-chart-column.svg) **{{ ui-key.yacloud_billing.billing.account.switch_detail }}**.

     {% note tip %}
     
     Чат с AI-ассистентом также можно открыть на странице аккаунта или выбрав **{{ ui-key.yacloud_org.billing.ai-assistant.button_open }}** на панели слева.
     
     {% endnote %}

  1. Выберите [глубину детализации](./check-charges.md#granularity) и фильтры. Ассистент учтет выбранные параметры при ответе.
  1. Рядом с итоговой суммой к оплате найдите панель AI-ассистента и выберите одну из задач:

     * **{{ ui-key.yacloud_billing_account.detail-grpc.button_demo-forecast }}** — ассистент оценит расходы до конца текущего месяца и объяснит, на каких данных основан прогноз.
     * **{{ ui-key.yacloud_billing_account.detail-grpc.label_demo-prompt-consumption }}** — ассистент проанализирует основные статьи расходов и заметные изменения.
     * **{{ ui-key.yacloud_billing_account.detail-grpc.label_demo-prompt-comparison }}** — ассистент сравнит расходы за текущий месяц с расходами за аналогичный период прошлого месяца.
     * **{{ ui-key.yacloud_billing_account.detail-grpc.label_demo-prompt-growth }}** — ассистент сравнит расходы за выбранный период с расходами за предыдущий период и выделит сервисы и ресурсы, которые сильнее всего повлияли на изменения.
     * Чтобы сформулировать вопрос по потреблению и оплате самостоятельно, выберите **{{ ui-key.yacloud_billing_account.detail-grpc.button_demo-more }}** → **{{ ui-key.yacloud_billing_account.detail-grpc.button_demo-ask-assistant }}**.

  1. Справа откроется чат с ответом AI-ассистента. В чате можно:

     * Задать уточняющий вопрос в поле ввода.
     * Начать новый чат: нажмите ![alt](../../_assets/console-icons/comment-plus.svg) **{{ ui-key.yacloud.app.ai-assistant.Chat.default_chat-name_s9XxP }}**.
     * Вернуться к предыдущим чатам: нажмите ![alt](../../_assets/console-icons/clock-arrow-rotate-left.svg) и выберите нужный чат или воспользуйтесь строкой поиска.
     * Задать инструкции, которым ассистент будет следовать во всех чатах: нажмите ![alt](../../_assets/console-icons/ellipsis.svg) и выберите **{{ ui-key.yacloud.app.ai-assistant.ChatHeaderMenu.user-instructions-menu-item_e5Fg6 }}**. В открывшемся поле ввода укажите инструкции для AI-ассистента.
     * Сохранить чат:

       * Скопировать чат в формате Markdown: нажмите ![alt](../../_assets/console-icons/ellipsis.svg) и выберите **Скопировать чат в Markdown**.
       * Сохранить чат в формате Markdown: нажмите ![alt](../../_assets/console-icons/ellipsis.svg) и выберите **Скачать чат (.md)**.
       * Сохранить сообщения выборочно: нажмите ![alt](../../_assets/console-icons/ellipsis.svg) и выберите **Выбрать сообщения для экспорта**. В открывшемся окне отметьте нужные сообщения и нажмите **Скопировать** или **Скачать**.

{% endlist %}
