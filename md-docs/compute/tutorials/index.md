[Документация Yandex Cloud](../../index.md) > [Yandex Compute Cloud](../index.md) > Практические руководства > Все руководства

# Практические руководства Compute Cloud

* [Настройка синхронизации часов с помощью NTP](ntp.md)
* [Работа с группой виртуальных машин с автоматическим масштабированием](vm-autoscale/index.md)
* [Масштабирование группы виртуальных машин по расписанию](vm-scale-scheduled/index.md)
* [Автоматическое масштабирование группы виртуальных машин для обработки сообщений из очереди Yandex Message Queue](autoscale-monitoring.md)
* [Обновление группы виртуальных машин под нагрузкой](updating-under-load.md)
* [Передача логов с ВМ в Yandex Cloud Logging](vm-fluent-bit-logging.md)
* [Начало работы с Packer](packer-quickstart.md)
* [Сборка образа ВМ с набором инфраструктурных инструментов с помощью Packer](packer-custom-image.md)
* [Развертывание отказоустойчивой архитектуры с прерываемыми виртуальными машинами](nodejs-cron-restart-vm.md)
* [Привязка доменного имени к ВМ с веб-сервером](bind-domain-vm/index.md)
* [Реализация защищенной высокодоступной сетевой инфраструктуры с выделением DMZ на основе Check Point NGFW](high-accessible-dmz.md)
* [Сегментация облачной инфраструктуры с помощью решения Check Point Next-Generation Firewall](network-segmentation-checkpoint.md)
* [Настройка защищенного туннеля GRE поверх IPsec](gre-over-ipsec.md)
* [Настройка отказоустойчивой архитектуры в Yandex Cloud](fault-tolerance.md)
* [Маршрутизация через NAT-инстанс](nat-instance/index.md)
* [Создание триггера для уведомлений о потреблении, который вызывает функцию Cloud Functions для остановки ВМ](serverless-trigger-budget-vm.md)
* [Создание триггеров, которые вызывают функции Cloud Functions для остановки ВМ и отправки уведомлений в Telegram](serverless-trigger-budget-queue-vm-tg.md)
* [Создание веб-приложения на Python с использованием фреймворка Flask](flask.md)
* [Развертывание сервера Minecraft в Yandex Cloud](minecraft-server.md)
* [Автоматизация сборки образов с помощью Jenkins и Packer](jenkins.md)
* [Создание тестовых виртуальных машин через GitLab CI](test-vms-creation-via-gitlab-ci.md)
* [Высокопроизводительные вычисления (HPC) на прерываемых виртуальных машинах](hpc-on-preemptible.md)
* [Однонодовый файловый сервер](single-node-file-server/index.md)
* [Настройка SFTP-сервера на Centos 7](backup-and-archive-to-sftp.md)
* [Развертывание параллельной файловой системы GlusterFS в высокодоступном режиме](ha-regional-glusterfs.md)
* [Развертывание параллельной файловой системы GlusterFS в высокопроизводительном режиме](ha-regional-glusterfs-high-performance.md)
* [Резервное копирование в Yandex Object Storage с помощью Bacula](backup-with-bacula.md)
* [Создание балансировщика с защитой от DDoS](alb-with-ddos-protection/index.md)
* [Построение пайплайна CI/CD с использованием serverless-продуктов](ci-cd-serverless.md)
* [Создание бастионного хоста](bastion.md)
* [Реализация отказоустойчивых сценариев для сетевых виртуальных машин](route-switcher.md)
* [Создание туннеля между двумя подсетями при помощи OpenVPN Access Server](site-to-site-openvpn.md)
* [Создание сервера MLFlow для логирования экспериментов и артефактов](mlflow-datasphere.md)
* [Развертывание GitLab Runner на виртуальной машине Compute Cloud](install-gitlab-runner.md)
* [Создание внешней таблицы на базе таблицы из бакета Yandex Object Storage с помощью конфигурационного файла](mgp-config-server-for-s3.md)
* [Организация сетевой связности между подсетями Yandex BareMetal и Yandex Virtual Private Cloud с помощью Yandex Cloud Interconnect](bm-vrf-and-vpc-interconnect.md)
* [Работа со снапшотами в Yandex Managed Service for Kubernetes](pvc-snapshot-restore.md)
* [Доставка USB-устройств на виртуальную машину или сервер BareMetal](usb-over-ip.md)
* [Развертывание Nextcloud в Yandex Cloud](integrate-nextcloud/index.md)
* [Запуск Docker-образа на виртуальной машине с помощью Yandex Cloud Registry](docker-cloud-registry.md)
* [Развертывание пользовательского (self-hosted) процессора Sourcecraft на виртуальной машине Yandex Compute Cloud](self-hosted-worker-sourcecraft.md)

## Container Optimized Image {#coi}

* [Создание ВМ с Container Optimized Image](vm-create.md)
* [Создание ВМ с Container Optimized Image и дополнительным томом для Docker-контейнера](vm-create-with-second-disk.md)
* [Создание ВМ с Container Optimized Image и несколькими Docker-контейнерами](docker-compose.md)
* [Изменить ВМ с Container Optimized Image](vm-update.md)
* [Создание группы ВМ с Container Optimized Image](ig-create.md)
* [Создание группы виртуальных машин с Container Optimized Image и несколькими Docker-контейнерами](ig-with-containers.md) 
* [Создание ВМ и группы ВМ с Container Optimized Image с помощью Terraform](coi-with-terraform.md)

## Продукты Microsoft в Yandex Cloud {#microsoft}

* [Безопасная передача пароля в скрипт инициализации](secure-password-script/index.md)
* [Развертывание Active Directory](active-directory.md)
* [Развертывание Microsoft Exchange](exchange.md)
* [Развертывание Microsoft Remote Desktop Services](rds.md)
* [Развертывание группы доступности Always On с внутренним сетевым балансировщиком](mssql-alwayson-lb.md)
* [Развертывание Remote Desktop Gateway](rds-gw.md)

## GPU {#gpu}

* [Запуск языковой модели DeepSeek-R1 в кластере GPU Yandex Compute Cloud](gpu-cluster-deepseek.md)
* [Запуск библиотеки vLLM с языковой моделью Gemma 3 на виртуальной машине с GPU в Yandex Compute Cloud](vllm-gemma-gpu.md)