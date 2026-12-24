#|
|| **Статья расходов** | **Расчет за месяц** | **Стоимость** ||
|| Рабочее место BI-системы | Одно рабочее место на экземпляр {{ datalens-name }} не тарифицируется | {% calc [currency=RUB] 0 %} ||
|| Кластер {{ TR }}, 8 vCPU и 32 ГБ RAM | (8 × 1,64 ₽ + 32 × 0,44 ₽) × {% calc 30 × 24 %} | {% calc [currency=RUB] (8 × 1,64 + 32 × 0,44) × 30 × 24 %} ||
|| Кластер {{ SPRK }}, 4 vCPU и 16 ГБ RAM | (4 × 1,64 ₽ + 16 × 0,44 ₽) × {% calc 30 × 24 %} | {% calc [currency=RUB] (4 × 1,64 + 16 × 0,44) × 30 × 24 %} ||
|| Хранение 100 ГБ в {{ objstorage-name }} по стандартному тарифу | (100 − 1) × {{ sku|RUB|storage.bucket.used_space.standard|pricingRate.720|month|string }} | {% calc [currency=RUB] (100 - 1) × {{ sku|RUB|storage.bucket.used_space.standard|pricingRate.720|month|number }} %} ||
|| [Операции S3]({{ link-docs }}/storage/pricing#prices-operations) по стандартному тарифу | {% calc [currency=RUB] 45,53 + 13,66 + 8,58 + 7,80 %} × 30 | {% calc [currency=RUB] (45,53 + 13,66 + 8,58 + 7,80) × 30 %} ||
|| Один [NAT-шлюз]({{ link-docs }}/vpc/pricing#nat-gateways) | {% calc [currency=RUB] {{ sku|RUB|vpc.gateway.shared_egress_gateway.v1|number }} × 24 %} × 30 | {% calc [currency=RUB] {{ sku|RUB|vpc.gateway.shared_egress_gateway.v1|number }} × 24 × 30 %} ||
|| Запись логов в {{ monium-name }} | 0,57 ₽ × 30 | {% calc [currency=RUB] 0,57 × 30 %} ||
|| [Исходящий трафик]({{ link-docs }}/storage/pricing#prices-traffic) из {{ objstorage-name }} в интернет | Первые 100 ГБ в месяц не тарифицируются | {% calc [currency=RUB] 0 %} ||
|#

В [стандартном хранилище]({{ link-docs }}/storage/pricing#standard-storage) первый гигабайт за месяц не тарифицируется. Из 100 ГБ оплачиваются {% calc 100 - 1 %} ГБ. Объем данных в бакете не относится к хранилищу рабочего пространства на SSD.

Для оценки расходов на операции S3 возьмем стоимость операций за один день по данным биллинга. Предположим, что за операции `GET` начислено 45,53 ₽, за `HEAD` — 13,66 ₽, за `PUT` — 8,58 ₽, за `LIST` — 7,80 ₽. Всего за день — {% calc [currency=RUB] 45,53 + 13,66 + 8,58 + 7,80 %}. При такой же ежедневной нагрузке за 30 дней получится {% calc [currency=RUB] (45,53 + 13,66 + 8,58 + 7,80) × 30 %}. Поскольку мы используем суммы из биллинга, повторно вычитать бесплатные операции не нужно.

В примере NAT-шлюз работает 24 часа в сутки по тарифу {{ sku|RUB|vpc.gateway.shared_egress_gateway.v1|string }} в час. Расходы на запись логов в {{ monium-name }} оценим по данным биллинга за один день.

**Итого за 30 дней — {% calc [currency=RUB] ((8 + 4) × 1,64 + (32 + 16) × 0,44) × 30 × 24 + (100 - 1) × {{ sku|RUB|storage.bucket.used_space.standard|pricingRate.720|month|number }} + (45,53 + 13,66 + 8,58 + 7,80 + 0,57) × 30 + {{ sku|RUB|vpc.gateway.shared_egress_gateway.v1|number }} × 24 × 30 %}**, из них {% calc [currency=RUB] ((8 + 4) × 1,64 + (32 + 16) × 0,44) × 30 × 24 %} за вычислительные ресурсы кластеров. В расчет не входят рабочие пространства и диски узлов. При другом количестве рабочих мест, масштабировании или остановке кластеров стоимость может измениться.
