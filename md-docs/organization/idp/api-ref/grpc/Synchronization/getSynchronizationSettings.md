[Документация Yandex Cloud](../../../../../index.md) > [Yandex Identity Hub](../../../../index.md) > Справочник API > gRPC (англ.) > [Identity Provider API](../index.md) > [Synchronization](index.md) > GetSynchronizationSettings

# Identity Provider API, gRPC: SynchronizationService.GetSynchronizationSettings

Returns synchronization settings for a subject container.

## gRPC request

**rpc GetSynchronizationSettings ([GetSynchronizationSettingsRequest](#yandex.cloud.organizationmanager.v1.idp.GetSynchronizationSettingsRequest)) returns ([SynchronizationSettings](#yandex.cloud.organizationmanager.v1.idp.SynchronizationSettings))**

## GetSynchronizationSettingsRequest {#yandex.cloud.organizationmanager.v1.idp.GetSynchronizationSettingsRequest}

```json
{
  "subject_container_id": "string"
}
```

Request to get synchronization settings.

#|
||Field | Description ||
|| subject_container_id | **string**

Required field. ID of the subject container.

The maximum string length in characters is 50. ||
|#

## SynchronizationSettings {#yandex.cloud.organizationmanager.v1.idp.SynchronizationSettings}

```json
{
  "subject_container_id": "string",
  "filter": {
    "domain": "string",
    "groups": [
      "string"
    ],
    "organization_units": [
      "string"
    ],
    "group_attributes_filter": {
      "combine_with": "CombineWith",
      "rules": [
        {
          "field": "string",
          "operator": "Operator",
          "value": "string"
        }
      ]
    },
    "user_attributes_filter": {
      "combine_with": "CombineWith",
      "rules": [
        {
          "field": "string",
          "operator": "Operator",
          "value": "string"
        }
      ]
    }
  },
  "remove_user_behavior": "RemoveUserBehavior",
  "synchronization_interval": "google.protobuf.Duration",
  "allow_to_capture_users": "bool",
  "allow_to_capture_groups": "bool",
  "user_attribute_mappings": [
    {
      "source": "string",
      "target": "UserTargetAttribute",
      "type": "MappingType"
    }
  ],
  "group_attribute_mappings": [
    {
      "source": "string",
      "target": "GroupTargetAttribute",
      "type": "MappingType"
    }
  ],
  "created_at": "google.protobuf.Timestamp",
  "replacement_domain": "string",
  "enable_password_writeback": "bool",
  "ldap_settings": {
    "external_id_attribute": "string",
    "dn_attribute": "string",
    "user_object_class": "string",
    "group_object_class": "string",
    "account_disabled_attribute": "string",
    "account_disabled_value": "string",
    "account_enabled_value": "string",
    "password_attribute": "string",
    "delta_sync_mode": "LdapDeltaSyncMode",
    "use_recursive_membership_filter": "bool"
  }
}
```

Synchronization settings for a subject container.

#|
||Field | Description ||
|| subject_container_id | **string**

ID of the subject container. ||
|| filter | **[SynchronizationFilter](#yandex.cloud.organizationmanager.v1.idp.SynchronizationFilter)**

Filter configuration for synchronization. ||
|| remove_user_behavior | enum **RemoveUserBehavior**

Behavior when removing users.

- `REMOVE`: Remove the user.
- `BLOCK`: Block the user. ||
|| synchronization_interval | **[google.protobuf.Duration](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/duration)**

Interval between synchronization runs. ||
|| allow_to_capture_users | **bool**

Whether users can be captured during synchronization. ||
|| allow_to_capture_groups | **bool**

Whether groups can be captured during synchronization. ||
|| user_attribute_mappings[] | **[UserAttributeMapping](#yandex.cloud.organizationmanager.v1.idp.UserAttributeMapping)**

User attribute mappings. ||
|| group_attribute_mappings[] | **[GroupAttributeMapping](#yandex.cloud.organizationmanager.v1.idp.GroupAttributeMapping)**

Group attribute mappings. ||
|| created_at | **[google.protobuf.Timestamp](https://developers.google.com/protocol-buffers/docs/reference/google.protobuf#timestamp)**

Timestamp when the settings were created. ||
|| replacement_domain | **string**

Domain replacement configuration. ||
|| enable_password_writeback | **bool**

Enables password writeback feature. ||
|| ldap_settings | **[LdapSettings](#yandex.cloud.organizationmanager.v1.idp.LdapSettings)**

Settings for generic LDAP synchronization source.

Empty for Active Directory source. Required and fully populated for
generic LDAP source. ||
|#

## SynchronizationFilter {#yandex.cloud.organizationmanager.v1.idp.SynchronizationFilter}

Filter configuration for synchronization.

#|
||Field | Description ||
|| domain | **string**

Required field. Domain to synchronize.

The string length in characters must be 1-253. ||
|| groups[] | **string**

List of groups to synchronize.

The string length in characters for each value must be 1-253. The maximum number of elements is 10. ||
|| organization_units[] | **string**

List of organizational units to synchronize.

The string length in characters for each value must be 1-253. The maximum number of elements is 10. ||
|| group_attributes_filter | **[AttributeFilter](#yandex.cloud.organizationmanager.v1.idp.AttributeFilter)**

Group attribute filter, combined with the existing group and organizational
unit filters using AND. If omitted, groups are not restricted by their
attributes. Adding, changing or removing this filter requires FULL_SYNC. ||
|| user_attributes_filter | **[AttributeFilter](#yandex.cloud.organizationmanager.v1.idp.AttributeFilter)**

User attribute filter, combined with the existing group and organizational
unit filters using AND. If omitted, users are not restricted by their
attributes. Adding, changing or removing this filter requires FULL_SYNC. ||
|#

## AttributeFilter {#yandex.cloud.organizationmanager.v1.idp.AttributeFilter}

Attribute rules for one object type. Nested expressions are not supported.

#|
||Field | Description ||
|| combine_with | enum **CombineWith**

Required field. Logical operator used to combine all rules.

- `AND`: All rules must match.
- `OR`: At least one rule must match. ||
|| rules[] | **[AttributeFilterRule](#yandex.cloud.organizationmanager.v1.idp.AttributeFilterRule)**

Rules to evaluate. A configured filter must contain between 1 and 50 rules.

The number of elements must be in the range 1-50. ||
|#

## AttributeFilterRule {#yandex.cloud.organizationmanager.v1.idp.AttributeFilterRule}

A comparison against a source attribute.

AD/DRSR comparisons are case-insensitive and do not trim whitespace.
Null attributes do not match positive or negative string operators.
For multivalued LDAP attributes, positive operators require at least one
matching value; negative operators require a present attribute with no
matching values.

#|
||Field | Description ||
|| field | **string**

Required field. Exact name of a supported AD/DRSR agent model field, or a native LDAP
attribute name. No aliases or name conversions are applied.

The string length in characters must be 1-256. ||
|| operator | enum **Operator**

Required field. Comparison operator.

- `EQUALS`: The attribute equals the value.
- `NOT_EQUALS`: The attribute does not equal the value.
- `STARTS_WITH`: The attribute starts with the value.
- `NOT_STARTS_WITH`: The attribute does not start with the value.
- `ENDS_WITH`: The attribute ends with the value.
- `NOT_ENDS_WITH`: The attribute does not end with the value.
- `CONTAINS`: The attribute contains the value.
- `NOT_CONTAINS`: The attribute does not contain the value.
- `IS_NULL`: The AD/DRSR model field is empty, or the LDAP attribute is absent.
- `IS_NOT_NULL`: The AD/DRSR model field is nonempty, or the LDAP attribute is present,
including an attribute with an empty value. ||
|| value | **string**

Comparison value. An empty or omitted value means no comparison value.
Must be nonempty for string operators and empty for IS_NULL and IS_NOT_NULL.
Characters such as '*', '(' and ')' are literals, not LDAP filter or regular
expression syntax.

The maximum string length in characters is 512. ||
|#

## UserAttributeMapping {#yandex.cloud.organizationmanager.v1.idp.UserAttributeMapping}

User attribute mapping configuration.

#|
||Field | Description ||
|| source | **string**

Source attribute name.

The string length in characters must be 0-253. ||
|| target | enum **UserTargetAttribute**

Required field. Target attribute to map to.

- `FULL_NAME`: Full name attribute.
- `GIVEN_NAME`: Given name attribute.
- `FAMILY_NAME`: Family name attribute.
- `EMAIL`: Email attribute.
- `PHONE_NUMBER`: Phone number attribute.
- `USERNAME`: Username attribute.
- `COMPANY_NAME`: Company name attribute.
- `JOB_TITLE`: Job title attribute.
- `DEPARTMENT`: Department attribute.
- `EMPLOYEE_ID`: Employee ID attribute. ||
|| type | enum **MappingType**

Required field. Type of mapping.

- `DIRECT`: Direct mapping from source to target.
- `EMPTY`: Empty mapping (no source attribute).
- `DIRECT_ARBITRARY_ATTRIBUTE`: Direct mapping from an arbitrary `source` attribute ||
|#

## GroupAttributeMapping {#yandex.cloud.organizationmanager.v1.idp.GroupAttributeMapping}

Group attribute mapping configuration.

#|
||Field | Description ||
|| source | **string**

Source attribute name.

The string length in characters must be 0-253. ||
|| target | enum **GroupTargetAttribute**

Required field. Target attribute to map to.

- `NAME`: Name attribute.
- `DESCRIPTION`: Description attribute. ||
|| type | enum **MappingType**

Required field. Type of mapping.

- `DIRECT`: Direct mapping from source to target.
- `EMPTY`: Empty mapping (no source attribute).
- `DIRECT_ARBITRARY_ATTRIBUTE`: Direct mapping from an arbitrary `source` attribute ||
|#

## LdapSettings {#yandex.cloud.organizationmanager.v1.idp.LdapSettings}

Settings for generic LDAP synchronization source.

#|
||Field | Description ||
|| external_id_attribute | **string**

Name of the LDAP attribute that holds the unique entry identifier. ||
|| dn_attribute | **string**

Name of the LDAP attribute that holds the DN of the entry. ||
|| user_object_class | **string**

ObjectClass of users. ||
|| group_object_class | **string**

ObjectClass of groups. ||
|| account_disabled_attribute | **string**

Name of the LDAP attribute that stores the account status. ||
|| account_disabled_value | **string**

Value of `account_disabled_attribute` meaning the account is disabled. ||
|| account_enabled_value | **string**

Value of `account_disabled_attribute` meaning the account is enabled. ||
|| password_attribute | **string**

Name of the LDAP attribute the agent writes the new password to during
password writeback. ||
|| delta_sync_mode | enum **LdapDeltaSyncMode**

Delta synchronization mode.

- `LDAP_DELTA_SYNC_MODE_FULL_SYNC`: Every run is a full sync; no replication token is used. ||
|| use_recursive_membership_filter | **bool**

Enables the AD-extension matching rule
1.2.840.113556.1.4.1941 for the group-DN membership filter. ||
|#