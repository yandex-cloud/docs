[Документация Yandex Cloud](../../../index.md) > [Yandex Security Deck](../../index.md) > [Пошаговые инструкции](../index.md) > [Окружения Security Deck](index.md) > Управлять коннекторами окружения

# Управлять коннекторами окружения Yandex Security Deck

## Создать коннектор Yandex Cloud {#create-yc}

{% list tabs group=instructions %}

- Интерфейс Security Deck {#cloud-sd}

  1. Перейдите в сервис [Yandex Security Deck](https://center.yandex.cloud/security/).
  1. На панели слева выберите ![alt](../../../_assets/console-icons/shield.svg) **Security Deck** → ![alt](../../../_assets/console-icons/sliders.svg) **Настройки сервиса**.
  1. Перейдите на вкладку **Коннекторы**.
  1. Нажмите кнопку **Создать коннектор**. В открывшемся окне:
  
      1. В поле **Имя** укажите имя [коннектора](../../concepts/workspace.md#connectors).
      1. (Опционально) В поле **Описание** задайте произвольное описание коннектора.
      1. В поле **Каталог** выберите [каталог](../../../resource-manager/concepts/resources-hierarchy.md#folder), в котором находятся ваши ресурсы.
      1. В поле **Сервисный аккаунт** выберите [сервисный аккаунт](../../../iam/concepts/users/service-accounts.md), от имени которого будет осуществляться доступ к облачным ресурсам.

          В блоке ниже вы можете посмотреть, к каким ресурсам выбранный сервисный аккаунт имеет доступ.
          
          Сервисному аккаунту должна быть назначена [роль](../../security/index.md#security-deck-worker) `security-deck.worker` на контролируемые в создаваемом окружении ресурсы.
  
      1. Нажмите кнопку **Создать коннектор**.

{% endlist %}

## Изменить коннектор {#edit}

{% list tabs group=instructions %}

- Интерфейс Security Deck {#cloud-sd}

  1. Перейдите в сервис [Yandex Security Deck](https://center.yandex.cloud/security/).
  1. На панели слева выберите ![alt](../../../_assets/console-icons/shield.svg) **Security Deck** → ![alt](../../../_assets/console-icons/sliders.svg) **Настройки сервиса**.
  1. Перейдите на вкладку **Коннекторы**.
  1. Слева от коннектора нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![pencil](../../../_assets/console-icons/pencil.svg) **Изменить**.
  1. В открывшемся окне измените настройки коннектора и нажмите кнопку **Сохранить**.

{% endlist %}

   
   <iframe width="560" height="315" src="https://runtime.strm.yandex.ru/player/video/vplvl5oipvkgalzcbwka?autoplay=0&mute=0" allow="autoplay; fullscreen; accelerometer; gyroscope; picture-in-picture; encrypted-media" frameborder="0" scrolling="no"></iframe>


## Отвязать коннектор от окружения {#unlink}

{% list tabs group=instructions %}

- Интерфейс Security Deck {#cloud-sd}

  1. Перейдите в сервис [Yandex Security Deck](https://center.yandex.cloud/security/).
  1. В блоке **Окружения Security Deck** справа от имени окружения нажмите ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![alt text](../../../_assets/console-icons/wrench.svg) **Настроить окружение**.
  1. Перейдите на вкладку **Ресурсы**.
  1. В блоке с именем коннектора нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![trash-bin](../../../_assets/console-icons/trash-bin.svg) **Удалить**.

{% endlist %}

## Удалить коннектор {#delete}

Перед удалением коннектора необходимо [отвязать](#unlink) его от окружения.

{% list tabs group=instructions %}

- Интерфейс Security Deck {#cloud-sd}

  1. Перейдите в сервис [Yandex Security Deck](https://center.yandex.cloud/security/).
  1. На панели слева выберите ![alt](../../../_assets/console-icons/shield.svg) **Security Deck** → ![alt](../../../_assets/console-icons/sliders.svg) **Настройки сервиса**.
  1. Перейдите на вкладку **Коннекторы**.
  1. Слева от коннектора нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![trash-bin](../../../_assets/console-icons/trash-bin.svg) **Удалить**.
  1. В открывшемся окне подтвердите удаление.

{% endlist %}