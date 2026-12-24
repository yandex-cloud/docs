---
editable: false
apiPlayground:
  - url: https://organization-manager.{{ api-host }}/organization-manager/v1/saml/federations/{federationId}/groupMapping
    method: get
    path:
      type: object
      properties:
        federationId:
          description: |-
            **string**
            Required field. ID of the federation.
            The maximum string length in characters is 50.
          type: string
      required:
        - federationId
      additionalProperties: false
    query: null
    body: null
    definitions: null
alternate:
  - href: ru/organization/api-ref/GroupMapping/get.md
    type: text/markdown
    title: Markdown version
---

# Identity Hub API, REST: GroupMapping.Get

Returns a group mapping configured for the specific federation
If a federation does not exist this call will return an error
NOT_FOUND will be returned
If a federation exist, but has not ever been configured for group mapping
the call FAILED_PRECONDITION will be returned.

## HTTP request

```
GET https://organization-manager.{{ api-host }}/organization-manager/v1/saml/federations/{federationId}/groupMapping
```

## Path parameters

#|
||Field | Description ||
|| federationId | **string**

Required field. ID of the federation.

The maximum string length in characters is 50. ||
|#

## Response {#yandex.cloud.organizationmanager.v1.GetGroupMappingResponse}

**HTTP Code: 200 - OK**

```json
{
  "groupMapping": {
    "federationId": "string",
    "enabled": "boolean"
  }
}
```

#|
||Field | Description ||
|| groupMapping | **[GroupMapping](#yandex.cloud.organizationmanager.v1.GroupMapping)**

Group mapping for the federation. ||
|#

## GroupMapping {#yandex.cloud.organizationmanager.v1.GroupMapping}

Group synchronization status for a specific federation
Absence of this object for a federation means that there is no group synchronization set of for the federation.

#|
||Field | Description ||
|| federationId | **string**

Federation id ||
|| enabled | **boolean**

Flag to show whether group synchronization should be enabled for this federation. ||
|#