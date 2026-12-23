1. В [консоли управления]({{ link-console-main }}) выберите каталог, которому принадлежит виртуальная машина.
1. [Перейдите]({{ link-console-main }}/link/compute) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_compute }}**.
1. Выберите нужную ВМ.
1. На панели над вкладками нажмите значок ![ellipsis](../../_assets/console-icons/ellipsis.svg) и выберите ![key](../../_assets/console-icons/key.svg) **{{ ui-key.yacloud.compute.instances.button_action-password-reset }}**.

    ![image](../../_assets/compute/win-reset-password.png)

    {% note info %}

    Если в открывшемся окне вы видите сообщение о том, что на ВМ не работает агент для сброса паролей, проверьте, что он установлен, и посмотрите логи его работы. Подробнее в разделе [{#T}](../../compute/operations/vm-guest-agent/check.md).

    {% endnote %}

1. Укажите имя пользователя, для которого нужно сбросить пароль. Если на ВМ не существует пользователя с таким именем, он будет создан с правами администратора.

    Чтобы сбросить пароль администратора, укажите `Administrator`.

1. Нажмите **{{ ui-key.yacloud.compute.instance.popup-confirm_button_password-reset }}**.