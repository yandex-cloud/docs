---
title: Правила тарификации для {{ kms-full-name }}
description: В статье содержатся правила тарификации сервиса {{ kms-name }}.
editable: false
alternate:
  - href: ru/kms/pricing.md
    type: text/markdown
    title: Markdown version
---

# Правила тарификации для {{ kms-name }}

{% note tip %}


Для точного расчета стоимости выберите нужный калькулятор:

* [симметричное шифрование](https://yandex.cloud/ru/prices?state=143214c6d306#calculator),
* [ассиметричное шифрование](https://yandex.cloud/ru/prices?state=f4147c7925d1#calculator), 
* [ассиметричная подпись](https://yandex.cloud/ru/prices?state=80d5cab43182#calculator).





{% endnote %}

{% include [link-to-price-list](../_includes/pricing/link-to-price-list.md) %}


{% include [vat](../_includes/vat.md) %}

{% include [payg-model](../_includes/payg-model.md) %}

Стоимость использования {{ kms-name }} складывается из:

* Количества активных версий ключа — версий в статусе `Active` и `Scheduled For Destruction`.

  {% note alert %}

  После удаления ключа все его версии продолжают тарифицироваться в течение 3 дней [согласно процедуре удаления](operations/key.md#delete).

  {% endnote %}

* Числа выполненных криптографических операций ([encrypt](api-ref/SymmetricCrypto/encrypt.md), [decrypt](api-ref/SymmetricCrypto/decrypt.md), [reEncrypt](api-ref/SymmetricCrypto/reEncrypt.md), [generateDataKey](api-ref/SymmetricCrypto/generateDataKey.md)).


## Цены для региона Россия {#prices}



{% include [pricing-diff-regions](../_includes/pricing-diff-regions.md) %}



<MDX>
  <Calculator
    services={['kms']} collapsible
  />
</MDX>


<MDX>
  <PriceList
    serviceIds={['{{ pcs|kms }}']}
    excludeSkuIds={['{{ pc|kms.api.v1.generatedatakey }}', '{{ pc|kms.api.v1.hsm.encryptdecrypt }}']}
    installationCode="ru"
    currency="RUB"
  />
</MDX>




## Примеры расчета стоимости

В приведенных примерах цена за месяц использования указывается для справки из расчета 720 часов в месяц. 

### Симметричное шифрование {#symmetric}


{% list tabs group=pricing %}

- Расчет в рублях {#prices-rub}

  {% include [rub-symmetric](../_pricing_examples/kms/rub-symmetric.md) %}

- Расчет в тенге {#prices-kzt}

  {% include [kzt-symmetric](../_pricing_examples/kms/kzt-symmetric.md) %}

{% endlist %}




### Асимметричное шифрование {#asymmetric}


{% list tabs group=pricing %}

- Расчет в рублях {#prices-rub}

  {% include [rub-asymmetric](../_pricing_examples/kms/rub-asymmetric.md) %}

- Расчет в тенге {#prices-kzt}

  {% include [kzt-asymmetric](../_pricing_examples/kms/kzt-asymmetric.md) %}

{% endlist %}



