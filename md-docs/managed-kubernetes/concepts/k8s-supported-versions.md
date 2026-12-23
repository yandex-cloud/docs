[Документация Yandex Cloud](../../index.md) > [Yandex Managed Service for Kubernetes](../index.md) > [Концепции](index.md) > Поддержка версий Kubernetes

# Поддержка версий Kubernetes в Yandex Managed Service for Kubernetes

В таблице ниже приведены поддерживаемые версии Kubernetes для различных [релизных каналов](release-channels-and-updates.md) Managed Service for Kubernetes, даты релизов и сроки прекращения поддержки.

#|
|| **Версия Kubernetes**

([Даты релизов](https://kubernetes.io/releases/)) {align="center"} | **Релизный канал** {align="center"} | > | > | **Прекращение поддержки** {align="center"} ||
|| ^ | `RAPID` {align="center"} | `REGULAR` {align="center"} | `STABLE` {align="center"} | ^ ||
|| 1.36 | 12.12.2026 | — | — | — ||
|| 1.35 | 01.06.2026 | 13.07.2026 | 19.08.2026 | Q4 2027 ||
|| 1.34 | 12.12.2025 | 01.06.2026 | 02.07.2026 | Q3 2027 ||
|| 1.33 | 15.09.2025 | 01.12.2025 | 26.01.2026 | Q2 2027 ||
|| 1.32 | 22.05.2025 | 06.06.2025 | 16.06.2025 | Q1 2027 ||
|| 1.31 | 14.01.2025 | 05.02.2025 | 19.05.2025 | 28.07.2026 ||
|| 1.30 | 11.07.2024 | 01.08.2024 | 10.10.2024 | 16.02.2026 ||
|| 1.29 | 06.03.2024 | 18.04.2024 | 21.05.2024 | 05.09.2025 ||
|| 1.28 | 03.11.2023 | 28.11.2023 | 17.01.2024 | 17.03.2025 ||
|#

{% note info %}

Предполагаемый срок выхода новой версии в канале `RAPID` — квартал, следующий после даты [официального релиза стабильной версии Kubernetes](https://kubernetes.io/releases/).

{% endnote %}

{% note warning %}

Версия Kubernetes 1.37 появится в канале `RAPID` позже, чем предполагает стандартный график. Сроки прекращения поддержки версий 1.32, 1.33, 1.34 и 1.35 изменены.

{% endnote %}

### Полезные ссылки {#see-also}

* [Релизные каналы](release-channels-and-updates.md)
* [История изменений в Yandex Managed Service for Kubernetes](../release-notes.md)
* [Kubernetes Release History](https://kubernetes.io/releases/)