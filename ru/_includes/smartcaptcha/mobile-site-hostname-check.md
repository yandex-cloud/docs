{% note info %}

Чтобы использовать страницу `{{ captcha-mobile-site }}` на сервере {{ yandex-cloud }}, при создании капчи отключите [проверку домена](../../smartcaptcha/concepts/domain-validation.md).

В этом случае проверяйте поле `host` в [ответе сервиса](../../smartcaptcha/concepts/validation.md#service-response) на бэкенде и отклоняйте результаты из неожиданных источников. Для страницы `{{ captcha-mobile-site }}` ожидаемое значение `host` — `{{ captcha-domain }}`.

{% endnote %}