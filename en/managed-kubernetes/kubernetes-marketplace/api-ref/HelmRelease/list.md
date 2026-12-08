---
editable: false
apiPlayground:
  - url: https://mks.{{ api-host }}/managed-kubernetes/marketplace/v1/helm-releases
    method: get
    path: null
    query:
      type: object
      properties:
        clusterId:
          description: |-
            **string**
            Required field. The ID of the Kubernetes cluster to list Helm releases from.
          type: string
        pageSize:
          description: |-
            **string** (int64)
            The maximum number of results per page that should be returned.
            Acceptable values are 0 to 1000, inclusive.
          type: string
          format: int64
        pageToken:
          description: |-
            **string**
            Token for pagination to retrieve the next page of results.
            The maximum string length in characters is 100.
          type: string
      required:
        - clusterId
      additionalProperties: false
    body: null
    definitions: null
alternate:
  - href: en/managed-kubernetes/kubernetes-marketplace/api-ref/HelmRelease/list.md
    type: text/markdown
    title: Markdown version
---

# Kubernetes Marketplace, REST: HelmRelease.List

Retrieves the list of Helm releases in the specified Kubernetes Cluster.

## HTTP request

```
GET https://mks.{{ api-host }}/managed-kubernetes/marketplace/v1/helm-releases
```

## Query parameters {#yandex.cloud.k8s.marketplace.v1.ListHelmReleasesRequest}

#|
||Field | Description ||
|| clusterId | **string**

Required field. The ID of the Kubernetes cluster to list Helm releases from. ||
|| pageSize | **string** (int64)

The maximum number of results per page that should be returned.

Acceptable values are 0 to 1000, inclusive. ||
|| pageToken | **string**

Token for pagination to retrieve the next page of results.

The maximum string length in characters is 100. ||
|#

## Response {#yandex.cloud.k8s.marketplace.v1.ListHelmReleasesResponse}

**HTTP Code: 200 - OK**

```json
{
  "helmReleases": [
    {
      "id": "string",
      "clusterId": "string",
      "appName": "string",
      "appNamespace": "string",
      "productId": "string",
      "productName": "string",
      "productVersion": "string",
      "status": "string",
      "createdAt": "string",
      "federationId": "string"
    }
  ],
  "nextPageToken": "string"
}
```

#|
||Field | Description ||
|| helmReleases[] | **[HelmRelease](#yandex.cloud.k8s.marketplace.v1.HelmRelease)**

List of Helm releases in the Kubernetes cluster. ||
|| nextPageToken | **string**

Token for retrieving the next page of Helm releases. ||
|#

## HelmRelease {#yandex.cloud.k8s.marketplace.v1.HelmRelease}

A Helm Release.

#|
||Field | Description ||
|| id | **string**

ID of a Helm release. ||
|| clusterId | **string**

ID of the Kubernetes cluster. ||
|| appName | **string**

Name of the application. ||
|| appNamespace | **string**

Namespace of the application. ||
|| productId | **string**

Kubernetes marketplace product ID. ||
|| productName | **string**

Kubernetes marketplace product name. ||
|| productVersion | **string**

Kubernetes marketplace product version. ||
|| status | **enum** (Status)

Status of the Helm release.

- `UNKNOWN`: Helm release status is unknown.
- `DEPLOYED`: Helm release deployed.
- `UNINSTALLED`: Helm release uninstalled.
- `SUPERSEDED`: Helm release superseded.
- `FAILED`: Helm release installation failed.
- `UNINSTALLING`: Helm release is being uninstalled.
- `PENDING_INSTALL`: Helm release is to be installed.
- `PENDING_UPGRADE`: Helm release is to be updated.
- `PENDING_ROLLBACK`: Helm release is to be rolled back. ||
|| createdAt | **string** (date-time)

Creation timestamp.

String in [RFC3339](https://www.ietf.org/rfc/rfc3339.txt) text format. The range of possible values is from
`0001-01-01T00:00:00Z` to `9999-12-31T23:59:59.999999999Z`, i.e. from 0 to 9 digits for fractions of a second.

To work with values in this field, use the APIs described in the
[Protocol Buffers reference](https://developers.google.com/protocol-buffers/docs/reference/overview).
In some languages, built-in datetime utilities do not support nanosecond precision (9 digits). ||
|| federationId | **string**

Workload identity federation ID recorded for the installation. Empty if no ID is recorded. ||
|#