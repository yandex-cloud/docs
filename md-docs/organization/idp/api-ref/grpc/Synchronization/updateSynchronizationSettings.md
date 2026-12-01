[Документация Yandex Cloud](../../../../../index.md) > [Yandex Identity Hub](../../../../index.md) > Справочник API > gRPC (англ.) > [Identity Provider API](../index.md) > [Synchronization](index.md) > UpdateSynchronizationSettings

# Identity Provider API, gRPC: SynchronizationService.UpdateSynchronizationSettings

Updates synchronization settings for a subject container.

## gRPC request

**rpc UpdateSynchronizationSettings ([UpdateSynchronizationSettingsRequest](#yandex.cloud.organizationmanager.v1.idp.UpdateSynchronizationSettingsRequest)) returns ([operation.Operation](#yandex.cloud.operation.Operation))**

## UpdateSynchronizationSettingsRequest {#yandex.cloud.organizationmanager.v1.idp.UpdateSynchronizationSettingsRequest}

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
  "replacement_domain": "string",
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
  "update_mask": "google.protobuf.FieldMask",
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

Request to update synchronization settings.

#|
||Field | Description ||
|| subject_container_id | **string**

Required field. ID of the subject container.

The maximum string length in characters is 50. ||
|| filter | **[SynchronizationFilter](#yandex.cloud.organizationmanager.v1.idp.SynchronizationFilter)**

Filter configuration for synchronization. ||
|| replacement_domain | **string**

Domain replacement configuration.

The string length in characters must be 0-253. ||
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

User attribute mappings.

The maximum number of elements is 50. ||
|| group_attribute_mappings[] | **[GroupAttributeMapping](#yandex.cloud.organizationmanager.v1.idp.GroupAttributeMapping)**

Group attribute mappings.

The maximum number of elements is 50. ||
|| update_mask | **[google.protobuf.FieldMask](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/field-mask)**

Field mask that specifies which fields are going to be updated. ||
|| enable_password_writeback | **bool**

Enables password writeback feature. ||
|| ldap_settings | **[UpdateLdapSettingsRequest](#yandex.cloud.organizationmanager.v1.idp.UpdateLdapSettingsRequest)**

Settings for generic LDAP source. Empty for Active Directory source. ||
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

## UpdateLdapSettingsRequest {#yandex.cloud.organizationmanager.v1.idp.UpdateLdapSettingsRequest}

#|
||Field | Description ||
|| external_id_attribute | **string**

Name of the LDAP attribute that holds the unique entry identifier.

The maximum string length in characters is 256. ||
|| dn_attribute | **string**

Name of the LDAP attribute that holds the DN of the entry.

The maximum string length in characters is 256. ||
|| user_object_class | **string**

ObjectClass of users.

The maximum string length in characters is 256. ||
|| group_object_class | **string**

ObjectClass of groups.

The maximum string length in characters is 256. ||
|| account_disabled_attribute | **string**

Name of the LDAP attribute that stores the account status.

The maximum string length in characters is 256. ||
|| account_disabled_value | **string**

Value of `account_disabled_attribute` meaning the account is disabled.

The maximum string length in characters is 256. ||
|| account_enabled_value | **string**

Value of `account_disabled_attribute` meaning the account is enabled.

The maximum string length in characters is 256. ||
|| password_attribute | **string**

Name of the LDAP attribute the agent writes the new password to during
password writeback.

The maximum string length in characters is 256. ||
|| delta_sync_mode | enum **LdapDeltaSyncMode**

Delta synchronization mode.

- `LDAP_DELTA_SYNC_MODE_FULL_SYNC`: Every run is a full sync; no replication token is used. ||
|| use_recursive_membership_filter | **bool**

Enables the AD-extension matching rule
1.2.840.113556.1.4.1941 for the group-DN membership filter. ||
|#

## operation.Operation {#yandex.cloud.operation.Operation}

```json
{
  "id": "string",
  "description": "string",
  "created_at": "google.protobuf.Timestamp",
  "created_by": "string",
  "modified_at": "google.protobuf.Timestamp",
  "done": "bool",
  "metadata": "google.protobuf.Any",
  // Includes only one of the fields `error`, `response`
  "error": "google.rpc.Status",
  "response": "google.protobuf.Any"
  // end of the list of possible fields
}
```

An Operation resource. For more information, see [Operation](../../../../../api-design-guide/concepts/operation.md).

#|
||Field | Description ||
|| id | **string**

ID of the operation. ||
|| description | **string**

Description of the operation. 0-256 characters long. ||
|| created_at | **[google.protobuf.Timestamp](https://developers.google.com/protocol-buffers/docs/reference/google.protobuf#timestamp)**

Creation timestamp. ||
|| created_by | **string**

ID of the user or service account who initiated the operation. ||
|| modified_at | **[google.protobuf.Timestamp](https://developers.google.com/protocol-buffers/docs/reference/google.protobuf#timestamp)**

The time when the Operation resource was last modified. ||
|| done | **bool**

If the value is `false`, it means the operation is still in progress.
If `true`, the operation is completed, and either `error` or `response` is available. ||
|| metadata | **[google.protobuf.Any](https://developers.google.com/protocol-buffers/docs/proto3#any)**

Service-specific metadata associated with the operation.
It typically contains the ID of the target resource that the operation is performed on.
Any method that returns a long-running operation should document the metadata type, if any. ||
|| error | **[google.rpc.Status](https://cloud.google.com/tasks/docs/reference/rpc/google.rpc#status)**

The error result of the operation in case of failure or cancellation.

Includes only one of the fields `error`, `response`.

The operation result.
If `done == false` and there was no failure detected, neither `error` nor `response` is set.
If `done == false` and there was a failure detected, `error` is set.
If `done == true`, exactly one of `error` or `response` is set. ||
|| response | **[google.protobuf.Any](https://developers.google.com/protocol-buffers/docs/proto3#any)**

The normal response of the operation in case of success.
If the original method returns no data on success, such as Delete,
the response is [google.protobuf.Empty](https://developers.google.com/protocol-buffers/docs/reference/google.protobuf#google.protobuf.Empty).
If the original method is the standard Create/Update,
the response should be the target resource of the operation.
Any method that returns a long-running operation should document the response type, if any.

Includes only one of the fields `error`, `response`.

The operation result.
If `done == false` and there was no failure detected, neither `error` nor `response` is set.
If `done == false` and there was a failure detected, `error` is set.
If `done == true`, exactly one of `error` or `response` is set. ||
|#