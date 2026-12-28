#### Квоты {#kms-quotas}

#|
|| Вид ограничения | Значение ||
|| {{ ui-key.yacloud_quotas.quotas.kms.keys.count }}
`kms.keys.count` | 100 ||
|| {{ ui-key.yacloud_quotas.quotas.kms.asymmetricEncryptionKeys.count }}
`kms.asymmetricEncryptionKeys.count` | 100 ||
|| {{ ui-key.yacloud_quotas.quotas.kms.asymmetricSignatureKeys.count }}
`kms.asymmetricSignatureKeys.count` | 100 ||
|#


#### Лимиты {#kms-limits}

Вид ограничения | Значение
----- | -----
Количество версий у одного ключа | 100
Максимальный объем данных для шифрования [encrypt](../../kms/api-ref/SymmetricCrypto/encrypt.md)-операцией | 32 КБ
