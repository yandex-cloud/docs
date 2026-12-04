В блоке **{{ ui-key.yacloud_org.organization.security-settings.PolicyResultCard.section_title }}** в поле **{{ ui-key.yacloud_org.organization.security-settings.PolicyResultCard.field_access }}** выберите итоговое действие политики: **{{ ui-key.yacloud_org.organization.security-settings.PolicyResultCard.effect_deny }}** или **{{ ui-key.yacloud_org.organization.security-settings.PolicyResultCard.effect_allow }}** аутентификацию пользователей.

Если вы выбрали **{{ ui-key.yacloud_org.organization.security-settings.PolicyResultCard.effect_allow }}**, задайте **{{ ui-key.yacloud_org.organization.security-settings.PolicyResultCard.field_login-requirements }}**:

* `{{ ui-key.yacloud_org.organization.security-settings.PolicyResultCard.login-requirement_reauth_j8x8i }}` — чтобы запросить полный повторный вход пользователя: ввод пароля и верификация с помощью [MFA](*mfa). В поле **{{ ui-key.yacloud_org.organization.security-settings.PolicyResultCard.field_ttl }}** настройте время, в течение которого не потребуется повторная аутентификация.

* `{{ ui-key.yacloud_org.organization.security-settings.PolicyResultCard.login-requirement_step-up }}` — чтобы запросить повторную верификацию с помощью MFA. Настройте для нее:

   * **Уровень безопасности** — уровень безопасности аутентификации, то есть выбор [методов аутентификации](../../organization/concepts/mfa.md#mfa-methods), которые будут доступны пользователям:
   
      * `{{ ui-key.yacloud_org.organization.security-settings.acr_any-mfa_j6PdY }}` — пользователям доступны все методы аутентификации без ограничений по уровню их безопасности ([FIDO2](https://en.wikipedia.org/wiki/FIDO_Alliance#FIDO2) ([WebAuthn](https://en.wikipedia.org/wiki/WebAuthn)), [TOTP](https://ru.wikipedia.org/wiki/TOTP) или [SMS](https://ru.wikipedia.org/wiki/SMS)).

          {% include [mfa-sms-factor-pp-notice](./mfa-sms-factor-pp-notice.md) %}

      * `{{ ui-key.yacloud_org.organization.security-settings.acr_any-except-sms_6NWqb }}` — пользователям доступны только методы аутентификации FIDO2 или TOTP.
      * `{{ ui-key.yacloud_org.organization.security-settings.acr_phr_7hMqk }}` — пользователям доступен только устойчивый к фишингу метод аутентификации FIDO2.

   * **{{ ui-key.yacloud_org.organization.security-settings.PolicyResultCard.field_ttl }}** — время, в течение которого не потребуется повторная усиленная проверка.

* `{{ ui-key.yacloud_org.organization.security-settings.PolicyResultCard.login-requirement_skip-mfa }}` — чтобы полностью отключить требование верификации с помощью MFA или запрашивать верификацию только при первом входе. Для этого соответственно отключите или включите опцию **{{ ui-key.yacloud_org.organization.security-settings.PolicyResultCard.field_require-once }}**.
