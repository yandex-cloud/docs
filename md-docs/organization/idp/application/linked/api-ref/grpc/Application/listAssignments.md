[Документация Yandex Cloud](../../../../../../../index.md) > [Yandex Identity Hub](../../../../../../index.md) > Справочник API > gRPC (англ.) > Identity Provider API > [Linked Application API](../index.md) > [Application](index.md) > ListAssignments

# Linked Application API, gRPC: ApplicationService.ListAssignments

Lists assignments for the specified Linked application.

## gRPC request

**rpc ListAssignments ([ListAssignmentsRequest](#yandex.cloud.organizationmanager.v1.idp.application.linked.ListAssignmentsRequest)) returns ([ListAssignmentsResponse](#yandex.cloud.organizationmanager.v1.idp.application.linked.ListAssignmentsResponse))**

## ListAssignmentsRequest {#yandex.cloud.organizationmanager.v1.idp.application.linked.ListAssignmentsRequest}

```json
{
  "application_id": "string",
  "page_size": "int64",
  "page_token": "string"
}
```

Request to list assignments for a Linked application.

#|
||Field | Description ||
|| application_id | **string**

Required field. ID of the Linked application to list assignments for.
To get the Linked application ID, make a [ApplicationService.List](../../../mapi-ref/grpc/Application/list#List) request.

The maximum string length in characters is 50. ||
|| page_size | **int64**

The maximum number of results per page to return.
If the number of available results is larger than `page_size`,
the service returns a [ListAssignmentsResponse.next_page_token](#yandex.cloud.organizationmanager.v1.idp.application.linked.ListAssignmentsResponse)
that can be used to get the next page of results in subsequent list requests.

Acceptable values are 0 to 1000, inclusive. ||
|| page_token | **string**

Page token. To get the next page of results, set `page_token`
to the [ListAssignmentsResponse.next_page_token](#yandex.cloud.organizationmanager.v1.idp.application.linked.ListAssignmentsResponse)
returned by a previous list request.

The maximum string length in characters is 2000. ||
|#

## ListAssignmentsResponse {#yandex.cloud.organizationmanager.v1.idp.application.linked.ListAssignmentsResponse}

```json
{
  "assignments": [
    {
      "subject_id": "string"
    }
  ],
  "next_page_token": "string"
}
```

Response message for [ApplicationService.ListAssignments](#ListAssignments).

#|
||Field | Description ||
|| assignments[] | **[Assignment](#yandex.cloud.organizationmanager.v1.idp.application.linked.Assignment)**

List of assignments. ||
|| next_page_token | **string**

This token allows you to get the next page of results for list requests.
If the number of results is larger than [ListAssignmentsRequest.page_size](#yandex.cloud.organizationmanager.v1.idp.application.linked.ListAssignmentsRequest),
use the `next_page_token` as the value for the [ListAssignmentsRequest.page_token](#yandex.cloud.organizationmanager.v1.idp.application.linked.ListAssignmentsRequest)
query parameter in the next list request. ||
|#

## Assignment {#yandex.cloud.organizationmanager.v1.idp.application.linked.Assignment}

An assignment for the Linked application

#|
||Field | Description ||
|| subject_id | **string**

Required field. ID of the subject to be assigned to the Linked application.
Supported subject categories: UserAccount, ServiceAccount, Group, MetaGroup, PublicGroup.

The maximum string length in characters is 100. ||
|#