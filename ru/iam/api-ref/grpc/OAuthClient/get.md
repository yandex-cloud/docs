---
editable: false
alternate:
  - href: ru/iam/api-ref/grpc/OAuthClient/get.md
    type: text/markdown
    title: Markdown version
---

# Identity and Access Management API, gRPC: OAuthClientService.Get

Returns the sepcified OAuthClient resource.
To get the list of available OAuthClient resources, make a [List](/docs/iam/api-ref/grpc/OAuthClient/list#List) request.

## gRPC request

**rpc Get ([GetOAuthClientRequest](#yandex.cloud.iam.v1.GetOAuthClientRequest)) returns ([OAuthClient](#yandex.cloud.iam.v1.OAuthClient))**

## GetOAuthClientRequest {#yandex.cloud.iam.v1.GetOAuthClientRequest}

```json
{
  "oauth_client_id": "string"
}
```

#|
||Field | Description ||
|| oauth_client_id | **string**

Required field. ID of the OAuthClient resource to return.
To get the oauth client ID, use a [OAuthClientService.List](/docs/iam/api-ref/grpc/OAuthClient/list#List) request.

The maximum string length in characters is 50. ||
|#

## OAuthClient {#yandex.cloud.iam.v1.OAuthClient}

```json
{
  "id": "string",
  "name": "string",
  "redirect_uris": [
    "string"
  ],
  "scopes": [
    "string"
  ],
  "folder_id": "string",
  "authentication_methods": [
    "string"
  ],
  "status": "Status",
  "post_logout_redirect_uris": [
    "string"
  ],
  "profile_id": "string",
  "pkce_required": "bool",
  "initiate_login_uri": "string"
}
```

An OauthClient resource.

#|
||Field | Description ||
|| id | **string**

ID of the oauth client. ||
|| name | **string**

Name for the oauth client. ||
|| redirect_uris[] | **string**

List of redirect uries allowed for the oauth client. ||
|| scopes[] | **string**

List of oauth scopes requested by the oauth client. ||
|| folder_id | **string**

ID of the folder oauth client belongs to. ||
|| authentication_methods[] | **string**

List of authentication methods allowed for the oauth client. ||
|| status | enum **Status**

Current status of the oauth client.

- `CREATING`: OAuth client is being created.
- `ACTIVE`: OAuth client is active.
- `DELETING`: OAuth client is being deleted. ||
|| post_logout_redirect_uris[] | **string**

List of URIs to which users can be redirected after signing out of the oauth client. ||
|| profile_id | **string**

ID of the profile that defines the set of allowed settings for the oauth client. ||
|| pkce_required | **bool**

Whether PKCE (Proof Key for Code Exchange) is required for the oauth client during the authorization code flow. ||
|| initiate_login_uri | **string**

URI where third-party initiated login requests are sent to the oauth client. ||
|#