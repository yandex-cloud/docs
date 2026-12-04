* `{{ ui-key.yacloud_org.organization.security-settings.acr_any-mfa_j6PdY }}`. В этом варианте пользователи должны будут выбрать один из следующих методов аутентификации:

    {% include [mfa-standard-list](./mfa-standard-list.md) %}

* `{{ ui-key.yacloud_org.organization.security-settings.acr_any-except-sms_6NWqb }}`. В этом варианте пользователь должен будет использовать методы аутентификации [FIDO2](https://en.wikipedia.org/wiki/FIDO_Alliance#FIDO2) или [TOTP](https://ru.wikipedia.org/wiki/TOTP).
* `{{ ui-key.yacloud_org.organization.security-settings.acr_phr_7hMqk }}`. В этом варианте пользователь должен будет использовать только наиболее безопасный метод аутентификации [FIDO2](https://en.wikipedia.org/wiki/FIDO_Alliance#FIDO2).