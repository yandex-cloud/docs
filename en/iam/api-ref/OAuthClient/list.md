---
editable: false
apiPlayground:
  - url: https://iam.{{ api-host }}/iam/v1/oauthClients
    method: get
    path: null
    query:
      type: object
      properties:
        pageSize:
          description: |-
            **string** (int64)
            The maximum number of results per page to return. If the number of available
            results is larger than `pageSize`,
            the service returns a [ListOAuthClientsResponse.nextPageToken](#yandex.cloud.iam.v1.ListOAuthClientsResponse)
            that can be used to get the next page of results in subsequent list requests.
            Acceptable values are 0 to 1000, inclusive.
          type: string
          format: int64
        pageToken:
          description: |-
            **string**
            Page token. To get the next page of results, set `pageToken` to the
            [ListOAuthClientsResponse.nextPageToken](#yandex.cloud.iam.v1.ListOAuthClientsResponse) returned by a previous list request.
            The maximum string length in characters is 2000.
          type: string
        folderId:
          description: |-
            **string**
            ID of the folder to list oauth clients for
            To get the folder ID, use a [yandex.cloud.resourcemanager.v1.FolderService.List](/docs/resource-manager/api-ref/Folder/list#List) request.
            The maximum string length in characters is 50. Value must match the regular expression ` ([a-z][-_0-9a-zA-Z.]*)? `.
          pattern: ([a-z][-_0-9a-zA-Z.]*)?
          type: string
      additionalProperties: false
    body: null
    definitions: null
alternate:
  - href: en/iam/api-ref/OAuthClient/list.md
    type: text/markdown
    title: Markdown version
---

# Identity and Access Management API, REST: OAuthClient.List

Retrieves the list of OAuthClient resources views in the specified folder

## HTTP request

```
GET https://iam.{{ api-host }}/iam/v1/oauthClients
```

## Query parameters {#yandex.cloud.iam.v1.ListOAuthClientsRequest}

#|
||Field | Description ||
|| pageSize | **string** (int64)

The maximum number of results per page to return. If the number of available
results is larger than `pageSize`,
the service returns a [ListOAuthClientsResponse.nextPageToken](#yandex.cloud.iam.v1.ListOAuthClientsResponse)
that can be used to get the next page of results in subsequent list requests.

Acceptable values are 0 to 1000, inclusive. ||
|| pageToken | **string**

Page token. To get the next page of results, set `pageToken` to the
[ListOAuthClientsResponse.nextPageToken](#yandex.cloud.iam.v1.ListOAuthClientsResponse) returned by a previous list request.

The maximum string length in characters is 2000. ||
|| folderId | **string**

ID of the folder to list oauth clients for
To get the folder ID, use a [yandex.cloud.resourcemanager.v1.FolderService.List](/docs/resource-manager/api-ref/Folder/list#List) request.

The maximum string length in characters is 50. Value must match the regular expression ` ([a-z][-_0-9a-zA-Z.]*)? `. ||
|#

## Response {#yandex.cloud.iam.v1.ListOAuthClientsResponse}

**HTTP Code: 200 - OK**

```json
{
  "oauthClients": [
    {
      "id": "string",
      "name": "string"
    }
  ],
  "nextPageToken": "string"
}
```

#|
||Field | Description ||
|| oauthClients[] | **[OAuthClientListView](#yandex.cloud.iam.v1.OAuthClientListView)**

List of OAuthClient resource views ||
|| nextPageToken | **string**

This token allows you to get the next page of results for list requests. If the number of results
is larger than [ListOAuthClientsRequest.pageSize](#yandex.cloud.iam.v1.ListOAuthClientsRequest), use
the `nextPageToken` as the value
for the [ListOAuthClientsRequest.pageToken](#yandex.cloud.iam.v1.ListOAuthClientsRequest) query parameter
in the next list request. Each subsequent list request will have its own
`nextPageToken` to continue paging through the results. ||
|#

## OAuthClientListView {#yandex.cloud.iam.v1.OAuthClientListView}

#|
||Field | Description ||
|| id | **string**

ID of the OAuthClient resource. ||
|| name | **string**

Name of the OAuthClient resource. ||
|#