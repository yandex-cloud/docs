[Документация Yandex Cloud](../../../../../../../index.md) > [Yandex Identity Hub](../../../../../../index.md) > Справочник API > gRPC (англ.) > Identity Provider API > [RADIUS Application API](../index.md) > [Application](index.md) > ListAssignments

# RADIUS Application API, gRPC: ApplicationService.ListAssignments

Lists assignments for the specified RADIUS application.

## gRPC request

**rpc ListAssignments ([ListAssignmentsRequest](#yandex.cloud.organizationmanager.v1.idp.application.radius.ListAssignmentsRequest)) returns ([ListAssignmentsResponse](#yandex.cloud.organizationmanager.v1.idp.application.radius.ListAssignmentsResponse))**

## ListAssignmentsRequest {#yandex.cloud.organizationmanager.v1.idp.application.radius.ListAssignmentsRequest}

```json
{
  "application_id": "string",
  "page_size": "int64",
  "page_token": "string"
}
```

Request to list assignments for a RADIUS application.

#|
||Field | Description ||
|| application_id | **string**

Required field. ID of the RADIUS application to list assignments for.

The maximum string length in characters is 50. ||
|| page_size | **int64**

The maximum number of results per page to return.

Acceptable values are 0 to 1000, inclusive. ||
|| page_token | **string**

Page token for pagination.

The maximum string length in characters is 2000. ||
|#

## ListAssignmentsResponse {#yandex.cloud.organizationmanager.v1.idp.application.radius.ListAssignmentsResponse}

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
|| assignments[] | **[Assignment](#yandex.cloud.organizationmanager.v1.idp.application.radius.Assignment)**

List of assignments. ||
|| next_page_token | **string**

Token for getting the next page of the list. ||
|#

## Assignment {#yandex.cloud.organizationmanager.v1.idp.application.radius.Assignment}

An assignment granting the organization-manager.applications.user role
on a RADIUS application.

#|
||Field | Description ||
|| subject_id | **string**

Required field. ID of the subject being assigned.

The maximum string length in characters is 100. ||
|#