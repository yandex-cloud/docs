# Migrating DNS zones from Yandex 360 to {{ dns-full-name }}

If your domain is delegated to Yandex 360 and your services are hosted in {{ yandex-cloud }}, you can transfer domain control to {{ yandex-cloud }} DNS servers and migrate DNS zones to {{ dns-full-name }} for more convenience. {{ dns-full-name }} is closely integrated with other {{ yandex-cloud }} services (such as [{{ compute-full-name }}](../../dns/concepts/compute-integration.md)).

To migrate DNS zones from Yandex 360 to {{ dns-full-name }}:
1. [Delegate your domain](#domain-delegate).
1. [Transfer records](#yaconnect-records-move).

## Delegate the domain name {#domain-delegate}

Before transferring DNS zones to {{ dns-full-name }}, you need to delegate your domain to {{ yandex-cloud }} servers. To do this, specify the addresses of the {{ yandex-cloud }} name servers in the `NS` records of your registrar:

* `ns1.{{ dns-ns-host-sld }}.`
* `ns2.{{ dns-ns-host-sld }}.`

## Transfer records {#yaconnect-records-move}

You can only move your domain's DNS records from Yandex 360 to {{ dns-full-name }} manually.

Before that, create a [public DNS zone](../../dns/operations/zone-create-public.md) for your domain's DNS records.

{% list tabs %}

- A, AAAA, CNAME, NS

  1. [Create a new record](../../dns/operations/resource-record-create.md) of the appropriate type.
  1. In the **{{ ui-key.yacloud.dns.label_records }}** field, enter the value of the Yandex 360 record to transfer in the original format.
  1. In the **{{ ui-key.yacloud.dns.label_form-ttl }}** field, enter the value of the TTL parameter from Yandex 360.

  Here is an example:

  #|
  ||
  Yandex 360
  |
  {{ dns-name }}
  ||
  ||
  **Record type**: `CNAME`
  **Record value**: `mail.yandex.net.`
  **TTL**: `600`
  |
  **{{ ui-key.yacloud.common.type }}**: `CNAME`
  **{{ ui-key.yacloud.dns.label_records }}**: `mail.yandex.net.`
  **{{ ui-key.yacloud.dns.label_form-ttl }}**: `600`
  ||
  |#

- MX

  1. [Create a new MX record](../../dns/operations/resource-record-create.md).
  1. In the **{{ ui-key.yacloud.dns.label_records }}** field, specify the propeties of the Yandex 360 MX record for transfer in this format: `<priority> <record value>`.
  1. In the **{{ ui-key.yacloud.dns.label_form-ttl }}** field, enter the value of the TTL parameter from Yandex 360.

  Here is an example:

  #|
  ||
  Yandex 360
  |
  {{ dns-name }}
  ||
  ||
  **Record type**: `MX`
  **Record value**: `mx.yandex.net.`
  **Priority**: `10`
  **TTL**: `21600`
  |
  **{{ ui-key.yacloud.common.type }}**: `MX`
  **{{ ui-key.yacloud.dns.label_records }}**: `10 mx.yandex.net.`
  **{{ ui-key.yacloud.dns.label_form-ttl }}**: `21600`
  ||
  |#

- TXT
  
  1. [Create a new TXT record](../../dns/operations/resource-record-create.md).
  1. In the **{{ ui-key.yacloud.dns.label_records }}** field, specify the properties of the Yandex 360 TXT record for transfer in this format: `"<record_value>"`.

      {% note warning %}

      {{ dns-name }} uses [MASTER FILES](https://www.ietf.org/rfc/rfc1035.html#section-5) format when parsing TXT records. According to the format specification, `;` marks the beginning of the comment, i.e., all content that comes after it is ignored. To use the `;` character and spaces in the record value, enclose them in double quotes, `""`.

      {% endnote %}

  1. In the **{{ ui-key.yacloud.dns.label_form-ttl }}** field, enter the value of the TTL parameter from Yandex 360.

  Here is an example:

  #|
  ||
  Yandex 360
  |
  {{ dns-name }}
  ||
  ||
  **Record type**: `TXT`
  **Record value**: `v=DMARC1; p=none;`
  `sp=quarantine; pct=100;`
  `rua=mailto: dmarcreports@example.com;`
  **TTL**: `26000`
  |
  **{{ ui-key.yacloud.common.type }}**: `TXT`
  **{{ ui-key.yacloud.dns.label_records }}**: `"v=DMARC1; p=none;`
  `sp=quarantine; pct=100;`
  `rua=mailto: dmarcreports@example.com;"`
  **{{ ui-key.yacloud.dns.label_form-ttl }}**: `26000`
  ||
  |#

- SRV

  1. Copy all the characters after `SRV` from the Yandex 360 SRV record. For example, copy only `0 5 5060 _sip._tcp.example.com.` from `86400 IN SRV 0 5 5060 _sip._tcp.example.com.`.
  1. [Create a new SRV record](../../dns/operations/resource-record-create.md).
  1. In the **{{ ui-key.yacloud.dns.label_records }}** field, enter the characters you copied.
  1. In the **{{ ui-key.yacloud.dns.label_form-ttl }}** field, enter the value of the TTL parameter from Yandex 360.

  Here is an example:

  #|
  ||
  Yandex 360
  |
  {{ dns-name }}
  ||
  ||
  **Record type**: `SRV`
  **Record value**: `86400 IN SRV 0 5 5060 _sip._tcp.example.com.`
  **Priority**: `0`
  **TTL**: `86400`
  |
  **{{ ui-key.yacloud.common.type }}**: `SRV`
  **{{ ui-key.yacloud.dns.label_records }}**: `0 5 5060 _sip._tcp.example.com.`
  **{{ ui-key.yacloud.dns.label_form-ttl }}**: `86400`
  ||
  |#

{% endlist %}

Wait for the changes to take effect. It may take the DNS servers up to 72 hours to exchange data about new DNS records on the internet.

For more information about the types of resource records {{ dns-full-name }} supports, see [this article](../../dns/concepts/resource-record.md).
