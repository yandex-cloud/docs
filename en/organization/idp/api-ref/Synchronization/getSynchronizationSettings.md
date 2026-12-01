---
editable: false
apiPlayground:
  - url: https://organization-manager.{{ api-host }}/organization-manager/v1/idp/synchronization-settings/{subjectContainerId}
    method: get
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
    body: null
    definitions: null
alternate:
  - href: en/organization/idp/api-ref/Synchronization/getSynchronizationSettings.md
    type: text/markdown
    title: Markdown version
---

# Identity Provider API, REST: Synchronization.GetSynchronizationSettings

Returns synchronization settings for a subject container.

## HTTP request

```
GET https://organization-manager.{{ api-host }}/organization-manager/v1/idp/synchronization-settings/{subjectContainerId}
```

## Path parameters

Request to get synchronization settings.

#|
||Field | Description ||
|| subjectContainerId | **string**

Required field. ID of the subject container.

The maximum string length in characters is 50. ||
|#

## Response {#yandex.cloud.organizationmanager.v1.idp.SynchronizationSettings}

**HTTP Code: 200 - OK**

```json
{
  "subjectContainerId": "string",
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
  "createdAt": "string",
  "replacementDomain": "string",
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

Synchronization settings for a subject container.

#|
||Field | Description ||
|| subjectContainerId | **string**

ID of the subject container. ||
|| filter | **[SynchronizationFilter](#yandex.cloud.organizationmanager.v1.idp.SynchronizationFilter)**

Filter configuration for synchronization. ||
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

User attribute mappings. ||
|| groupAttributeMappings[] | **[GroupAttributeMapping](#yandex.cloud.organizationmanager.v1.idp.GroupAttributeMapping)**

Group attribute mappings. ||
|| createdAt | **string** (date-time)

Timestamp when the settings were created.

String in [RFC3339](https://www.ietf.org/rfc/rfc3339.txt) text format. The range of possible values is from
`0001-01-01T00:00:00Z` to `9999-12-31T23:59:59.999999999Z`, i.e. from 0 to 9 digits for fractions of a second.

To work with values in this field, use the APIs described in the
[Protocol Buffers reference](https://developers.google.com/protocol-buffers/docs/reference/overview).
In some languages, built-in datetime utilities do not support nanosecond precision (9 digits). ||
|| replacementDomain | **string**

Domain replacement configuration. ||
|| enablePasswordWriteback | **boolean**

Enables password writeback feature. ||
|| ldapSettings | **[LdapSettings](#yandex.cloud.organizationmanager.v1.idp.LdapSettings)**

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

## LdapSettings {#yandex.cloud.organizationmanager.v1.idp.LdapSettings}

Settings for generic LDAP synchronization source.

#|
||Field | Description ||
|| externalIdAttribute | **string**

Name of the LDAP attribute that holds the unique entry identifier. ||
|| dnAttribute | **string**

Name of the LDAP attribute that holds the DN of the entry. ||
|| userObjectClass | **string**

ObjectClass of users. ||
|| groupObjectClass | **string**

ObjectClass of groups. ||
|| accountDisabledAttribute | **string**

Name of the LDAP attribute that stores the account status. ||
|| accountDisabledValue | **string**

Value of `account_disabled_attribute` meaning the account is disabled. ||
|| accountEnabledValue | **string**

Value of `account_disabled_attribute` meaning the account is enabled. ||
|| passwordAttribute | **string**

Name of the LDAP attribute the agent writes the new password to during
password writeback. ||
|| deltaSyncMode | **enum** (LdapDeltaSyncMode)

Delta synchronization mode.

- `LDAP_DELTA_SYNC_MODE_FULL_SYNC`: Every run is a full sync; no replication token is used. ||
|| useRecursiveMembershipFilter | **boolean**

Enables the AD-extension matching rule
1.2.840.113556.1.4.1941 for the group-DN membership filter. ||
|#