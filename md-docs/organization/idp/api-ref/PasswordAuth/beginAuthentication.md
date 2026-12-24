[Документация Yandex Cloud](../../../../index.md) > [Yandex Identity Hub](../../../index.md) > Справочник API > REST (англ.) > [Identity Provider API](../index.md) > [PasswordAuth](index.md) > BeginAuthentication

# Identity Provider API, REST: PasswordAuth.BeginAuthentication

Authenticates a RADIUS user via the agent's IAM credentials, without browser sessions or cookies.
Returns a final result. Non-idempotent; do not retry automatically.
The attempt that triggers a temporary password lockout and subsequent attempts blocked by it
fail with the gRPC status RESOURCE_EXHAUSTED.
Malformed requests, agent authorization errors and service failures also return gRPC errors.

## HTTP request

```
POST https://organization-manager.api.cloud.yandex.net/organization-manager/v1/idp/application/radius/applications/{applicationId}:beginAuthentication
```

## Path parameters

#|
||Field | Description ||
|| applicationId | **string**

Required field. ID of the RADIUS application.

The maximum string length in characters is 50. ||
|#

## Body parameters {#yandex.cloud.organizationmanager.v1.idp.BeginAuthenticationRequest}

```json
{
  "username": "string",
  "password": "string"
}
```

#|
||Field | Description ||
|| username | **string**

Required field. Full username, including the domain.

The maximum string length in characters is 254. ||
|| password | **string**

Required field. User's password.

The maximum string length in characters is 128. ||
|#

## Response {#yandex.cloud.organizationmanager.v1.idp.BeginAuthenticationResponse}

**HTTP Code: 200 - OK**

```json
{
  "result": "string"
}
```

#|
||Field | Description ||
|| result | **enum** (Result)

Authentication outcome. REJECTED does not include a reason.

- `ACCEPTED`: The user was authenticated for the RADIUS application.
- `REJECTED`: The authentication request was rejected. ||
|#