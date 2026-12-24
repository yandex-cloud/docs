[Документация Yandex Cloud](../../../../../index.md) > [Yandex Identity Hub](../../../../index.md) > Справочник API > gRPC (англ.) > [Identity Provider API](../index.md) > [PasswordAuth](index.md) > BeginAuthentication

# Identity Provider API, gRPC: PasswordAuthService.BeginAuthentication

Authenticates a RADIUS user via the agent's IAM credentials, without browser sessions or cookies.
Returns a final result. Non-idempotent; do not retry automatically.
The attempt that triggers a temporary password lockout and subsequent attempts blocked by it
fail with the gRPC status RESOURCE_EXHAUSTED.
Malformed requests, agent authorization errors and service failures also return gRPC errors.

## gRPC request

**rpc BeginAuthentication ([BeginAuthenticationRequest](#yandex.cloud.organizationmanager.v1.idp.BeginAuthenticationRequest)) returns ([BeginAuthenticationResponse](#yandex.cloud.organizationmanager.v1.idp.BeginAuthenticationResponse))**

## BeginAuthenticationRequest {#yandex.cloud.organizationmanager.v1.idp.BeginAuthenticationRequest}

```json
{
  "application_id": "string",
  "username": "string",
  "password": "string"
}
```

#|
||Field | Description ||
|| application_id | **string**

Required field. ID of the RADIUS application.

The maximum string length in characters is 50. ||
|| username | **string**

Required field. Full username, including the domain.

The maximum string length in characters is 254. ||
|| password | **string**

Required field. User's password.

The maximum string length in characters is 128. ||
|#

## BeginAuthenticationResponse {#yandex.cloud.organizationmanager.v1.idp.BeginAuthenticationResponse}

```json
{
  "result": "Result"
}
```

#|
||Field | Description ||
|| result | enum **Result**

Authentication outcome. REJECTED does not include a reason.

- `ACCEPTED`: The user was authenticated for the RADIUS application.
- `REJECTED`: The authentication request was rejected. ||
|#