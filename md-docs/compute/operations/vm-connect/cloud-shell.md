[Документация Yandex Cloud](../../../index.md) > [Yandex Compute Cloud](../../index.md) > [Пошаговые инструкции](../index.md) > Виртуальные машины > Работа > Подключиться к ВМ по SSH с помощью Cloud Shell

# Подключиться к виртуальной машине Linux по SSH с помощью Yandex Cloud Shell


Вы можете подключиться к ВМ в статусе `Running` по SSH с помощью Cloud Shell в консоли управления.

{% list tabs group=operating_system %}

- Консоль управления {#console}

  1. [Перейдите](https://console.yandex.cloud/link/compute) в сервис **Compute Cloud**.
  1. Выберите ВМ, к которой хотите подключиться.
  1. Убедитесь, что ВМ находится в статусе `Running`. Если ВМ не запущена, на панели над вкладками нажмите кнопку ![image](../../../_assets/console-icons/play.svg) **Запустить** и дождитесь перехода ВМ в статус `Running`.
  1. На панели над вкладками нажмите кнопку ![terminal](../../../_assets/console-icons/terminal.svg) **Подключиться в Cloud Shell**.
  1. Введите логин пользователя. По умолчанию введен логин, указанный при создании ВМ.
  1. Вставьте содержимое или загрузите файл закрытого SSH-ключа.
  1. Нажмите **Подключиться**.
  
  Внизу откроется терминал ![image](../../../_assets/console-icons/terminal.svg) **Cloud Shell** с открытым подключением к ВМ по SSH.
  
  Чтобы закрыть подключение, нажмите ![image](../../../_assets/console-icons/xmark.svg) или используйте команду `exit`.

{% endlist %}

Подробнее о работе с SSH-ключами смотрите [Подключиться к виртуальной машине Linux по SSH](ssh.md).


#### Что дальше {#what-is-next}

* [Узнайте, как работать с Yandex Cloud изнутри ВМ](auth-inside-vm.md).


#### Полезные ссылки {#see-also}

* [Подключиться к виртуальной машине Windows по RDP](rdp.md)
* [Подключиться к виртуальной машине Windows через PowerShell](powershell.md)
* [Подключиться к виртуальной машине по OS Login](os-login.md)