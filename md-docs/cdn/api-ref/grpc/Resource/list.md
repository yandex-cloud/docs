[Документация Yandex Cloud](../../../../index.md) > [Yandex Cloud CDN](../../../index.md) > Справочник API > [gRPC (англ.)](../index.md) > [Resource](index.md) > List

# Cloud CDN API, gRPC: ResourceService.List

Lists CDN resources.

## gRPC request

**rpc List ([ListResourcesRequest](#yandex.cloud.cdn.v1.ListResourcesRequest)) returns ([ListResourcesResponse](#yandex.cloud.cdn.v1.ListResourcesResponse))**

## ListResourcesRequest {#yandex.cloud.cdn.v1.ListResourcesRequest}

```json
{
  "folder_id": "string",
  "page_size": "int64",
  "page_token": "string"
}
```

A request to list resources.

#|
||Field | Description ||
|| folder_id | **string**

Required field. ID of the folder to request listing for.

The maximum string length in characters is 50. ||
|| page_size | **int64**

The maximum number of results per page to return. If the number of available
results is larger than `page_size`,
the service returns a [ListResourcesResponse.next_page_token](#yandex.cloud.cdn.v1.ListResourcesResponse)
that can be used to get the next page of results in subsequent list requests.

The maximum value is 1000. ||
|| page_token | **string**

Page token. To get the next page of results,
set `page_token` to the [ListResourcesResponse.next_page_token](#yandex.cloud.cdn.v1.ListResourcesResponse)
returned by a previous list request.

The maximum string length in characters is 100. ||
|#

## ListResourcesResponse {#yandex.cloud.cdn.v1.ListResourcesResponse}

```json
{
  "resources": [
    {
      "id": "string",
      "folder_id": "string",
      "cname": "string",
      "created_at": "google.protobuf.Timestamp",
      "updated_at": "google.protobuf.Timestamp",
      "active": "bool",
      "options": {
        "disable_cache": {
          "enabled": "bool",
          "value": "bool"
        },
        "edge_cache_settings": {
          // Includes only one of the fields `value`, `default_value`
          "value": {
            "simple_value": "int64",
            "custom_values": "map<string, int64>"
          },
          "default_value": "int64",
          // end of the list of possible fields
          "enabled": "bool"
        },
        "browser_cache_settings": {
          "enabled": "bool",
          "value": "int64"
        },
        "cache_http_headers": {
          "enabled": "bool",
          "value": [
            "string"
          ]
        },
        "query_params_options": {
          // Includes only one of the fields `ignore_query_string`, `query_params_whitelist`, `query_params_blacklist`
          "ignore_query_string": {
            "enabled": "bool",
            "value": "bool"
          },
          "query_params_whitelist": {
            "enabled": "bool",
            "value": [
              "string"
            ]
          },
          "query_params_blacklist": {
            "enabled": "bool",
            "value": [
              "string"
            ]
          }
          // end of the list of possible fields
        },
        "slice": {
          "enabled": "bool",
          "value": "bool"
        },
        "compression_options": {
          // Includes only one of the fields `fetch_compressed`, `gzip_on`, `brotli_compression`
          "fetch_compressed": {
            "enabled": "bool",
            "value": "bool"
          },
          "gzip_on": {
            "enabled": "bool",
            "value": "bool"
          },
          "brotli_compression": {
            "enabled": "bool",
            "value": [
              "string"
            ]
          }
          // end of the list of possible fields
        },
        "redirect_options": {
          // Includes only one of the fields `redirect_http_to_https`, `redirect_https_to_http`
          "redirect_http_to_https": {
            "enabled": "bool",
            "value": "bool"
          },
          "redirect_https_to_http": {
            "enabled": "bool",
            "value": "bool"
          }
          // end of the list of possible fields
        },
        "host_options": {
          // Includes only one of the fields `host`, `forward_host_header`
          "host": {
            "enabled": "bool",
            "value": "string"
          },
          "forward_host_header": {
            "enabled": "bool",
            "value": "bool"
          }
          // end of the list of possible fields
        },
        "static_headers": {
          "enabled": "bool",
          "value": "map<string, string>"
        },
        "cors": {
          "enabled": "bool",
          "value": [
            "string"
          ]
        },
        "stale": {
          "enabled": "bool",
          "value": [
            "string"
          ]
        },
        "allowed_http_methods": {
          "enabled": "bool",
          "value": [
            "string"
          ]
        },
        "proxy_cache_methods_set": {
          "enabled": "bool",
          "value": "bool"
        },
        "disable_proxy_force_ranges": {
          "enabled": "bool",
          "value": "bool"
        },
        "static_request_headers": {
          "enabled": "bool",
          "value": "map<string, string>"
        },
        "custom_server_name": {
          "enabled": "bool",
          "value": "string"
        },
        "ignore_cookie": {
          "enabled": "bool",
          "value": "bool"
        },
        "rewrite": {
          "enabled": "bool",
          "body": "string",
          "flag": "RewriteFlag"
        },
        "secure_key": {
          "enabled": "bool",
          "key": "string",
          "type": "SecureKeyURLType"
        },
        "ip_address_acl": {
          "enabled": "bool",
          "policy_type": "PolicyType",
          "excepted_values": [
            "string"
          ]
        },
        "follow_redirects": {
          "enabled": "bool",
          "codes": [
            "int64"
          ],
          "use_custom_host": "bool"
        },
        "websockets": {
          "enabled": "bool"
        },
        "header_filter": {
          "enabled": "bool",
          "headers": [
            "string"
          ]
        },
        "geo_acl": {
          "enabled": "bool",
          "mode": "Mode",
          "countries": [
            "string"
          ]
        },
        "referrer_acl": {
          "enabled": "bool",
          "mode": "Mode",
          "referrers": [
            "string"
          ]
        },
        "static_response": {
          "enabled": "bool",
          "code": "int64",
          "content": "string"
        },
        "image_resizer": {
          "enabled": "google.protobuf.BoolValue",
          "secrets": {
            "values": [
              "string"
            ]
          }
        },
        "compress": {
          "enabled": "bool",
          "gzip": {
            "mime_types": [
              "string"
            ]
          },
          "brotli": {
            "mime_types": [
              "string"
            ]
          }
        }
      },
      "secondary_hostnames": [
        "string"
      ],
      "origin_group_id": "int64",
      "origin_group_name": "string",
      "origin_protocol": "OriginProtocol",
      "ssl_certificate": {
        "type": "SSLCertificateType",
        "status": "SSLCertificateStatus",
        "data": {
          // Includes only one of the fields `cm`
          "cm": {
            "id": "string"
          }
          // end of the list of possible fields
        }
      },
      "labels": "map<string, string>",
      "provider_type": "string",
      "provider_cname": "string",
      "tls": {
        "profile": "Profile"
      }
    }
  ],
  "next_page_token": "string"
}
```

#|
||Field | Description ||
|| resources[] | **[Resource](#yandex.cloud.cdn.v1.Resource)**

List of the resources ||
|| next_page_token | **string**

`next_page_token` token allows you to get the next page of results for list requests.
If the number of results is larger than [ListResourcesRequest.page_size](#yandex.cloud.cdn.v1.ListResourcesRequest), use
the `next_page_token` as the value for the [ListResourcesRequest.page_token](#yandex.cloud.cdn.v1.ListResourcesRequest) query parameter
in the next list request. Each subsequent list request will have its own
`next_page_token` to continue paging through the results. ||
|#

## Resource {#yandex.cloud.cdn.v1.Resource}

A CDN resource - representation of providers resource.

#|
||Field | Description ||
|| id | **string**

ID of the resource. ||
|| folder_id | **string**

Folder id. ||
|| cname | **string**

CDN endpoint CNAME, must be unique among resources. ||
|| created_at | **[google.protobuf.Timestamp](https://developers.google.com/protocol-buffers/docs/reference/google.protobuf#timestamp)**

Creation timestamp. ||
|| updated_at | **[google.protobuf.Timestamp](https://developers.google.com/protocol-buffers/docs/reference/google.protobuf#timestamp)**

Update timestamp. ||
|| active | **bool**

Flag to create Resource either in active or disabled state.
True - the content from CDN is available to clients.
False - the content from CDN isn't available to clients. ||
|| options | **[ResourceOptions](#yandex.cloud.cdn.v1.ResourceOptions)**

Resource settings and options to tune CDN edge behavior. ||
|| secondary_hostnames[] | **string**

List of secondary hostname strings. ||
|| origin_group_id | **int64**

ID of the origin group. ||
|| origin_group_name | **string**

Name of the origin group. ||
|| origin_protocol | enum **OriginProtocol**

Specify the protocol schema to be used in communication with origin.

- `HTTP`: CDN servers will connect to your origin via HTTP.
- `HTTPS`: CDN servers will connect to your origin via HTTPS.
- `MATCH`: Connection protocol will be chosen automatically (content on the
origin source should be available for the CDN both through HTTP and HTTPS). ||
|| ssl_certificate | **[SSLCertificate](#yandex.cloud.cdn.v1.SSLCertificate)**

SSL certificate options. ||
|| labels | **object** (map<**string**, **string**>)

Labels of the resource. ||
|| provider_type | **string**

Type of the CDN provider for this resource. ||
|| provider_cname | **string**

CNAME provided by the CDN provider for this resource. ||
|| tls | **[TLS](#yandex.cloud.cdn.v1.TLS)**

TLS configuration for the resource. ||
|#

## ResourceOptions {#yandex.cloud.cdn.v1.ResourceOptions}

A major set of various resource options.

#|
||Field | Description ||
|| disable_cache | **[BoolOption](#yandex.cloud.cdn.v1.ResourceOptions.BoolOption)**

Set up a cache status. ||
|| edge_cache_settings | **[EdgeCacheSettings](#yandex.cloud.cdn.v1.ResourceOptions.EdgeCacheSettings)**

Set up [EdgeCacheSettings](#yandex.cloud.cdn.v1.ResourceOptions.EdgeCacheSettings). ||
|| browser_cache_settings | **[Int64Option](#yandex.cloud.cdn.v1.ResourceOptions.Int64Option)**

Using [Int64Option](#yandex.cloud.cdn.v1.ResourceOptions.Int64Option). Set up a cache period for the end-users browser.
Content will be cached due to origin settings.
If there are no cache settings on your origin, the content will not be cached.
The list of HTTP response codes that can be cached in browsers: 200, 201, 204, 206, 301, 302, 303, 304, 307, 308.
Other response codes will not be cached.
The default value is 4 days. ||
|| cache_http_headers | **[StringsListOption](#yandex.cloud.cdn.v1.ResourceOptions.StringsListOption)**

List HTTP headers that must be included in responses to clients. ||
|| query_params_options | **[QueryParamsOptions](#yandex.cloud.cdn.v1.ResourceOptions.QueryParamsOptions)**

Set up [QueryParamsOptions](#yandex.cloud.cdn.v1.ResourceOptions.QueryParamsOptions). ||
|| slice | **[BoolOption](#yandex.cloud.cdn.v1.ResourceOptions.BoolOption)**

Files larger than 10 MB will be requested and cached in parts (no larger than 10 MB each part). It reduces time to first byte.
The origin must support HTTP Range requests.
By default the option is disabled. ||
|| compression_options | **[CompressionOptions](#yandex.cloud.cdn.v1.ResourceOptions.CompressionOptions)**

Set up compression variant. ||
|| redirect_options | **[RedirectOptions](#yandex.cloud.cdn.v1.ResourceOptions.RedirectOptions)**

Set up redirects. ||
|| host_options | **[HostOptions](#yandex.cloud.cdn.v1.ResourceOptions.HostOptions)**

Set up host parameters. ||
|| static_headers | **[StringsMapOption](#yandex.cloud.cdn.v1.ResourceOptions.StringsMapOption)**

Set up static headers that CDN servers send in responses to clients. ||
|| cors | **[StringsListOption](#yandex.cloud.cdn.v1.ResourceOptions.StringsListOption)**

Parameter that lets browsers get access to selected resources from a domain
different to a domain from which the request is received.
[Read more](../../../concepts/cors.md). ||
|| stale | **[StringsListOption](#yandex.cloud.cdn.v1.ResourceOptions.StringsListOption)**

List of errors which instruct CDN servers to serve stale content to clients.
Possible values: `error`, `http_403`, `http_404`, `http_429`, `http_500`, `http_502`, `http_503`, `http_504`, `invalid_header`, `timeout`, `updating`. ||
|| allowed_http_methods | **[StringsListOption](#yandex.cloud.cdn.v1.ResourceOptions.StringsListOption)**

HTTP methods for your CDN content. By default the following methods
are allowed: GET, HEAD, OPTIONS.
In case some methods are not allowed to the user, they will get the 405
(Method Not Allowed) response. If the method is not supported,
the user gets the 501 (Not Implemented) response. ||
|| proxy_cache_methods_set | **[BoolOption](#yandex.cloud.cdn.v1.ResourceOptions.BoolOption)**

Allows caching for GET, HEAD and POST requests. ||
|| disable_proxy_force_ranges | **[BoolOption](#yandex.cloud.cdn.v1.ResourceOptions.BoolOption)**

Disabling proxy force ranges. ||
|| static_request_headers | **[StringsMapOption](#yandex.cloud.cdn.v1.ResourceOptions.StringsMapOption)**

Set up custom headers that CDN servers send in requests to origins.
The Header name field can contain letters (A-Z, a-z), numbers (0-9), dashes (-) and underscores (_).
The Value field can contain letters (A-Z, a-z), numbers (0-9), dashes (-),
underscores (_), slashes (/), colons (:), equal (=), dots (.), and spaces. ||
|| custom_server_name | **[StringOption](#yandex.cloud.cdn.v1.ResourceOptions.StringOption)**

Wildcard additional CNAME.
If a resource has a wildcard additional CNAME, you can use your own certificate for content delivery via HTTPS. Read-only. ||
|| ignore_cookie | **[BoolOption](#yandex.cloud.cdn.v1.ResourceOptions.BoolOption)**

Using [BoolOption](#yandex.cloud.cdn.v1.ResourceOptions.BoolOption) for ignoring cookie. ||
|| rewrite | **[RewriteOption](#yandex.cloud.cdn.v1.ResourceOptions.RewriteOption)**

Changing or redirecting query paths. ||
|| secure_key | **[SecureKeyOption](#yandex.cloud.cdn.v1.ResourceOptions.SecureKeyOption)**

Secure token to protect contect and limit access by IP addresses and time limits. ||
|| ip_address_acl | **[IPAddressACLOption](#yandex.cloud.cdn.v1.ResourceOptions.IPAddressACLOption)**

Manage the state of the IP access policy option.
The option controls access to content from the specified IP addresses. ||
|| follow_redirects | **[FollowRedirectsOption](#yandex.cloud.cdn.v1.ResourceOptions.FollowRedirectsOption)**

Manage the state of the Redirection from origin option.
If the source returns a redirect, the option lets CDN pull the requested content from the source that was returned in the redirect.
This option works only when origin shielding is activated. ||
|| websockets | **[WebsocketsOption](#yandex.cloud.cdn.v1.ResourceOptions.WebsocketsOption)**

Configuration for WebSocket protocol support. ||
|| header_filter | **[HeaderFilterOption](#yandex.cloud.cdn.v1.ResourceOptions.HeaderFilterOption)**

Configuration for HTTP response header filtering.
This feature allows controlling which headers from the origin are passed to end users. ||
|| geo_acl | **[GeoACLOption](#yandex.cloud.cdn.v1.ResourceOptions.GeoACLOption)**

Configuration for geographic access control. ||
|| referrer_acl | **[ReferrerACLOption](#yandex.cloud.cdn.v1.ResourceOptions.ReferrerACLOption)**

Configuration for referrer-based access control. ||
|| static_response | **[StaticResponseOption](#yandex.cloud.cdn.v1.ResourceOptions.StaticResponseOption)**

Configuration for serving a static HTTP response instead of fetching from origin. ||
|| image_resizer | **[ImageResizerOption](#yandex.cloud.cdn.v1.ResourceOptions.ImageResizerOption)**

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
|| enabled | **bool**

True - the option is enabled and its `value` is applied to the resource.
False - the option is disabled and its default value is used for the resource. ||
|| value | **bool**

Value of the option. ||
|#

## EdgeCacheSettings {#yandex.cloud.cdn.v1.ResourceOptions.EdgeCacheSettings}

A set of the edge cache parameters.

#|
||Field | Description ||
|| value | **[CachingTimes](#yandex.cloud.cdn.v1.ResourceOptions.CachingTimes)**

Value of the option.

Includes only one of the fields `value`, `default_value`. ||
|| default_value | **int64**

Content will be cached according to origin cache settings.
The value applies for a response with codes 200, 201, 204, 206, 301, 302, 303, 304, 307, 308
if an origin server does not have caching HTTP headers.
Responses with other codes will not be cached.

Includes only one of the fields `value`, `default_value`. ||
|| enabled | **bool**

True - the option is enabled and its `values_variant` is applied to the resource.
False - the option is disabled and its default value is used for the resource. ||
|#

## CachingTimes {#yandex.cloud.cdn.v1.ResourceOptions.CachingTimes}

A set of the caching response time parameters.

#|
||Field | Description ||
|| simple_value | **int64**

Caching time for a response with codes 200, 206, 301, 302.
Responses with codes 4xx, 5xx will not be cached. Use `0s` disable to caching.
Use `custom_values` field to specify a custom caching time for a response with specific codes. ||
|| custom_values | **object** (map<**string**, **int64**>)

Caching time for a response with specific codes. These settings have a higher priority than the value field.
Key: HTTP response code as a string, in the range 100-599 (e.g. `"304"`, `"404"`). Wildcard values such as `any` are not supported.
Value: caching time in seconds as a plain integer (e.g. `0`, `600`). Use `0` to disable caching for a specific response code. ||
|#

## Int64Option {#yandex.cloud.cdn.v1.ResourceOptions.Int64Option}

A set of the numeric parameters.

#|
||Field | Description ||
|| enabled | **bool**

True - the option is enabled and its `value` is applied to the resource.
False - the option is disabled and its default value is used for the resource. ||
|| value | **int64**

Value of the option. ||
|#

## StringsListOption {#yandex.cloud.cdn.v1.ResourceOptions.StringsListOption}

A set of the string list parameters.

#|
||Field | Description ||
|| enabled | **bool**

True - the option is enabled and its `value` is applied to the resource.
False - the option is disabled and its default value is used for the resource. ||
|| value[] | **string**

Value of the option. ||
|#

## QueryParamsOptions {#yandex.cloud.cdn.v1.ResourceOptions.QueryParamsOptions}

A set of the query parameters.

#|
||Field | Description ||
|| ignore_query_string | **[BoolOption](#yandex.cloud.cdn.v1.ResourceOptions.BoolOption)**

Using [BoolOption](#yandex.cloud.cdn.v1.ResourceOptions.BoolOption). Selected by default. Files with different query parameters are cached as objects with the same key regardless of the parameter value.

Includes only one of the fields `ignore_query_string`, `query_params_whitelist`, `query_params_blacklist`. ||
|| query_params_whitelist | **[StringsListOption](#yandex.cloud.cdn.v1.ResourceOptions.StringsListOption)**

Ignore All Except.
Files with the specified query parameters are cached as objects with different keys,
files with other parameters are cached as objects with the same key.

Includes only one of the fields `ignore_query_string`, `query_params_whitelist`, `query_params_blacklist`. ||
|| query_params_blacklist | **[StringsListOption](#yandex.cloud.cdn.v1.ResourceOptions.StringsListOption)**

Ignore only. Files with the specified query parameters are cached as objects with the same key,
files with other parameters are cached as objects with different keys.

Includes only one of the fields `ignore_query_string`, `query_params_whitelist`, `query_params_blacklist`. ||
|#

## CompressionOptions {#yandex.cloud.cdn.v1.ResourceOptions.CompressionOptions}

A set of the compression variant parameters.

#|
||Field | Description ||
|| fetch_compressed | **[BoolOption](#yandex.cloud.cdn.v1.ResourceOptions.BoolOption)**

The Fetch compressed option helps you to reduce
the bandwidth between origin and CDN servers.
Also, content delivery speed becomes higher because of reducing the time
for compressing files in a CDN.

Includes only one of the fields `fetch_compressed`, `gzip_on`, `brotli_compression`. ||
|| gzip_on | **[BoolOption](#yandex.cloud.cdn.v1.ResourceOptions.BoolOption)**

Using [BoolOption](#yandex.cloud.cdn.v1.ResourceOptions.BoolOption). GZip compression at CDN servers reduces file size by 70% and can be as high as 90%.
Deprecated: use ResourceOptions.compress.

Includes only one of the fields `fetch_compressed`, `gzip_on`, `brotli_compression`. ||
|| brotli_compression | **[StringsListOption](#yandex.cloud.cdn.v1.ResourceOptions.StringsListOption)**

The option allows to compress content with brotli on the CDN's end.
Compression is performed on the Origin Shielding. If a pre-cache server doesn't active for a resource, compression does not occur even if the option is enabled.
Specify the content-type for each type of content you wish to have compressed. CDN servers will request only uncompressed content from the origin.
Deprecated: use ResourceOptions.compress.

Includes only one of the fields `fetch_compressed`, `gzip_on`, `brotli_compression`. ||
|#

## RedirectOptions {#yandex.cloud.cdn.v1.ResourceOptions.RedirectOptions}

A set of the redirect parameters.

#|
||Field | Description ||
|| redirect_http_to_https | **[BoolOption](#yandex.cloud.cdn.v1.ResourceOptions.BoolOption)**

Using [BoolOption](#yandex.cloud.cdn.v1.ResourceOptions.BoolOption). Set up a redirect from HTTPS to HTTP.

Includes only one of the fields `redirect_http_to_https`, `redirect_https_to_http`. ||
|| redirect_https_to_http | **[BoolOption](#yandex.cloud.cdn.v1.ResourceOptions.BoolOption)**

Using [BoolOption](#yandex.cloud.cdn.v1.ResourceOptions.BoolOption). Set up a redirect from HTTP to HTTPS.
Deprecated: Use of redirect_https_to_http is deprecated.

Includes only one of the fields `redirect_http_to_https`, `redirect_https_to_http`. ||
|#

## HostOptions {#yandex.cloud.cdn.v1.ResourceOptions.HostOptions}

A set of the host parameters.

#|
||Field | Description ||
|| host | **[StringOption](#yandex.cloud.cdn.v1.ResourceOptions.StringOption)**

Custom value for the Host header.
Your server must be able to process requests with the chosen header.
Default value (if [StringOption.enabled](#yandex.cloud.cdn.v1.ResourceOptions.StringOption) is `false`) is [Resource.cname](#yandex.cloud.cdn.v1.Resource).

Includes only one of the fields `host`, `forward_host_header`. ||
|| forward_host_header | **[BoolOption](#yandex.cloud.cdn.v1.ResourceOptions.BoolOption)**

Using [BoolOption](#yandex.cloud.cdn.v1.ResourceOptions.BoolOption). Choose the Forward Host header option if is important to send in the request to the Origin
the same Host header as was sent in the request to CDN server.

Includes only one of the fields `host`, `forward_host_header`. ||
|#

## StringOption {#yandex.cloud.cdn.v1.ResourceOptions.StringOption}

A set of the string parameters.

#|
||Field | Description ||
|| enabled | **bool**

True - the option is enabled and its `value` is applied to the resource.
False - the option is disabled and its default value is used for the resource. ||
|| value | **string**

Value of the option. ||
|#

## StringsMapOption {#yandex.cloud.cdn.v1.ResourceOptions.StringsMapOption}

A set of the strings map parameters.

#|
||Field | Description ||
|| enabled | **bool**

True - the option is enabled and its `value` is applied to the resource.
False - the option is disabled and its default value is used for the resource. ||
|| value | **object** (map<**string**, **string**>)

Value of the option. ||
|#

## RewriteOption {#yandex.cloud.cdn.v1.ResourceOptions.RewriteOption}

An option for changing or redirecting query paths.

#|
||Field | Description ||
|| enabled | **bool**

True - the option is enabled and its `flag` is applied to the resource.
False - the option is disabled and its default value of the `flag` is used for the resource. ||
|| body | **string**

Pattern for rewrite.
The value must have the following format: `<source path> <destination path>`, where both paths are regular expressions which use at least one group. E.g., `/foo/(.*) /bar/$1`. ||
|| flag | enum **RewriteFlag**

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
|| enabled | **bool**

True - the option is enabled and its [flag](#yandex.cloud.cdn.v1.ResourceOptions.RewriteOption) is applied to the resource.
False - the option is disabled and its default value of the [flag](#yandex.cloud.cdn.v1.ResourceOptions.RewriteOption) is used for the resource. ||
|| key | **string**

The key for the URL signing. ||
|| type | enum **SecureKeyURLType**

The type of the URL signing. The URL could be available for all IP addresses or for the only one IP.

- `ENABLE_IP_SIGNING`: Use scpecific IP address in URL signing. URL will be availible only for this IP.
- `DISABLE_IP_SIGNING`: Sign URL without using IP address. URL will be available for all IP addresses. ||
|#

## IPAddressACLOption {#yandex.cloud.cdn.v1.ResourceOptions.IPAddressACLOption}

#|
||Field | Description ||
|| enabled | **bool**

True - the option is enabled and its [flag](#yandex.cloud.cdn.v1.ResourceOptions.RewriteOption) is applied to the resource.
False - the option is disabled and its default value of the [flag](#yandex.cloud.cdn.v1.ResourceOptions.RewriteOption) is used for the resource. ||
|| policy_type | enum **PolicyType**

The policy type. One of allow or deny value.

- `POLICY_TYPE_ALLOW`: Allow access to all IP addresses except the ones specified in the excepted_values field.
- `POLICY_TYPE_DENY`: Block access to all IP addresses except the ones specified in the excepted_values field. ||
|| excepted_values[] | **string**

The list of IP addresses to be allowed or denied. ||
|#

## FollowRedirectsOption {#yandex.cloud.cdn.v1.ResourceOptions.FollowRedirectsOption}

#|
||Field | Description ||
|| enabled | **bool**

True - the option is enabled and its [flag](#yandex.cloud.cdn.v1.ResourceOptions.RewriteOption) is applied to the resource.
False - the option is disabled and its default value of the [flag](#yandex.cloud.cdn.v1.ResourceOptions.RewriteOption) is used for the resource. ||
|| codes[] | **int64**

Add the redirect HTTP status codes that the source returns. ||
|| use_custom_host | **bool**

Use the redirect target domain as a Host header, or leave it the same as the value of the Change Host header option. ||
|#

## WebsocketsOption {#yandex.cloud.cdn.v1.ResourceOptions.WebsocketsOption}

#|
||Field | Description ||
|| enabled | **bool**

Enables or disables feature. ||
|#

## HeaderFilterOption {#yandex.cloud.cdn.v1.ResourceOptions.HeaderFilterOption}

#|
||Field | Description ||
|| enabled | **bool**

Enables or disables feature. ||
|| headers[] | **string**

Whitelist of headers. ||
|#

## GeoACLOption {#yandex.cloud.cdn.v1.ResourceOptions.GeoACLOption}

#|
||Field | Description ||
|| enabled | **bool**

Enables or disables the Geo ACL option. ||
|| mode | enum **Mode**

Mode of the Geo ACL.

- `MODE_ALLOW`: Allow access to all specified countries.
- `MODE_DENY`: Deny access to all specified countries. ||
|| countries[] | **string**

List of country codes (ISO 3166, uppercase). ||
|#

## ReferrerACLOption {#yandex.cloud.cdn.v1.ResourceOptions.ReferrerACLOption}

#|
||Field | Description ||
|| enabled | **bool**

Enables or disables feature. ||
|| mode | enum **Mode**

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
|| enabled | **bool**

Enables or disables feature. ||
|| code | **int64**

HTTP status code. ||
|| content | **string**

A string containing the response content.
For 3xx - Location header
For other codes - body ||
|#

## ImageResizerOption {#yandex.cloud.cdn.v1.ResourceOptions.ImageResizerOption}

#|
||Field | Description ||
|| enabled | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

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
|| enabled | **bool**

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
|| mime_types[] | **string**

MIME types the codec compresses. Leave empty to let the CDN choose them.
text/html is always compressed while the codec is enabled. ||
|#

## SSLCertificate {#yandex.cloud.cdn.v1.SSLCertificate}

A SSL certificate parameters.

#|
||Field | Description ||
|| type | enum **SSLCertificateType**

Type of the certificate.

- `DONT_USE`: No SSL certificate is added, the requests are sent via HTTP.
- `LETS_ENCRYPT_GCORE`: The option is deprecated. Works only if you have already pointed your domain name to the protected IP address in your DNS.
- `CM`: Add your SSL certificate by uploading the certificate in PEM format and your private key. ||
|| status | enum **SSLCertificateStatus**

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
|| profile | enum **Profile**

TLS profile used for the resource.

- `PROFILE_COMPATIBLE`: TLSv1.2+, less secure
- `PROFILE_LEGACY`: TLSv1+, excluding most vulnerable
- `PROFILE_SECURE`: TLSv1.2+, most secure
- `PROFILE_STRICT`: TLSv1.3 only ||
|#