---
title: Управлять результатами регулярного сканирования в {{ dspm-name }}
description: Следуя данной инструкции, вы узнаете об операциях, которые можно выполнить с результатами сканирования в модуле {{ dspm-name }} сервиса {{ sd-full-name }}.
alternate:
  - href: ru/security-deck/operations/dspm/work-with-results.md
    type: text/markdown
    title: Markdown version
---

# Управлять результатами регулярного сканирования в {{ dspm-name }}

{% include [note-interface-v1](../../../_includes/security-deck/note-interface-v1.md) %}

После завершения [регулярного сканирования](../../concepts/dspm.md#scanning) в Интерфейсе v1.0 доступны следующие операции с его результатами:

* [просмотр](#view);
* [скачивание](#download);
* [экспорт](#export);
* [просмотр ошибок](#errors);
* [удаление](#delete).

{% note tip %}

Если вы запускали сканирование бакета в интерфейсе {{ objstorage-full-name }}, вы можете [работать](../../../storage/operations/buckets/sensitive-data-search.md#view) с результатами сканирования напрямую в интерфейсе {{ objstorage-full-name }}.

{% endnote %}


## Посмотреть результаты сканирования {#view}

{% list tabs group=instructions %}

- Интерфейс v1.0 {#cloud-sd-v1}

  1. Перейдите в сервис [{{ sd-full-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![alt](../../../_assets/console-icons/shield.svg) **{{ ui-key.yacloud_org.security-center.overview.title_security-deck }}** → ![Database-Magnifier](../../../_assets/console-icons/database-magnifier.svg) **{{ ui-key.yacloud_org.security-center.label_dspm }}**.
  1. Рядом с названием модуля **{{ ui-key.yacloud_org.security-center.dspm.label_dspm }}** выберите `{{ ui-key.yacloud_org.security.dspm.DspmPageLayout.title_prefix_iWUEX }}{{ ui-key.yacloud_org.security.dspm.DspmPageLayout.title_dspm_xm8pa }}` и перейдите на вкладку **{{ ui-key.yacloud_org.security-center.dspm.title_scans }}**.
  1. Выберите сканирование.
  1. На вкладке **{{ ui-key.yacloud_org.security-center.dspm.scan_results-title }}** отобразятся чувствительные данные, если они были найдены при сканировании. Информация о каждом найденном объекте представлена в следующих столбцах:

     * `{{ ui-key.yacloud_org.dspm.scan.label_data-type }}` — категория поиска, к которой принадлежат данные. Например, `FULL-NAME-RU-ML` — полное имя.
     * `{{ ui-key.yacloud_org.dspm.scan.label_found-occurrence }}` — чувствительные данные, которые удалось найти.
     * `{{ ui-key.yacloud_org.dspm.scan.scan-issue_data-source }}` — имя источника данных;
     * `{{ ui-key.yacloud_org.dspm.scan.results_resource-name }}` — имя ресурса, в котором были найдены данные;
     * `{{ ui-key.yacloud_org.dspm.scan.scan-issue_object-path }}` — путь до файла, в котором были найдены данные.

     Информацию о найденных чувствительных данных также можно получить, выбрав ![alerts](../../../_assets/security-deck/alerts.svg) **{{ ui-key.yacloud_org.security-center.label_alerts }}** на панели слева.

{% endlist %}

## Скачать результаты сканирования {#download}

{% include [download-scan-intro](../../../_includes/security-deck/download-scan-intro.md) %}

{% list tabs group=instructions %}

- Интерфейс v1.0 {#cloud-sd-v1}

  1. Перейдите в сервис [{{ sd-full-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![alt](../../../_assets/console-icons/shield.svg) **{{ ui-key.yacloud_org.security-center.overview.title_security-deck }}** → ![Database-Magnifier](../../../_assets/console-icons/database-magnifier.svg) **{{ ui-key.yacloud_org.security-center.label_dspm }}**.
  1. Рядом с названием модуля **{{ ui-key.yacloud_org.security-center.dspm.label_dspm }}** выберите `{{ ui-key.yacloud_org.security.dspm.DspmPageLayout.title_prefix_iWUEX }}{{ ui-key.yacloud_org.security.dspm.DspmPageLayout.title_dspm_xm8pa }}` и перейдите на вкладку **{{ ui-key.yacloud_org.security-center.dspm.title_scans }}**.
  1. Справа от сканирования нажмите ![image](../../../_assets/console-icons/ellipsis.svg) и выберите ![image](../../../_assets/console-icons/arrow-shape-down-to-line.svg) **{{ ui-key.yacloud_org.dspm.scan.action_download-results }}**.

     Вы также можете перейти на страницу сканирования, нажать **{{ ui-key.yacloud_org.common.more }}** ![image](../../../_assets/console-icons/chevron-down.svg) и выбрать ![image](../../../_assets/console-icons/arrow-shape-down-to-line.svg) **{{ ui-key.yacloud_org.dspm.scan.action_download-results }}**.

  1. В поле **{{ ui-key.yacloud_components.security.dspm.header_scan_result_sensitive_data }}** укажите, как отображать имена, контактные данные и другую личную информацию.
  1. Нажмите **{{ ui-key.yacloud_components.security.dspm.action_button_apply }}**.

{% endlist %}

## Экспортировать результаты сканирования {#export}

{% include [export-scan-intro](../../../_includes/security-deck/export-scan-intro.md) %}

{% list tabs group=instructions %}

- Интерфейс v1.0 {#cloud-sd-v1}

  1. Перейдите в сервис [{{ sd-full-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![alt](../../../_assets/console-icons/shield.svg) **{{ ui-key.yacloud_org.security-center.overview.title_security-deck }}** → ![Database-Magnifier](../../../_assets/console-icons/database-magnifier.svg) **{{ ui-key.yacloud_org.security-center.label_dspm }}**.
  1. Рядом с названием модуля **{{ ui-key.yacloud_org.security-center.dspm.label_dspm }}** выберите `{{ ui-key.yacloud_org.security.dspm.DspmPageLayout.title_prefix_iWUEX }}{{ ui-key.yacloud_org.security.dspm.DspmPageLayout.title_dspm_xm8pa }}` и перейдите на вкладку **{{ ui-key.yacloud_org.security-center.dspm.title_scans }}**.
  1. Справа от сканирования нажмите ![image](../../../_assets/console-icons/ellipsis.svg) и выберите ![image](../../../_assets/console-icons/folder-arrow-up-in.svg) **{{ ui-key.yacloud_org.dspm.scan.action_export-results }}**.

     Вы также можете перейти на страницу сканирования, нажать **{{ ui-key.yacloud_org.common.more }}** ![image](../../../_assets/console-icons/chevron-down.svg) и выбрать ![image](../../../_assets/console-icons/folder-arrow-up-in.svg) **{{ ui-key.yacloud_org.dspm.scan.action_export-results }}**.

  1. В открывшемся окне задайте настройки экспорта:
  
     * В поле **{{ ui-key.yacloud_components.security.dspm.label_field_bucket }}** выберите бакет, в котором будут сохранены результаты.
     * В поле **Путь в бакете** задайте [префикс](../../../storage/concepts/object.md#folder) объекта, в который будут сохранены результаты.
     * В поле **{{ ui-key.yacloud_components.security.dspm.field_file_name }}** задайте имя файла, в который будут сохранены результаты. Файлу будет автоматически присвоено расширение `.csv`.
     * В поле **{{ ui-key.yacloud_components.security.dspm.field_service_account }}** выберите сервисный аккаунт, которому назначены [роли](../../../iam/concepts/access-control/roles.md) `storage.uploader` на выбранный бакет и `kms.keys.encrypter` на [ключ шифрования](../../../kms/concepts/key.md), если бакет [зашифрован](../../../storage/concepts/encryption.md).
     * Нажмите кнопку **{{ ui-key.yacloud_components.security.dspm.action_export_with_validation }}**, чтобы экспортировать результаты с проверкой параметров.

       Если у выбранного сервисного аккаунта окажется недостаточно прав для выполнения операции, на вкладке **{{ ui-key.yacloud_components.security.dspm.tab_issues_title }}** отобразится информация об этом.

       Разверните блок с информацией об отсутствующих ролях, выберите сервисный аккаунт и нажмите ![list-check](../../../_assets/console-icons/list-check.svg) **{{ ui-key.yacloud_org.security.dspm.ScanForm.table_action_assign_roles_bw4am }}**, чтобы предоставить этому сервисному аккаунту недостающие права. Затем повторно нажмите кнопку **{{ ui-key.yacloud_components.security.dspm.action_export_with_validation }}**.

     Вы также можете экспортировать результаты без проверки параметров, нажав кнопку **{{ ui-key.yacloud_components.security.dspm.action_button_export_without_validation }}**. Если у выбранного сервисного аккаунта окажется недостаточно прав для выполнения операции, вы увидите ошибку.

{% endlist %}

## Посмотреть ошибки сканирования {#errors}

{% list tabs group=instructions %}

- Интерфейс v1.0 {#cloud-sd-v1}

  1. Перейдите в сервис [{{ sd-full-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![alt](../../../_assets/console-icons/shield.svg) **{{ ui-key.yacloud_org.security-center.overview.title_security-deck }}** → ![Database-Magnifier](../../../_assets/console-icons/database-magnifier.svg) **{{ ui-key.yacloud_org.security-center.label_dspm }}**.
  1. Рядом с названием модуля **{{ ui-key.yacloud_org.security-center.dspm.label_dspm }}** выберите `{{ ui-key.yacloud_org.security.dspm.DspmPageLayout.title_prefix_iWUEX }}{{ ui-key.yacloud_org.security.dspm.DspmPageLayout.title_dspm_xm8pa }}` и перейдите на вкладку **{{ ui-key.yacloud_org.security-center.dspm.title_scans }}**.
  1. Выберите сканирование и перейдите на вкладку **{{ ui-key.yacloud_org.security-center.dspm.scan-issues-title }}**.

     Информацию об ошибках сканирования также можно получить, выбрав ![alerts](../../../_assets/security-deck/alerts.svg) **{{ ui-key.yacloud_org.security-center.label_alerts }}** на панели слева.

  Подробнее про ошибки сканирования на странице [{#T}](../../diagnostics/dspm-diagnostics.md).

{% endlist %}

{% include [errors-scan-outro](../../../_includes/security-deck/errors-scan-outro.md) %}

## Удалить результаты сканирования {#delete}

{% list tabs group=instructions %}

- Интерфейс v1.0 {#cloud-sd-v1}

  1. Перейдите в сервис [{{ sd-full-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![alt](../../../_assets/console-icons/shield.svg) **{{ ui-key.yacloud_org.security-center.overview.title_security-deck }}** → ![Database-Magnifier](../../../_assets/console-icons/database-magnifier.svg) **{{ ui-key.yacloud_org.security-center.label_dspm }}**.
  1. Рядом с названием модуля **{{ ui-key.yacloud_org.security-center.dspm.label_dspm }}** выберите `{{ ui-key.yacloud_org.security.dspm.DspmPageLayout.title_prefix_iWUEX }}{{ ui-key.yacloud_org.security.dspm.DspmPageLayout.title_dspm_xm8pa }}` и перейдите на вкладку **{{ ui-key.yacloud_org.security-center.dspm.title_scans }}**.
  1. Справа от сканирования нажмите ![image](../../../_assets/console-icons/ellipsis.svg) и выберите ![image](../../../_assets/console-icons/trash-bin.svg) **{{ ui-key.yacloud.common.delete }}**.

     Вы также можете перейти на страницу сканирования, нажать **{{ ui-key.yacloud_org.common.more }}** ![image](../../../_assets/console-icons/chevron-down.svg) и выбрать ![image](../../../_assets/console-icons/trash-bin.svg) **{{ ui-key.yacloud.common.delete }}**.

  1. В открывшемся окне подтвердите удаление.

{% endlist %}