---
editable: false
apiPlayground:
  - url: https://organization-manager.{{ api-host }}/organization-manager/v1/idp/synchronization-settings/{subjectContainerId}
    method: patch
    path:
      type: object
      properties:
        subjectContainerId:
          description: |-
            **string**
            Required field. ID of the subject container.
            The maximum string length in characters is 50.
          type: string
      required:
        - subjectContainerId
      additionalProperties: false
    query: null
    body:
      type: object
      properties:
        filter:
          description: |-
            **[SynchronizationFilter](#yandex.cloud.organizationmanager.v1.idp.SynchronizationFilter)**
            Filter configuration for synchronization.
          $ref: '#/definitions/SynchronizationFilter'
        replacementDomain:
          description: |-
            **string**
            Domain replacement configuration.
            The string length in characters must be 0-253.
          type: string
        removeUserBehavior:
          description: |-
            **enum** (RemoveUserBehavior)
            Behavior when removing users.
            - `REMOVE`: Remove the user.
            - `BLOCK`: Block the user.
          type: string
          enum:
            - REMOVE_USER_BEHAVIOR_UNSPECIFIED
            - REMOVE
            - BLOCK
        synchronizationInterval:
          description: |-
            **string** (duration)
            Interval between synchronization runs.
          type: string
          format: duration
        allowToCaptureUsers:
          description: |-
            **boolean**
            Whether users can be captured during synchronization.
          type: boolean
        allowToCaptureGroups:
          description: |-
            **boolean**
            Whether groups can be captured during synchronization.
          type: boolean
        userAttributeMappings:
          description: |-
            **[UserAttributeMapping](#yandex.cloud.organizationmanager.v1.idp.UserAttributeMapping)**
            User attribute mappings.
            The maximum number of elements is 50.
          type: array
          items:
            $ref: '#/definitions/UserAttributeMapping'
        groupAttributeMappings:
          description: |-
            **[GroupAttributeMapping](#yandex.cloud.organizationmanager.v1.idp.GroupAttributeMapping)**
            Group attribute mappings.
            The maximum number of elements is 50.
          type: array
          items:
            $ref: '#/definitions/GroupAttributeMapping'
        updateMask:
          description: |-
            **string** (field-mask)
            A comma-separated names off ALL fields to be updated.
            Only the specified fields will be changed. The others will be left untouched.
            If the field is specified in `` updateMask `` and no value for that field was sent in the request,
            the field's value will be reset to the default. The default value for most fields is null or 0.
            If `` updateMask `` is not sent in the request, all fields' values will be updated.
            Fields specified in the request will be updated to provided values.
            The rest of the fields will be reset to the default.
          type: string
          format: field-mask
        enablePasswordWriteback:
          description: |-
            **boolean**
            Enables password writeback feature.
          type: boolean
        ldapSettings:
          description: |-
            **[UpdateLdapSettingsRequest](#yandex.cloud.organizationmanager.v1.idp.UpdateLdapSettingsRequest)**
            Settings for generic LDAP source. Empty for Active Directory source.
          $ref: '#/definitions/UpdateLdapSettingsRequest'
      additionalProperties: false
    definitions:
      AttributeFilterRule:
        type: object
        properties:
          field:
            description: |-
              **string**
              Required field. Exact name of a supported AD/DRSR agent model field, or a native LDAP
              attribute name. No aliases or name conversions are applied.
              The string length in characters must be 1-256.
            type: string
          operator:
            description: |-
              **enum** (Operator)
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
              including an attribute with an empty value.
            type: string
            enum:
              - OPERATOR_UNSPECIFIED
              - EQUALS
              - NOT_EQUALS
              - STARTS_WITH
              - NOT_STARTS_WITH
              - ENDS_WITH
              - NOT_ENDS_WITH
              - CONTAINS
              - NOT_CONTAINS
              - IS_NULL
              - IS_NOT_NULL
          value:
            description: |-
              **string**
              Comparison value. An empty or omitted value means no comparison value.
              Must be nonempty for string operators and empty for IS_NULL and IS_NOT_NULL.
              Characters such as '*', '(' and ')' are literals, not LDAP filter or regular
              expression syntax.
              The maximum string length in characters is 512.
            type: string
        required:
          - field
          - operator
      AttributeFilter:
        type: object
        properties:
          combineWith:
            description: |-
              **enum** (CombineWith)
              Required field. Logical operator used to combine all rules.
              - `AND`: All rules must match.
              - `OR`: At least one rule must match.
            type: string
            enum:
              - COMBINE_WITH_UNSPECIFIED
              - AND
              - OR
          rules:
            description: |-
              **[AttributeFilterRule](#yandex.cloud.organizationmanager.v1.idp.AttributeFilterRule)**
              Rules to evaluate. A configured filter must contain between 1 and 50 rules.
              The number of elements must be in the range 1-50.
            type: array
            items:
              $ref: '#/definitions/AttributeFilterRule'
        required:
          - combineWith
      SynchronizationFilter:
        type: object
        properties:
          domain:
            description: |-
              **string**
              Required field. Domain to synchronize.
              The string length in characters must be 1-253.
            type: string
          groups:
            description: |-
              **string**
              List of groups to synchronize.
              The string length in characters for each value must be 1-253. The maximum number of elements is 10.
            type: array
            items:
              type: string
          organizationUnits:
            description: |-
              **string**
              List of organizational units to synchronize.
              The string length in characters for each value must be 1-253. The maximum number of elements is 10.
            type: array
            items:
              type: string
          groupAttributesFilter:
            description: |-
              **[AttributeFilter](#yandex.cloud.organizationmanager.v1.idp.AttributeFilter)**
              Group attribute filter, combined with the existing group and organizational
              unit filters using AND. If omitted, groups are not restricted by their
              attributes. Adding, changing or removing this filter requires FULL_SYNC.
            $ref: '#/definitions/AttributeFilter'
          userAttributesFilter:
            description: |-
              **[AttributeFilter](#yandex.cloud.organizationmanager.v1.idp.AttributeFilter)**
              User attribute filter, combined with the existing group and organizational
              unit filters using AND. If omitted, users are not restricted by their
              attributes. Adding, changing or removing this filter requires FULL_SYNC.
            $ref: '#/definitions/AttributeFilter'
        required:
          - domain
      UserAttributeMapping:
        type: object
        properties:
          source:
            description: |-
              **string**
              Source attribute name.
              The string length in characters must be 0-253.
            type: string
          target:
            description: |-
              **enum** (UserTargetAttribute)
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
              - `EMPLOYEE_ID`: Employee ID attribute.
            type: string
            enum:
              - USER_TARGET_ATTRIBUTE_UNSPECIFIED
              - FULL_NAME
              - GIVEN_NAME
              - FAMILY_NAME
              - EMAIL
              - PHONE_NUMBER
              - USERNAME
              - COMPANY_NAME
              - JOB_TITLE
              - DEPARTMENT
              - EMPLOYEE_ID
          type:
            description: |-
              **enum** (MappingType)
              Required field. Type of mapping.
              - `DIRECT`: Direct mapping from source to target.
              - `EMPTY`: Empty mapping (no source attribute).
              - `DIRECT_ARBITRARY_ATTRIBUTE`: Direct mapping from an arbitrary `source` attribute
            type: string
            enum:
              - MAPPING_TYPE_UNSPECIFIED
              - DIRECT
              - EMPTY
              - DIRECT_ARBITRARY_ATTRIBUTE
        required:
          - target
          - type
      GroupAttributeMapping:
        type: object
        properties:
          source:
            description: |-
              **string**
              Source attribute name.
              The string length in characters must be 0-253.
            type: string
          target:
            description: |-
              **enum** (GroupTargetAttribute)
              Required field. Target attribute to map to.
              - `NAME`: Name attribute.
              - `DESCRIPTION`: Description attribute.
            type: string
            enum:
              - GROUP_TARGET_ATTRIBUTE_UNSPECIFIED
              - NAME
              - DESCRIPTION
          type:
            description: |-
              **enum** (MappingType)
              Required field. Type of mapping.
              - `DIRECT`: Direct mapping from source to target.
              - `EMPTY`: Empty mapping (no source attribute).
              - `DIRECT_ARBITRARY_ATTRIBUTE`: Direct mapping from an arbitrary `source` attribute
            type: string
            enum:
              - MAPPING_TYPE_UNSPECIFIED
              - DIRECT
              - EMPTY
              - DIRECT_ARBITRARY_ATTRIBUTE
        required:
          - target
          - type
      UpdateLdapSettingsRequest:
        type: object
        properties:
          externalIdAttribute:
            description: |-
              **string**
              Name of the LDAP attribute that holds the unique entry identifier.
              The maximum string length in characters is 256.
            type: string
          dnAttribute:
            description: |-
              **string**
              Name of the LDAP attribute that holds the DN of the entry.
              The maximum string length in characters is 256.
            type: string
          userObjectClass:
            description: |-
              **string**
              ObjectClass of users.
              The maximum string length in characters is 256.
            type: string
          groupObjectClass:
            description: |-
              **string**
              ObjectClass of groups.
              The maximum string length in characters is 256.
            type: string
          accountDisabledAttribute:
            description: |-
              **string**
              Name of the LDAP attribute that stores the account status.
              The maximum string length in characters is 256.
            type: string
          accountDisabledValue:
            description: |-
              **string**
              Value of `account_disabled_attribute` meaning the account is disabled.
              The maximum string length in characters is 256.
            type: string
          accountEnabledValue:
            description: |-
              **string**
              Value of `account_disabled_attribute` meaning the account is enabled.
              The maximum string length in characters is 256.
            type: string
          passwordAttribute:
            description: |-
              **string**
              Name of the LDAP attribute the agent writes the new password to during
              password writeback.
              The maximum string length in characters is 256.
            type: string
          deltaSyncMode:
            description: |-
              **enum** (LdapDeltaSyncMode)
              Delta synchronization mode.
              - `LDAP_DELTA_SYNC_MODE_FULL_SYNC`: Every run is a full sync; no replication token is used.
            type: string
            enum:
              - LDAP_DELTA_SYNC_MODE_UNSPECIFIED
              - LDAP_DELTA_SYNC_MODE_FULL_SYNC
          useRecursiveMembershipFilter:
            description: |-
              **boolean**
              Enables the AD-extension matching rule
              1.2.840.113556.1.4.1941 for the group-DN membership filter.
            type: boolean
alternate:
  - href: ru/organization/idp/api-ref/Synchronization/updateSynchronizationSettings.md
    type: text/markdown
    title: Markdown version
---

# Identity Provider API, REST: Synchronization.UpdateSynchronizationSettings

Updates synchronization settings for a subject container.

## HTTP request

```
PATCH https://organization-manager.{{ api-host }}/organization-manager/v1/idp/synchronization-settings/{subjectContainerId}
```

## Path parameters

Request to update synchronization settings.

#|
||Field | Description ||
|| subjectContainerId | **string**

Required field. ID of the subject container.

The maximum string length in characters is 50. ||
|#

## Body parameters {#yandex.cloud.organizationmanager.v1.idp.UpdateSynchronizationSettingsRequest}

```json
{
  "filter": {
    "domain": "string",
    "groups": [
      "string"
    ],
    "organizationUnits": [
      "string"
    ],
    "groupAttributesFilter": {
      "combineWith": "string",
      "rules": [
        {
          "field": "string",
          "operator": "string",
          "value": "string"
        }
      ]
    },
    "userAttributesFilter": {
      "combineWith": "string",
      "rules": [
        {
          "field": "string",
          "operator": "string",
          "value": "string"
        }
      ]
    }
  },
  "replacementDomain": "string",
  "removeUserBehavior": "string",
  "synchronizationInterval": "string",
  "allowToCaptureUsers": "boolean",
  "allowToCaptureGroups": "boolean",
  "userAttributeMappings": [
    {
      "source": "string",
      "target": "string",
      "type": "string"
    }
  ],
  "groupAttributeMappings": [
    {
      "source": "string",
      "target": "string",
      "type": "string"
    }
  ],
  "updateMask": "string",
  "enablePasswordWriteback": "boolean",
  "ldapSettings": {
    "externalIdAttribute": "string",
    "dnAttribute": "string",
    "userObjectClass": "string",
    "groupObjectClass": "string",
    "accountDisabledAttribute": "string",
    "accountDisabledValue": "string",
    "accountEnabledValue": "string",
    "passwordAttribute": "string",
    "deltaSyncMode": "string",
    "useRecursiveMembershipFilter": "boolean"
  }
}
```

Request to update synchronization settings.

#|
||Field | Description ||
|| filter | **[SynchronizationFilter](#yandex.cloud.organizationmanager.v1.idp.SynchronizationFilter)**

Filter configuration for synchronization. ||
|| replacementDomain | **string**

Domain replacement configuration.

The string length in characters must be 0-253. ||
|| removeUserBehavior | **enum** (RemoveUserBehavior)

Behavior when removing users.

- `REMOVE`: Remove the user.
- `BLOCK`: Block the user. ||
|| synchronizationInterval | **string** (duration)

Interval between synchronization runs. ||
|| allowToCaptureUsers | **boolean**

Whether users can be captured during synchronization. ||
|| allowToCaptureGroups | **boolean**

Whether groups can be captured during synchronization. ||
|| userAttributeMappings[] | **[UserAttributeMapping](#yandex.cloud.organizationmanager.v1.idp.UserAttributeMapping)**

User attribute mappings.

The maximum number of elements is 50. ||
|| groupAttributeMappings[] | **[GroupAttributeMapping](#yandex.cloud.organizationmanager.v1.idp.GroupAttributeMapping)**

Group attribute mappings.

The maximum number of elements is 50. ||
|| updateMask | **string** (field-mask)

A comma-separated names off ALL fields to be updated.
Only the specified fields will be changed. The others will be left untouched.
If the field is specified in `` updateMask `` and no value for that field was sent in the request,
the field's value will be reset to the default. The default value for most fields is null or 0.

If `` updateMask `` is not sent in the request, all fields' values will be updated.
Fields specified in the request will be updated to provided values.
The rest of the fields will be reset to the default. ||
|| enablePasswordWriteback | **boolean**

Enables password writeback feature. ||
|| ldapSettings | **[UpdateLdapSettingsRequest](#yandex.cloud.organizationmanager.v1.idp.UpdateLdapSettingsRequest)**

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
|| organizationUnits[] | **string**

List of organizational units to synchronize.

The string length in characters for each value must be 1-253. The maximum number of elements is 10. ||
|| groupAttributesFilter | **[AttributeFilter](#yandex.cloud.organizationmanager.v1.idp.AttributeFilter)**

Group attribute filter, combined with the existing group and organizational
unit filters using AND. If omitted, groups are not restricted by their
attributes. Adding, changing or removing this filter requires FULL_SYNC. ||
|| userAttributesFilter | **[AttributeFilter](#yandex.cloud.organizationmanager.v1.idp.AttributeFilter)**

User attribute filter, combined with the existing group and organizational
unit filters using AND. If omitted, users are not restricted by their
attributes. Adding, changing or removing this filter requires FULL_SYNC. ||
|#

## AttributeFilter {#yandex.cloud.organizationmanager.v1.idp.AttributeFilter}

Attribute rules for one object type. Nested expressions are not supported.

#|
||Field | Description ||
|| combineWith | **enum** (CombineWith)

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
|| operator | **enum** (Operator)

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
|| target | **enum** (UserTargetAttribute)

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
|| type | **enum** (MappingType)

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
|| target | **enum** (GroupTargetAttribute)

Required field. Target attribute to map to.

- `NAME`: Name attribute.
- `DESCRIPTION`: Description attribute. ||
|| type | **enum** (MappingType)

Required field. Type of mapping.

- `DIRECT`: Direct mapping from source to target.
- `EMPTY`: Empty mapping (no source attribute).
- `DIRECT_ARBITRARY_ATTRIBUTE`: Direct mapping from an arbitrary `source` attribute ||
|#

## UpdateLdapSettingsRequest {#yandex.cloud.organizationmanager.v1.idp.UpdateLdapSettingsRequest}

#|
||Field | Description ||
|| externalIdAttribute | **string**

Name of the LDAP attribute that holds the unique entry identifier.

The maximum string length in characters is 256. ||
|| dnAttribute | **string**

Name of the LDAP attribute that holds the DN of the entry.

The maximum string length in characters is 256. ||
|| userObjectClass | **string**

ObjectClass of users.

The maximum string length in characters is 256. ||
|| groupObjectClass | **string**

ObjectClass of groups.

The maximum string length in characters is 256. ||
|| accountDisabledAttribute | **string**

Name of the LDAP attribute that stores the account status.

The maximum string length in characters is 256. ||
|| accountDisabledValue | **string**

Value of `account_disabled_attribute` meaning the account is disabled.

The maximum string length in characters is 256. ||
|| accountEnabledValue | **string**

Value of `account_disabled_attribute` meaning the account is enabled.

The maximum string length in characters is 256. ||
|| passwordAttribute | **string**

Name of the LDAP attribute the agent writes the new password to during
password writeback.

The maximum string length in characters is 256. ||
|| deltaSyncMode | **enum** (LdapDeltaSyncMode)

Delta synchronization mode.

- `LDAP_DELTA_SYNC_MODE_FULL_SYNC`: Every run is a full sync; no replication token is used. ||
|| useRecursiveMembershipFilter | **boolean**

Enables the AD-extension matching rule
1.2.840.113556.1.4.1941 for the group-DN membership filter. ||
|#

## Response {#yandex.cloud.operation.Operation}

**HTTP Code: 200 - OK**

```json
{
  "id": "string",
  "description": "string",
  "createdAt": "string",
  "createdBy": "string",
  "modifiedAt": "string",
  "done": "boolean",
  "metadata": "object",
  // Includes only one of the fields `error`, `response`
  "error": {
    "code": "integer",
    "message": "string",
    "details": [
      "object"
    ]
  },
  "response": "object"
  // end of the list of possible fields
}
```

An Operation resource. For more information, see [Operation](/docs/api-design-guide/concepts/operation).

#|
||Field | Description ||
|| id | **string**

ID of the operation. ||
|| description | **string**

Description of the operation. 0-256 characters long. ||
|| createdAt | **string** (date-time)

Creation timestamp.

String in [RFC3339](https://www.ietf.org/rfc/rfc3339.txt) text format. The range of possible values is from
`0001-01-01T00:00:00Z` to `9999-12-31T23:59:59.999999999Z`, i.e. from 0 to 9 digits for fractions of a second.

To work with values in this field, use the APIs described in the
[Protocol Buffers reference](https://developers.google.com/protocol-buffers/docs/reference/overview).
In some languages, built-in datetime utilities do not support nanosecond precision (9 digits). ||
|| createdBy | **string**

ID of the user or service account who initiated the operation. ||
|| modifiedAt | **string** (date-time)

The time when the Operation resource was last modified.

String in [RFC3339](https://www.ietf.org/rfc/rfc3339.txt) text format. The range of possible values is from
`0001-01-01T00:00:00Z` to `9999-12-31T23:59:59.999999999Z`, i.e. from 0 to 9 digits for fractions of a second.

To work with values in this field, use the APIs described in the
[Protocol Buffers reference](https://developers.google.com/protocol-buffers/docs/reference/overview).
In some languages, built-in datetime utilities do not support nanosecond precision (9 digits). ||
|| done | **boolean**

If the value is `false`, it means the operation is still in progress.
If `true`, the operation is completed, and either `error` or `response` is available. ||
|| metadata | **object**

Service-specific metadata associated with the operation.
It typically contains the ID of the target resource that the operation is performed on.
Any method that returns a long-running operation should document the metadata type, if any. ||
|| error | **[Status](#google.rpc.Status)**

The error result of the operation in case of failure or cancellation.

Includes only one of the fields `error`, `response`.

The operation result.
If `done == false` and there was no failure detected, neither `error` nor `response` is set.
If `done == false` and there was a failure detected, `error` is set.
If `done == true`, exactly one of `error` or `response` is set. ||
|| response | **object**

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

## Status {#google.rpc.Status}

The error result of the operation in case of failure or cancellation.

#|
||Field | Description ||
|| code | **integer** (int32)

Error code. An enum value of [google.rpc.Code](https://github.com/googleapis/googleapis/blob/master/google/rpc/code.proto). ||
|| message | **string**

An error message. ||
|| details[] | **object**

A list of messages that carry the error details. ||
|#