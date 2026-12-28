---
editable: false
apiPlayground:
  - url: https://cdn.{{ api-host }}/cdn/v1/resources
    method: get
    path: null
    query:
      type: object
      properties:
        folderId:
          description: |-
            **string**
            Required field. ID of the folder to request listing for.
            The maximum string length in characters is 50.
          type: string
        pageSize:
          description: |-
            **string** (int64)
            The maximum number of results per page to return. If the number of available
            results is larger than `pageSize`,
            the service returns a [ListResourcesResponse.nextPageToken](#yandex.cloud.cdn.v1.ListResourcesResponse)
            that can be used to get the next page of results in subsequent list requests.
            The maximum value is 1000.
          type: string
          format: int64
        pageToken:
          description: |-
            **string**
            Page token. To get the next page of results,
            set `pageToken` to the [ListResourcesResponse.nextPageToken](#yandex.cloud.cdn.v1.ListResourcesResponse)
            returned by a previous list request.
            The maximum string length in characters is 100.
          type: string
      required:
        - folderId
      additionalProperties: false
    body: null
    definitions: null
alternate:
  - href: ru/cdn/api-ref/Resource/list.md
    type: text/markdown
    title: Markdown version
---

# Cloud CDN API, REST: Resource.List

Lists CDN resources.

## HTTP request

```
GET https://cdn.{{ api-host }}/cdn/v1/resources
```

## Query parameters {#yandex.cloud.cdn.v1.ListResourcesRequest}

A request to list resources.

#|
||Field | Description ||
|| folderId | **string**

Required field. ID of the folder to request listing for.

The maximum string length in characters is 50. ||
|| pageSize | **string** (int64)

The maximum number of results per page to return. If the number of available
results is larger than `pageSize`,
the service returns a [ListResourcesResponse.nextPageToken](#yandex.cloud.cdn.v1.ListResourcesResponse)
that can be used to get the next page of results in subsequent list requests.

The maximum value is 1000. ||
|| pageToken | **string**

Page token. To get the next page of results,
set `pageToken` to the [ListResourcesResponse.nextPageToken](#yandex.cloud.cdn.v1.ListResourcesResponse)
returned by a previous list request.

The maximum string length in characters is 100. ||
|#

## Response {#yandex.cloud.cdn.v1.ListResourcesResponse}

**HTTP Code: 200 - OK**

```json
{
  "resources": [
    {
      "id": "string",
      "folderId": "string",
      "cname": "string",
      "createdAt": "string",
      "updatedAt": "string",
      "active": "boolean",
      "options": {
        "disableCache": {
          "enabled": "boolean",
          "value": "boolean"
        },
        "edgeCacheSettings": {
          // Includes only one of the fields `value`, `defaultValue`
          "value": {
            "simpleValue": "string",
            "customValues": "object"
          },
          "defaultValue": "string",
          // end of the list of possible fields
          "enabled": "boolean"
        },
        "browserCacheSettings": {
          "enabled": "boolean",
          "value": "string"
        },
        "cacheHttpHeaders": {
          "enabled": "boolean",
          "value": [
            "string"
          ]
        },
        "queryParamsOptions": {
          // Includes only one of the fields `ignoreQueryString`, `queryParamsWhitelist`, `queryParamsBlacklist`
          "ignoreQueryString": {
            "enabled": "boolean",
            "value": "boolean"
          },
          "queryParamsWhitelist": {
            "enabled": "boolean",
            "value": [
              "string"
            ]
          },
          "queryParamsBlacklist": {
            "enabled": "boolean",
            "value": [
              "string"
            ]
          }
          // end of the list of possible fields
        },
        "slice": {
          "enabled": "boolean",
          "value": "boolean"
        },
        "compressionOptions": {
          // Includes only one of the fields `fetchCompressed`, `gzipOn`, `brotliCompression`
          "fetchCompressed": {
            "enabled": "boolean",
            "value": "boolean"
          },
          "gzipOn": {
            "enabled": "boolean",
            "value": "boolean"
          },
          "brotliCompression": {
            "enabled": "boolean",
            "value": [
              "string"
            ]
          }
          // end of the list of possible fields
        },
        "redirectOptions": {
          // Includes only one of the fields `redirectHttpToHttps`, `redirectHttpsToHttp`
          "redirectHttpToHttps": {
            "enabled": "boolean",
            "value": "boolean"
          },
          "redirectHttpsToHttp": {
            "enabled": "boolean",
            "value": "boolean"
          }
          // end of the list of possible fields
        },
        "hostOptions": {
          // Includes only one of the fields `host`, `forwardHostHeader`
          "host": {
            "enabled": "boolean",
            "value": "string"
          },
          "forwardHostHeader": {
            "enabled": "boolean",
            "value": "boolean"
          }
          // end of the list of possible fields
        },
        "staticHeaders": {
          "enabled": "boolean",
          "value": "object"
        },
        "cors": {
          "enabled": "boolean",
          "value": [
            "string"
          ]
        },
        "stale": {
          "enabled": "boolean",
          "value": [
            "string"
          ]
        },
        "allowedHttpMethods": {
          "enabled": "boolean",
          "value": [
            "string"
          ]
        },
        "proxyCacheMethodsSet": {
          "enabled": "boolean",
          "value": "boolean"
        },
        "disableProxyForceRanges": {
          "enabled": "boolean",
          "value": "boolean"
        },
        "staticRequestHeaders": {
          "enabled": "boolean",
          "value": "object"
        },
        "customServerName": {
          "enabled": "boolean",
          "value": "string"
        },
        "ignoreCookie": {
          "enabled": "boolean",
          "value": "boolean"
        },
        "rewrite": {
          "enabled": "boolean",
          "body": "string",
          "flag": "string"
        },
        "secureKey": {
          "enabled": "boolean",
          "key": "string",
          "type": "string"
        },
        "ipAddressAcl": {
          "enabled": "boolean",
          "policyType": "string",
          "exceptedValues": [
            "string"
          ]
        },
        "followRedirects": {
          "enabled": "boolean",
          "codes": [
            "string"
          ],
          "useCustomHost": "boolean"
        },
        "websockets": {
          "enabled": "boolean"
        },
        "headerFilter": {
          "enabled": "boolean",
          "headers": [
            "string"
          ]
        },
        "geoAcl": {
          "enabled": "boolean",
          "mode": "string",
          "countries": [
            "string"
          ]
        },
        "referrerAcl": {
          "enabled": "boolean",
          "mode": "string",
          "referrers": [
            "string"
          ]
        },
        "staticResponse": {
          "enabled": "boolean",
          "code": "string",
          "content": "string"
        },
        "imageResizer": {
          "enabled": "boolean",
          "secrets": {
            "values": [
              "string"
            ]
          }
        },
        "compress": {
          "enabled": "boolean",
          "gzip": {
            "mimeTypes": [
              "string"
            ]
          },
          "brotli": {
            "mimeTypes": [
              "string"
            ]
          }
        }
      },
      "secondaryHostnames": [
        "string"
      ],
      "originGroupId": "string",
      "originGroupName": "string",
      "originProtocol": "string",
      "sslCertificate": {
        "type": "string",
        "status": "string",
        "data": {
          // Includes only one of the fields `cm`
          "cm": {
            "id": "string"
          }
          // end of the list of possible fields
        }
      },
      "labels": "object",
      "providerType": "string",
      "providerCname": "string",
      "tls": {
        "profile": "string"
      }
    }
  ],
  "nextPageToken": "string"
}
```

#|
||Field | Description ||
|| resources[] | **[Resource](#yandex.cloud.cdn.v1.Resource)**

List of the resources ||
|| nextPageToken | **string**

`nextPageToken` token allows you to get the next page of results for list requests.
If the number of results is larger than [ListResourcesRequest.pageSize](#yandex.cloud.cdn.v1.ListResourcesRequest), use
the `nextPageToken` as the value for the [ListResourcesRequest.pageToken](#yandex.cloud.cdn.v1.ListResourcesRequest) query parameter
in the next list request. Each subsequent list request will have its own
`nextPageToken` to continue paging through the results. ||
|#

## Resource {#yandex.cloud.cdn.v1.Resource}

A CDN resource - representation of providers resource.

#|
||Field | Description ||
|| id | **string**

ID of the resource. ||
|| folderId | **string**

Folder id. ||
|| cname | **string**

CDN endpoint CNAME, must be unique among resources. ||
|| createdAt | **string** (date-time)

Creation timestamp.

String in [RFC3339](https://www.ietf.org/rfc/rfc3339.txt) text format. The range of possible values is from
`0001-01-01T00:00:00Z` to `9999-12-31T23:59:59.999999999Z`, i.e. from 0 to 9 digits for fractions of a second.

To work with values in this field, use the APIs described in the
[Protocol Buffers reference](https://developers.google.com/protocol-buffers/docs/reference/overview).
In some languages, built-in datetime utilities do not support nanosecond precision (9 digits). ||
|| updatedAt | **string** (date-time)

Update timestamp.

String in [RFC3339](https://www.ietf.org/rfc/rfc3339.txt) text format. The range of possible values is from
`0001-01-01T00:00:00Z` to `9999-12-31T23:59:59.999999999Z`, i.e. from 0 to 9 digits for fractions of a second.

To work with values in this field, use the APIs described in the
[Protocol Buffers reference](https://developers.google.com/protocol-buffers/docs/reference/overview).
In some languages, built-in datetime utilities do not support nanosecond precision (9 digits). ||
|| active | **boolean**

Flag to create Resource either in active or disabled state.
True - the content from CDN is available to clients.
False - the content from CDN isn't available to clients. ||
|| options | **[ResourceOptions](#yandex.cloud.cdn.v1.ResourceOptions)**

Resource settings and options to tune CDN edge behavior. ||
|| secondaryHostnames[] | **string**

List of secondary hostname strings. ||
|| originGroupId | **string** (int64)

ID of the origin group. ||
|| originGroupName | **string**

Name of the origin group. ||
|| originProtocol | **enum** (OriginProtocol)

Specify the protocol schema to be used in communication with origin.

- `HTTP`: CDN servers will connect to your origin via HTTP.
- `HTTPS`: CDN servers will connect to your origin via HTTPS.
- `MATCH`: Connection protocol will be chosen automatically (content on the
origin source should be available for the CDN both through HTTP and HTTPS). ||
|| sslCertificate | **[SSLCertificate](#yandex.cloud.cdn.v1.SSLCertificate)**

SSL certificate options. ||
|| labels | **object** (map<**string**, **string**>)

Labels of the resource. ||
|| providerType | **string**

Type of the CDN provider for this resource. ||
|| providerCname | **string**

CNAME provided by the CDN provider for this resource. ||
|| tls | **[TLS](#yandex.cloud.cdn.v1.TLS)**

TLS configuration for the resource. ||
|#

## ResourceOptions {#yandex.cloud.cdn.v1.ResourceOptions}

A major set of various resource options.

#|
||Field | Description ||
|| disableCache | **[BoolOption](#yandex.cloud.cdn.v1.ResourceOptions.BoolOption)**

Set up a cache status. ||
|| edgeCacheSettings | **[EdgeCacheSettings](#yandex.cloud.cdn.v1.ResourceOptions.EdgeCacheSettings)**

Set up [EdgeCacheSettings](#yandex.cloud.cdn.v1.ResourceOptions.EdgeCacheSettings). ||
|| browserCacheSettings | **[Int64Option](#yandex.cloud.cdn.v1.ResourceOptions.Int64Option)**

Using [Int64Option](#yandex.cloud.cdn.v1.ResourceOptions.Int64Option). Set up a cache period for the end-users browser.
Content will be cached due to origin settings.
If there are no cache settings on your origin, the content will not be cached.
The list of HTTP response codes that can be cached in browsers: 200, 201, 204, 206, 301, 302, 303, 304, 307, 308.
Other response codes will not be cached.
The default value is 4 days. ||
|| cacheHttpHeaders | **[StringsListOption](#yandex.cloud.cdn.v1.ResourceOptions.StringsListOption)**

List HTTP headers that must be included in responses to clients. ||
|| queryParamsOptions | **[QueryParamsOptions](#yandex.cloud.cdn.v1.ResourceOptions.QueryParamsOptions)**

Set up [QueryParamsOptions](#yandex.cloud.cdn.v1.ResourceOptions.QueryParamsOptions). ||
|| slice | **[BoolOption](#yandex.cloud.cdn.v1.ResourceOptions.BoolOption)**

Files larger than 10 MB will be requested and cached in parts (no larger than 10 MB each part). It reduces time to first byte.
The origin must support HTTP Range requests.
By default the option is disabled. ||
|| compressionOptions | **[CompressionOptions](#yandex.cloud.cdn.v1.ResourceOptions.CompressionOptions)**

Set up compression variant. ||
|| redirectOptions | **[RedirectOptions](#yandex.cloud.cdn.v1.ResourceOptions.RedirectOptions)**

Set up redirects. ||
|| hostOptions | **[HostOptions](#yandex.cloud.cdn.v1.ResourceOptions.HostOptions)**

Set up host parameters. ||
|| staticHeaders | **[StringsMapOption](#yandex.cloud.cdn.v1.ResourceOptions.StringsMapOption)**

Set up static headers that CDN servers send in responses to clients. ||
|| cors | **[StringsListOption](#yandex.cloud.cdn.v1.ResourceOptions.StringsListOption)**

Parameter that lets browsers get access to selected resources from a domain
different to a domain from which the request is received.
[Read more](/docs/cdn/concepts/cors). ||
|| stale | **[StringsListOption](#yandex.cloud.cdn.v1.ResourceOptions.StringsListOption)**

List of errors which instruct CDN servers to serve stale content to clients.
Possible values: `error`, `http_403`, `http_404`, `http_429`, `http_500`, `http_502`, `http_503`, `http_504`, `invalid_header`, `timeout`, `updating`. ||
|| allowedHttpMethods | **[StringsListOption](#yandex.cloud.cdn.v1.ResourceOptions.StringsListOption)**

HTTP methods for your CDN content. By default the following methods
are allowed: GET, HEAD, OPTIONS.
In case some methods are not allowed to the user, they will get the 405
(Method Not Allowed) response. If the method is not supported,
the user gets the 501 (Not Implemented) response. ||
|| proxyCacheMethodsSet | **[BoolOption](#yandex.cloud.cdn.v1.ResourceOptions.BoolOption)**

Allows caching for GET, HEAD and POST requests. ||
|| disableProxyForceRanges | **[BoolOption](#yandex.cloud.cdn.v1.ResourceOptions.BoolOption)**

Disabling proxy force ranges. ||
|| staticRequestHeaders | **[StringsMapOption](#yandex.cloud.cdn.v1.ResourceOptions.StringsMapOption)**

Set up custom headers that CDN servers send in requests to origins.
The Header name field can contain letters (A-Z, a-z), numbers (0-9), dashes (-) and underscores (_).
The Value field can contain letters (A-Z, a-z), numbers (0-9), dashes (-),
underscores (_), slashes (/), colons (:), equal (=), dots (.), and spaces. ||
|| customServerName | **[StringOption](#yandex.cloud.cdn.v1.ResourceOptions.StringOption)**

Wildcard additional CNAME.
If a resource has a wildcard additional CNAME, you can use your own certificate for content delivery via HTTPS. Read-only. ||
|| ignoreCookie | **[BoolOption](#yandex.cloud.cdn.v1.ResourceOptions.BoolOption)**

Using [BoolOption](#yandex.cloud.cdn.v1.ResourceOptions.BoolOption) for ignoring cookie. ||
|| rewrite | **[RewriteOption](#yandex.cloud.cdn.v1.ResourceOptions.RewriteOption)**

Changing or redirecting query paths. ||
|| secureKey | **[SecureKeyOption](#yandex.cloud.cdn.v1.ResourceOptions.SecureKeyOption)**

Secure token to protect contect and limit access by IP addresses and time limits. ||
|| ipAddressAcl | **[IPAddressACLOption](#yandex.cloud.cdn.v1.ResourceOptions.IPAddressACLOption)**

Manage the state of the IP access policy option.
The option controls access to content from the specified IP addresses. ||
|| followRedirects | **[FollowRedirectsOption](#yandex.cloud.cdn.v1.ResourceOptions.FollowRedirectsOption)**

Manage the state of the Redirection from origin option.
If the source returns a redirect, the option lets CDN pull the requested content from the source that was returned in the redirect.
This option works only when origin shielding is activated. ||
|| websockets | **[WebsocketsOption](#yandex.cloud.cdn.v1.ResourceOptions.WebsocketsOption)**

Configuration for WebSocket protocol support. ||
|| headerFilter | **[HeaderFilterOption](#yandex.cloud.cdn.v1.ResourceOptions.HeaderFilterOption)**

Configuration for HTTP response header filtering.
This feature allows controlling which headers from the origin are passed to end users. ||
|| geoAcl | **[GeoACLOption](#yandex.cloud.cdn.v1.ResourceOptions.GeoACLOption)**

Configuration for geographic access control. ||
|| referrerAcl | **[ReferrerACLOption](#yandex.cloud.cdn.v1.ResourceOptions.ReferrerACLOption)**

Configuration for referrer-based access control. ||
|| staticResponse | **[StaticResponseOption](#yandex.cloud.cdn.v1.ResourceOptions.StaticResponseOption)**

Configuration for serving a static HTTP response instead of fetching from origin. ||
|| imageResizer | **[ImageResizerOption](#yandex.cloud.cdn.v1.ResourceOptions.ImageResizerOption)**

Image processing settings for the resource. Enabling image processing requires origin shielding. ||
|| compress | **[CompressOption](#yandex.cloud.cdn.v1.ResourceOptions.CompressOption)**

On-the-fly compression, replaces compression_options.gzip_on and compression_options.brotli_compression.

A resource rule that sets compress replaces the resource's compress as a whole: a codec the rule
doesn't set is off in the rule's location, and a codec it sets uses the rule's mime_types
instead of the resource's, with the same meaning of mime_types.
A rule without compress takes it from the resource.

compression_options.fetch_compressed of the resource or the rule takes precedence over compress.
It can't be enabled together with compress in the same options. ||
|#

## BoolOption {#yandex.cloud.cdn.v1.ResourceOptions.BoolOption}

Set up bool values.

#|
||Field | Description ||
|| enabled | **boolean**

True - the option is enabled and its `value` is applied to the resource.
False - the option is disabled and its default value is used for the resource. ||
|| value | **boolean**

Value of the option. ||
|#

## EdgeCacheSettings {#yandex.cloud.cdn.v1.ResourceOptions.EdgeCacheSettings}

A set of the edge cache parameters.

#|
||Field | Description ||
|| value | **[CachingTimes](#yandex.cloud.cdn.v1.ResourceOptions.CachingTimes)**

Value of the option.

Includes only one of the fields `value`, `defaultValue`. ||
|| defaultValue | **string** (int64)

Content will be cached according to origin cache settings.
The value applies for a response with codes 200, 201, 204, 206, 301, 302, 303, 304, 307, 308
if an origin server does not have caching HTTP headers.
Responses with other codes will not be cached.

Includes only one of the fields `value`, `defaultValue`. ||
|| enabled | **boolean**

True - the option is enabled and its `values_variant` is applied to the resource.
False - the option is disabled and its default value is used for the resource. ||
|#

## CachingTimes {#yandex.cloud.cdn.v1.ResourceOptions.CachingTimes}

A set of the caching response time parameters.

#|
||Field | Description ||
|| simpleValue | **string** (int64)

Caching time for a response with codes 200, 206, 301, 302.
Responses with codes 4xx, 5xx will not be cached. Use `0s` disable to caching.
Use `customValues` field to specify a custom caching time for a response with specific codes. ||
|| customValues | **object** (map<**string**, **string** (int64)>)

Caching time for a response with specific codes. These settings have a higher priority than the value field.
Key: HTTP response code as a string, in the range 100-599 (e.g. `"304"`, `"404"`). Wildcard values such as `any` are not supported.
Value: caching time in seconds as a plain integer (e.g. `0`, `600`). Use `0` to disable caching for a specific response code. ||
|#

## Int64Option {#yandex.cloud.cdn.v1.ResourceOptions.Int64Option}

A set of the numeric parameters.

#|
||Field | Description ||
|| enabled | **boolean**

True - the option is enabled and its `value` is applied to the resource.
False - the option is disabled and its default value is used for the resource. ||
|| value | **string** (int64)

Value of the option. ||
|#

## StringsListOption {#yandex.cloud.cdn.v1.ResourceOptions.StringsListOption}

A set of the string list parameters.

#|
||Field | Description ||
|| enabled | **boolean**

True - the option is enabled and its `value` is applied to the resource.
False - the option is disabled and its default value is used for the resource. ||
|| value[] | **string**

Value of the option. ||
|#

## QueryParamsOptions {#yandex.cloud.cdn.v1.ResourceOptions.QueryParamsOptions}

A set of the query parameters.

#|
||Field | Description ||
|| ignoreQueryString | **[BoolOption](#yandex.cloud.cdn.v1.ResourceOptions.BoolOption)**

Using [BoolOption](#yandex.cloud.cdn.v1.ResourceOptions.BoolOption). Selected by default. Files with different query parameters are cached as objects with the same key regardless of the parameter value.

Includes only one of the fields `ignoreQueryString`, `queryParamsWhitelist`, `queryParamsBlacklist`. ||
|| queryParamsWhitelist | **[StringsListOption](#yandex.cloud.cdn.v1.ResourceOptions.StringsListOption)**

Ignore All Except.
Files with the specified query parameters are cached as objects with different keys,
files with other parameters are cached as objects with the same key.

Includes only one of the fields `ignoreQueryString`, `queryParamsWhitelist`, `queryParamsBlacklist`. ||
|| queryParamsBlacklist | **[StringsListOption](#yandex.cloud.cdn.v1.ResourceOptions.StringsListOption)**

Ignore only. Files with the specified query parameters are cached as objects with the same key,
files with other parameters are cached as objects with different keys.

Includes only one of the fields `ignoreQueryString`, `queryParamsWhitelist`, `queryParamsBlacklist`. ||
|#

## CompressionOptions {#yandex.cloud.cdn.v1.ResourceOptions.CompressionOptions}

A set of the compression variant parameters.

#|
||Field | Description ||
|| fetchCompressed | **[BoolOption](#yandex.cloud.cdn.v1.ResourceOptions.BoolOption)**

The Fetch compressed option helps you to reduce
the bandwidth between origin and CDN servers.
Also, content delivery speed becomes higher because of reducing the time
for compressing files in a CDN.

Includes only one of the fields `fetchCompressed`, `gzipOn`, `brotliCompression`. ||
|| gzipOn | **[BoolOption](#yandex.cloud.cdn.v1.ResourceOptions.BoolOption)**

Using [BoolOption](#yandex.cloud.cdn.v1.ResourceOptions.BoolOption). GZip compression at CDN servers reduces file size by 70% and can be as high as 90%.
Deprecated: use ResourceOptions.compress.

Includes only one of the fields `fetchCompressed`, `gzipOn`, `brotliCompression`. ||
|| brotliCompression | **[StringsListOption](#yandex.cloud.cdn.v1.ResourceOptions.StringsListOption)**

The option allows to compress content with brotli on the CDN's end.
Compression is performed on the Origin Shielding. If a pre-cache server doesn't active for a resource, compression does not occur even if the option is enabled.
Specify the content-type for each type of content you wish to have compressed. CDN servers will request only uncompressed content from the origin.
Deprecated: use ResourceOptions.compress.

Includes only one of the fields `fetchCompressed`, `gzipOn`, `brotliCompression`. ||
|#

## RedirectOptions {#yandex.cloud.cdn.v1.ResourceOptions.RedirectOptions}

A set of the redirect parameters.

#|
||Field | Description ||
|| redirectHttpToHttps | **[BoolOption](#yandex.cloud.cdn.v1.ResourceOptions.BoolOption)**

Using [BoolOption](#yandex.cloud.cdn.v1.ResourceOptions.BoolOption). Set up a redirect from HTTPS to HTTP.

Includes only one of the fields `redirectHttpToHttps`, `redirectHttpsToHttp`. ||
|| redirectHttpsToHttp | **[BoolOption](#yandex.cloud.cdn.v1.ResourceOptions.BoolOption)**

Using [BoolOption](#yandex.cloud.cdn.v1.ResourceOptions.BoolOption). Set up a redirect from HTTP to HTTPS.
Deprecated: Use of redirect_https_to_http is deprecated.

Includes only one of the fields `redirectHttpToHttps`, `redirectHttpsToHttp`. ||
|#

## HostOptions {#yandex.cloud.cdn.v1.ResourceOptions.HostOptions}

A set of the host parameters.

#|
||Field | Description ||
|| host | **[StringOption](#yandex.cloud.cdn.v1.ResourceOptions.StringOption)**

Custom value for the Host header.
Your server must be able to process requests with the chosen header.
Default value (if [StringOption.enabled](#yandex.cloud.cdn.v1.ResourceOptions.StringOption) is `false`) is [Resource.cname](#yandex.cloud.cdn.v1.Resource).

Includes only one of the fields `host`, `forwardHostHeader`. ||
|| forwardHostHeader | **[BoolOption](#yandex.cloud.cdn.v1.ResourceOptions.BoolOption)**

Using [BoolOption](#yandex.cloud.cdn.v1.ResourceOptions.BoolOption). Choose the Forward Host header option if is important to send in the request to the Origin
the same Host header as was sent in the request to CDN server.

Includes only one of the fields `host`, `forwardHostHeader`. ||
|#

## StringOption {#yandex.cloud.cdn.v1.ResourceOptions.StringOption}

A set of the string parameters.

#|
||Field | Description ||
|| enabled | **boolean**

True - the option is enabled and its `value` is applied to the resource.
False - the option is disabled and its default value is used for the resource. ||
|| value | **string**

Value of the option. ||
|#

## StringsMapOption {#yandex.cloud.cdn.v1.ResourceOptions.StringsMapOption}

A set of the strings map parameters.

#|
||Field | Description ||
|| enabled | **boolean**

True - the option is enabled and its `value` is applied to the resource.
False - the option is disabled and its default value is used for the resource. ||
|| value | **object** (map<**string**, **string**>)

Value of the option. ||
|#

## RewriteOption {#yandex.cloud.cdn.v1.ResourceOptions.RewriteOption}

An option for changing or redirecting query paths.

#|
||Field | Description ||
|| enabled | **boolean**

True - the option is enabled and its `flag` is applied to the resource.
False - the option is disabled and its default value of the `flag` is used for the resource. ||
|| body | **string**

Pattern for rewrite.
The value must have the following format: `<source path> <destination path>`, where both paths are regular expressions which use at least one group. E.g., `/foo/(.*) /bar/$1`. ||
|| flag | **enum** (RewriteFlag)

Break flag is applied to the option by default.
It is not shown in the field.

- `LAST`: Stops processing of the current set of ngx_http_rewrite_module directives and
starts a search for a new location matching changed URI.
- `BREAK`: Stops processing of the current set of the Rewrite option.
- `REDIRECT`: Returns a temporary redirect with the 302 code; It is used when a replacement string does not start
with "http://", "https://", or "$scheme".
- `PERMANENT`: Returns a permanent redirect with the 301 code. ||
|#

## SecureKeyOption {#yandex.cloud.cdn.v1.ResourceOptions.SecureKeyOption}

#|
||Field | Description ||
|| enabled | **boolean**

True - the option is enabled and its [flag](#yandex.cloud.cdn.v1.ResourceOptions.RewriteOption) is applied to the resource.
False - the option is disabled and its default value of the [flag](#yandex.cloud.cdn.v1.ResourceOptions.RewriteOption) is used for the resource. ||
|| key | **string**

The key for the URL signing. ||
|| type | **enum** (SecureKeyURLType)

The type of the URL signing. The URL could be available for all IP addresses or for the only one IP.

- `ENABLE_IP_SIGNING`: Use scpecific IP address in URL signing. URL will be availible only for this IP.
- `DISABLE_IP_SIGNING`: Sign URL without using IP address. URL will be available for all IP addresses. ||
|#

## IPAddressACLOption {#yandex.cloud.cdn.v1.ResourceOptions.IPAddressACLOption}

#|
||Field | Description ||
|| enabled | **boolean**

True - the option is enabled and its [flag](#yandex.cloud.cdn.v1.ResourceOptions.RewriteOption) is applied to the resource.
False - the option is disabled and its default value of the [flag](#yandex.cloud.cdn.v1.ResourceOptions.RewriteOption) is used for the resource. ||
|| policyType | **enum** (PolicyType)

The policy type. One of allow or deny value.

- `POLICY_TYPE_ALLOW`: Allow access to all IP addresses except the ones specified in the excepted_values field.
- `POLICY_TYPE_DENY`: Block access to all IP addresses except the ones specified in the excepted_values field. ||
|| exceptedValues[] | **string**

The list of IP addresses to be allowed or denied. ||
|#

## FollowRedirectsOption {#yandex.cloud.cdn.v1.ResourceOptions.FollowRedirectsOption}

#|
||Field | Description ||
|| enabled | **boolean**

True - the option is enabled and its [flag](#yandex.cloud.cdn.v1.ResourceOptions.RewriteOption) is applied to the resource.
False - the option is disabled and its default value of the [flag](#yandex.cloud.cdn.v1.ResourceOptions.RewriteOption) is used for the resource. ||
|| codes[] | **string** (int64)

Add the redirect HTTP status codes that the source returns. ||
|| useCustomHost | **boolean**

Use the redirect target domain as a Host header, or leave it the same as the value of the Change Host header option. ||
|#

## WebsocketsOption {#yandex.cloud.cdn.v1.ResourceOptions.WebsocketsOption}

#|
||Field | Description ||
|| enabled | **boolean**

Enables or disables feature. ||
|#

## HeaderFilterOption {#yandex.cloud.cdn.v1.ResourceOptions.HeaderFilterOption}

#|
||Field | Description ||
|| enabled | **boolean**

Enables or disables feature. ||
|| headers[] | **string**

Whitelist of headers. ||
|#

## GeoACLOption {#yandex.cloud.cdn.v1.ResourceOptions.GeoACLOption}

#|
||Field | Description ||
|| enabled | **boolean**

Enables or disables the Geo ACL option. ||
|| mode | **enum** (Mode)

Mode of the Geo ACL.

- `MODE_ALLOW`: Allow access to all specified countries.
- `MODE_DENY`: Deny access to all specified countries. ||
|| countries[] | **string**

List of country codes (ISO 3166, uppercase). ||
|#

## ReferrerACLOption {#yandex.cloud.cdn.v1.ResourceOptions.ReferrerACLOption}

#|
||Field | Description ||
|| enabled | **boolean**

Enables or disables feature. ||
|| mode | **enum** (Mode)

Access mode for the referrer list.

- `MODE_ALLOW`: Allow access to all specified referrers.
- `MODE_DENY`: Deny access to all specified referrers. ||
|| referrers[] | **string**

List of referer patterns. Supports three types of values:
1. Domain without scheme with or without query, e.g. "google.com", "ya.ru/abc"
2. Wildcard pattern with dot separator, e.g. "*.hello.com", "staging.*"
Note: dot must be present before or after `*` (so "*abc.com" is NOT valid)
3. Regular expression starting with `~`, e.g. "~^prod\..*\.company.org/abc" ||
|#

## StaticResponseOption {#yandex.cloud.cdn.v1.ResourceOptions.StaticResponseOption}

#|
||Field | Description ||
|| enabled | **boolean**

Enables or disables feature. ||
|| code | **string** (int64)

HTTP status code. ||
|| content | **string**

A string containing the response content.
For 3xx - Location header
For other codes - body ||
|#

## ImageResizerOption {#yandex.cloud.cdn.v1.ResourceOptions.ImageResizerOption}

#|
||Field | Description ||
|| enabled | **boolean**

Enables image processing. Setting this to false keeps the signing keys. ||
|| secrets | **[ImageResizerSecrets](#yandex.cloud.cdn.v1.ImageResizerSecrets)**

Replaces the signing keys. Omit to keep them or supply an empty list to clear them. ||
|#

## ImageResizerSecrets {#yandex.cloud.cdn.v1.ImageResizerSecrets}

#|
||Field | Description ||
|| values[] | **string**

Up to four signing keys of at most 256 bytes each. ||
|#

## CompressOption {#yandex.cloud.cdn.v1.ResourceOptions.CompressOption}

On-the-fly compression on CDN servers, with its own list of MIME types for every codec.
A codec is enabled if its field is set. A type listed under several codecs is compressed with
the one the client accepts; Brotli is preferred over GZip.

#|
||Field | Description ||
|| enabled | **boolean**

Turns on-the-fly compression on or off. If false, nothing is compressed even if gzip or brotli is set.
If true, at least one of gzip and brotli must be set. ||
|| gzip | **[CodecOption](#yandex.cloud.cdn.v1.ResourceOptions.CompressOption.CodecOption)**

GZip compression settings. Leave unset to keep GZip off. ||
|| brotli | **[CodecOption](#yandex.cloud.cdn.v1.ResourceOptions.CompressOption.CodecOption)**

Brotli compression settings. Leave unset to keep Brotli off. ||
|#

## CodecOption {#yandex.cloud.cdn.v1.ResourceOptions.CompressOption.CodecOption}

#|
||Field | Description ||
|| mimeTypes[] | **string**

MIME types the codec compresses. Leave empty to let the CDN choose them.
text/html is always compressed while the codec is enabled. ||
|#

## SSLCertificate {#yandex.cloud.cdn.v1.SSLCertificate}

A SSL certificate parameters.

#|
||Field | Description ||
|| type | **enum** (SSLCertificateType)

Type of the certificate.

- `DONT_USE`: No SSL certificate is added, the requests are sent via HTTP.
- `LETS_ENCRYPT_GCORE`: The option is deprecated. Works only if you have already pointed your domain name to the protected IP address in your DNS.
- `CM`: Add your SSL certificate by uploading the certificate in PEM format and your private key. ||
|| status | **enum** (SSLCertificateStatus)

Active status.

- `READY`: SSL certificate is ready to use.
- `CREATING`: The option is deprecated. SSL certificate is creating. ||
|| data | **[SSLCertificateData](#yandex.cloud.cdn.v1.SSLCertificateData)**

Certificate data. ||
|#

## SSLCertificateData {#yandex.cloud.cdn.v1.SSLCertificateData}

A certificate data parameters.

#|
||Field | Description ||
|| cm | **[SSLCertificateCMData](#yandex.cloud.cdn.v1.SSLCertificateCMData)**

Custom (add your SSL certificate by uploading the certificate
in PEM format and your private key).

Includes only one of the fields `cm`. ||
|#

## SSLCertificateCMData {#yandex.cloud.cdn.v1.SSLCertificateCMData}

A certificate data custom parameters.

#|
||Field | Description ||
|| id | **string**

ID of the custom certificate. ||
|#

## TLS {#yandex.cloud.cdn.v1.TLS}

#|
||Field | Description ||
|| profile | **enum** (Profile)

TLS profile used for the resource.

- `PROFILE_COMPATIBLE`: TLSv1.2+, less secure
- `PROFILE_LEGACY`: TLSv1+, excluding most vulnerable
- `PROFILE_SECURE`: TLSv1.2+, most secure
- `PROFILE_STRICT`: TLSv1.3 only ||
|#