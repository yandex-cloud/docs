---
alternate:
  - href: ru/datasphere/operations/user-images.md
    type: text/markdown
    title: Markdown version
---
# Работа с Docker-образами

Вы можете настроить окружение для выполнения вашего кода, используя [Docker-образы](../concepts/docker.md).

{{ ml-platform-full-name }} позволяет создавать репозитории Docker-образов в проекте, а также выбирать образ для проекта. Выбранный образ будет использоваться при запуске кода во всех ноутбуках проекта.

## Создать Docker-образ {#create}

1. {% include [find project](../../_includes/datasphere/ui-find-project.md) %}
1. В правом верхнем углу нажмите **Создать ресурс**. Во всплывающем окне выберите **Docker-образ**.
1. Выберите расположение Docker-образа:

   {% list tabs %}
   
   - {{ container-registry-name }}
   
     Образ будет собран в реестре [{{ container-registry-full-name }}](../../container-registry/). Запуск проекта с образом из реестра зависит от размера образа и занимает больше времени. Образ из реестра нельзя [опубликовать](#share) в сообществе.
   
     Для сборки образа в {{ container-registry-name }} администратор сообщества должен указать нужный реестр в [настройках сообщества](./community/manage-community-config.md) и включить [сервисного агента](./community/create-ssa.md).
   
     Заполните поля:

     * **Тег** — имя и тег образа в формате `<имя>:<тег>`, например `tensorflow:1.0.0`.
     * **Точка монтирования хранилища проекта** — путь к директории, содержимое которой необходимо иметь в контексте сборки Docker-образа. Все содержимое этой директории будет занимать место на диске для сборки образа. `.` — корневая директория.
     * **Описание** — описание Docker-образа.
     * **Шаблон Docker-образа** — шаблон с минимальным набором инструкций для сборки рабочего Docker-образа с выбранной версией Python.
     * **Файл Docker** — набор инструкций для создания Docker-образа.

       Отредактируйте содержимое поля. Например, следующий код создаст Docker-образ с `python_3_8` на основе оригинального образа TensorFlow:
 
       ```bash
       FROM tensorflow/tensorflow:2.7.0-gpu
 
       RUN set -e \
         && useradd -ms /bin/bash --uid 1000 jupyter \
         && pip install --no-cache-dir --upgrade pip \
         && pip install --no-cache-dir nptyping==1.4.4 pandas==1.4.1 opencv-python-headless==4.5.5.62 scikit-learn==1.0.2 \
         && ln -s /usr/bin/python3 /usr/local/bin/python3
       ```
   
   - {{ ml-platform-name }}
   
     Docker-образ будет собран и оптимизирован для использования в проектах {{ ml-platform-name }}. Такой Docker-образ можно [опубликовать](#share) в сообществе. Ресурс будет размещен в выделенном хранилище, которое [тарифицируется](../pricing.md#storage) отдельно.

     Заполните поля:

     * **Размер диска, ГБ** — желаемый размер хранилища в ГБ.
     * **Имя образа** — имя образа, например `tensorflow`.
     * **Тег** — тег образа, например `1.0.0`.
     * **Точка монтирования хранилища проекта** — путь внутри проекта, где будет размещаться созданный Docker-образ; `.` — корневая директория.
     * **Описание** — описание Docker-образа.
     * **Шаблон Docker-образа** — шаблон скрипта для установки Python.
     * **Файл Docker** — набор инструкций для создания Docker-образа.

       Отредактируйте содержимое поля. Например, следующий код создаст Docker-образ с `python_3_8` на основе оригинального образа TensorFlow:
 
       ```bash
       FROM tensorflow/tensorflow:2.7.0-gpu
 
       RUN set -e \
         && useradd -ms /bin/bash --uid 1000 jupyter \
         && pip install --no-cache-dir --upgrade pip \
         && pip install --no-cache-dir nptyping==1.4.4 pandas==1.4.1 opencv-python-headless==4.5.5.62 scikit-learn==1.0.2 \
         && ln -s /usr/bin/python3 /usr/local/bin/python3
       ```
   
   {% endlist %}

1. (Опционально) Активируйте опцию **Данные для аутентификации** и укажите логин и пароль от аккаунта на Docker Hub.

1. Нажмите **Собрать**.

    Будет создан Docker-образ с пакетами библиотеки TensorFlow для использования GPU в расчетах.

1. {% include [find project](../../_includes/datasphere/ui-find-project.md) %}
1. В блоке **Ресурсы проекта** выберите ![docker](../../_assets/console-icons/logo-docker.svg) **Docker-образ**.

{% include [Docker hub limits](../../_includes/datasphere/dockerhub-limits.md) %}

## Применить Docker-образ для проекта {#set}

1. {% include [find project](../../_includes/datasphere/ui-find-project.md) %}
1. В блоке **Ресурсы проекта** выберите ![docker](../../_assets/console-icons/logo-docker.svg) **Docker-образ**.
1. Напротив нужного образа нажмите ![Options](../../_assets/console-icons/ellipsis.svg) и выберите ![Apply](../../_assets/console-icons/circle-check-fill.svg) **Активировать**.
1. Откройте проект в {{ jlab }}Lab и дождитесь окончания загрузки.
1. Откройте вкладку с ноутбуком и убедитесь, что окружение пользовательского образа доступно в вашем проекте. Например, для образа TensorFlow создайте и запустите ячейку со следующим кодом:

    ```bash
    import tensorflow as tf
    tf.config.list_physical_devices('GPU')
    ```
1. Выберите конфигурацию ВМ. Например, для запуска образа TensorFlow выберите конфигурацию с GPU g1.1. В виджете ВМ в поле **Окружение** должно быть указано полное имя образа.

    Результат:

    ```bash
    ...
    [PhysicalDevice(name='/physical_device:GPU:0', device_type='GPU')]
    ```

Чтобы вернуться к окружению по умолчанию:
1. {% include [find project](../../_includes/datasphere/ui-find-project.md) %}
1. В блоке **Ресурсы проекта** выберите ![docker](../../_assets/console-icons/logo-docker.svg) **Docker-образ**.
1. Напротив образа по умолчанию нажмите ![Options](../../_assets/console-icons/ellipsis.svg) и выберите ![Apply](../../_assets/console-icons/circle-check-fill.svg) **Активировать**.

## Поделиться Docker-образом {#share}

Поделиться Docker-образом в сообществе может только администратор сообщества, и только если образ был размещен в {{ ml-platform-name }}.

Подробнее о ролях, действующих в {{ ml-platform-name }}, читайте в разделе [{#T}](../../datasphere/security/index.md).

1. {% include [find project](../../_includes/datasphere/ui-find-project.md) %}
1. В блоке **Ресурсы проекта** нажмите ![docker](../../_assets/console-icons/logo-docker.svg) **Docker-образ**.
1. Выберите нужный образ в списке.
1. Перейдите на вкладку **Доступ**.
1. Включите опцию видимости напротив названия сообщества, в котором нужно поделиться Docker-образом.

Чтобы Docker-образ стал доступен для работы в другом проекте, администратор проекта должен [добавить](./projects/use-shared-resource.md) его на вкладке **Доступные**.

## Удалить Docker-образ {#delete}

Нельзя удалить Docker-образ, если он доступен для всего сообщества.

1. {% include [find project](../../_includes/datasphere/ui-find-project.md) %}
1. В блоке **Ресурсы проекта** нажмите ![docker](../../_assets/console-icons/logo-docker.svg) **Docker-образ**.
1. В списке Docker-образов выберите тот, который хотите удалить.
1. Нажмите ![options](../../_assets/console-icons/ellipsis.svg) и выберите **Удалить**.
1. Нажмите **Подтвердить**.

Отобразится сообщение о том, что ресурс удален.

{% include [deletion-time](../../_includes/datasphere/deletion-time.md) %}
