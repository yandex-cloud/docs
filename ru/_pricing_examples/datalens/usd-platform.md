#|
|| **Статья расходов** | **Расчет за месяц** | **Стоимость** ||
|| Рабочее место BI-системы | Одно рабочее место на экземпляр {{ datalens-name }} не тарифицируется | {% calc [currency=USD] 0 %} ||
|| Кластер {{ TR }}, 8 vCPU и 32 ГБ RAM | (8 × {% calc [currency=USD] 1,64 / 122 %} + 32 × {% calc [currency=USD] 0,44 / 122 %}) × {% calc 30 × 24 %} | {% calc [currency=USD] (8 × 1,64 + 32 × 0,44) × 30 × 24 / 122 %} ||
|| Кластер {{ SPRK }}, 4 vCPU и 16 ГБ RAM | (4 × {% calc [currency=USD] 1,64 / 122 %} + 16 × {% calc [currency=USD] 0,44 / 122 %}) × {% calc 30 × 24 %} | {% calc [currency=USD] (4 × 1,64 + 16 × 0,44) × 30 × 24 / 122 %} ||
|| Хранение 100 ГБ в {{ objstorage-name }} по стандартному тарифу | (100 − 1) × {{ sku|USD|storage.bucket.used_space.standard|pricingRate.720|month|string }} | {% calc [currency=USD] (100 - 1) × {{ sku|USD|storage.bucket.used_space.standard|pricingRate.720|month|number }} %} ||
|| [Операции S3]({{ link-docs }}/storage/pricing#prices-operations) по стандартному тарифу | {% calc [currency=USD] (45,53 + 13,66 + 8,58 + 7,80) / 122 %} × 30 | {% calc [currency=USD] (45,53 + 13,66 + 8,58 + 7,80) × 30 / 122 %} ||
|| Один [NAT-шлюз]({{ link-docs }}/vpc/pricing#nat-gateways) | {% calc [currency=USD] {{ sku|USD|vpc.gateway.shared_egress_gateway.v1|number }} × 24 %} × 30 | {% calc [currency=USD] {{ sku|USD|vpc.gateway.shared_egress_gateway.v1|number }} × 24 × 30 %} ||
|| Запись логов в {{ monium-name }} | {% calc [currency=USD] 0,57 / 122 %} × 30 | {% calc [currency=USD] 0,57 × 30 / 122 %} ||
|| [Исходящий трафик]({{ link-docs }}/storage/pricing#prices-traffic) из {{ objstorage-name }} в интернет | Первые 100 ГБ в месяц не тарифицируются | {% calc [currency=USD] 0 %} ||
|#

В [стандартном хранилище]({{ link-docs }}/storage/pricing#standard-storage) первый гигабайт за месяц не тарифицируется. Из 100 ГБ оплачиваются {% calc 100 - 1 %} ГБ. Объем данных в бакете не относится к хранилищу рабочего пространства на SSD.

Для оценки расходов на операции S3 возьмем данные биллинга за один день. Предположим, что начислено {% calc [currency=USD] 45,53 / 122 %} за `GET`, {% calc [currency=USD] 13,66 / 122 %} за `HEAD`, {% calc [currency=USD] 8,58 / 122 %} за `PUT` и {% calc [currency=USD] 7,80 / 122 %} за `LIST`.

При такой же ежедневной нагрузке расходы на операции S3 составят {% calc [currency=USD] (45,53 + 13,66 + 8,58 + 7,80) / 122 %} за день и {% calc [currency=USD] (45,53 + 13,66 + 8,58 + 7,80) × 30 / 122 %} за 30 дней. Поскольку мы используем суммы из биллинга, повторно вычитать бесплатные операции не нужно.

В примере NAT-шлюз работает 24 часа в сутки по тарифу {{ sku|USD|vpc.gateway.shared_egress_gateway.v1|string }} в час. Расходы на запись логов в {{ monium-name }} оценим по данным биллинга за один день.

**Итого за 30 дней — {% calc [currency=USD] ((8 + 4) × 1,64 + (32 + 16) × 0,44) × 30 × 24 / 122 + (100 - 1) × {{ sku|USD|storage.bucket.used_space.standard|pricingRate.720|month|number }} + (45,53 + 13,66 + 8,58 + 7,80 + 0,57) × 30 / 122 + {{ sku|USD|vpc.gateway.shared_egress_gateway.v1|number }} × 24 × 30 %}**

Из них {% calc [currency=USD] ((8 + 4) × 1,64 + (32 + 16) × 0,44) × 30 × 24 / 122 %} — плата за вычислительные ресурсы кластеров. В расчет не входят рабочие пространства и диски узлов. При другом количестве рабочих мест, масштабировании или остановке кластеров стоимость может измениться.
