[Документация Yandex Cloud](../../../index.md) > [Yandex Identity Hub](../../index.md) > Справочник API > [REST (англ.)](../index.md) > [GroupMapping](index.md) > ListItems

# Identity Hub API, REST: GroupMapping.ListItems

Returns all the group mappings items
Filtering is only supported by external_group_id or internal_group_id

## HTTP request

```
GET https://organization-manager.api.cloud.yandex.net/organization-manager/v1/saml/federations/{federationId}/groupMapping/items
```

## Path parameters

#|
||Field | Description ||
|| federationId | **string**

Required field. ID of the federation.

The maximum string length in characters is 50. ||
|#

## Query parameters {#yandex.cloud.organizationmanager.v1.ListGroupMappingItemsRequest}

#|
||Field | Description ||
|| pageSize | **string** (int64)

Maximum number of items to return.

Acceptable values are 0 to 1000, inclusive. ||
|| pageToken | **string**

Page token from the previous list response.

The maximum string length in characters is 2000. ||
|| filter | **string**

Filter by `external_group_id` or `internal_group_id`.

The maximum string length in characters is 1000. ||
|#

## Response {#yandex.cloud.organizationmanager.v1.ListGroupMappingItemsResponse}

**HTTP Code: 200 - OK**

```json
{
  "groupMappingItems": [
    {
      "externalGroupId": "string",
      "internalGroupId": "string"
    }
  ],
  "nextPageToken": "string"
}
```

#|
||Field | Description ||
|| groupMappingItems[] | **[GroupMappingItem](#yandex.cloud.organizationmanager.v1.GroupMappingItem)**

Group mapping items for the federation. ||
|| nextPageToken | **string**

Token for the next page. Empty when there are no more results. ||
|#

## GroupMappingItem {#yandex.cloud.organizationmanager.v1.GroupMappingItem}

Group mapping represents which external (federated) groups should match which internal (cloud) groups

#|
||Field | Description ||
|| externalGroupId | **string**

Required field. External group id (received from identity provider)

The maximum string length in characters is 1000. ||
|| internalGroupId | **string**

Required field. Internal cloud group id

The maximum string length in characters is 50. ||
|#