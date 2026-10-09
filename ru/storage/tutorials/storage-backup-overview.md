---
title: Резервное копирование в {{ objstorage-full-name }}
description: На странице представлен список практических руководств о резервном копировании в {{ objstorage-name }}.
canonical: '{{ link-docs }}/tutorials/archive/storage-backup-overview'
alternate:
  - href: ru/storage/tutorials/storage-backup-overview.md
    type: text/markdown
    title: Markdown version
---

# Резервное копирование

С помощью {{ objstorage-name }} вы можете организовать автоматическое [резервное копирование](../concepts/backup.md) и восстановление данных. Для этого доступны разные сервисы и командные утилиты. Выберите подходящее руководство и следуйте инструкциям.

* [Резервное копирование с помощью AWS S3 Sync](./storage-backup-aws-s3-sync.md)
* [Резервное копирование с помощью rclone](./storage-backup-rclone.md)
* [Резервное копирование с помощью GeeseFS](./storage-backup-geesefs.md)
* [Резервное копирование с помощью CloudBerry Desktop Backup](./object-storage-cloudberry.md)
* [Резервное копирование с помощью Duplicati](./object-storage-duplicati.md)
* [Резервное копирование с помощью Bacula](./backup-with-bacula.md)
* [Резервное копирование с помощью Veritas Backup Exec](./object-storage-veritas.md)
* [Резервное копирование с помощью Veeam Backup](./backup-with-veeam.md)
* [Резервное копирование кластера {{ managed-k8s-name }}](./kubernetes-backup.md)

Чтобы защитить версии резервных копий от удаления и перезаписи, настройте блокировки по руководству [{#T}](storage-backup-object-lock.md).
