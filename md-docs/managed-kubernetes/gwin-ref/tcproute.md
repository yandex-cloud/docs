[Документация Yandex Cloud](../../index.md) > [Yandex Managed Service for Kubernetes](../index.md) > Инструменты Application Load Balancer > Gwin > Конфигурация ресурсов (англ.) > TCPRoute

# TCPRoute

TCPRoute forwards TCP connections to Kubernetes Services. Gwin distributes new connections in proportion to the backend weights.

TCPRoute is a [Kubernetes Gateway API](https://gateway-api.sigs.k8s.io/) project resource. Below, we describe its fields and annotations used by Gwin. For configuration details, see the [upstream documentation](https://gateway-api.sigs.k8s.io/reference/spec/#gateway.networking.k8s.io/v1alpha2.TLSRoute).

A TCPRoute attaches to a TCP listener on a [Gateway](gateway.md#listener) or [ListenerSet](listenerset.md#listenerentry). The listener uses a dedicated port on the Gateway.

* [Cheatsheet](#cheatsheet)
* [TCPRouteMeta](#tcproutemeta)
  * [Annotations cheatsheet](#annotations-cheatsheet)
  * [Annotations reference](#annotations-reference)
* [TCPRouteSpec](#tcproutespec)
  * [ParentReference](#parentreference)
  * [TCPRouteRule](#tcprouterule)
  * [BackendRef](#backendref)

## Cheatsheet

{% note info %}

Specification provided below is not valid configuration.

It demonstrates all `TCPRoute` configuration fields.

{% endnote %}

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: TCPRoute
metadata:
  name: example-tcp-route
  namespace: example-ns
  annotations: ...  # see the annotations example below
spec:
  parentRefs:  # attach to a Gateway or ListenerSet
    - group: gateway.networking.k8s.io
      kind: Gateway  # or ListenerSet
      namespace: gateway-ns
      name: example-gateway
      sectionName: database  # listener name
      port: 5432  # listener port
  rules:
    - name: tcp-rule  # rule identifier
      backendRefs:  # where to forward connections
        - group: ""  # core Kubernetes API
          kind: Service  # Kubernetes Service
          name: tcp-service
          namespace: tcp-ns
          port: 5432  # Service port
          weight: 9  # relative weight for new connections
```

| Field | Description |
|-------|-------------|
| metadata | **[TCPRouteMeta](#tcproutemeta)** <br> Name, namespace and annotations. |
| spec | **[TCPRouteSpec](#tcproutespec)** <br> Resource specification. |

## TCPRouteMeta

*Appears in:* [TCPRoute](#cheatsheet)

| Field | Description |
|-------|-------------|
| name | **string** <br> Name of the TCPRoute. |
| namespace | **string** <br> Namespace of the TCPRoute. |
| annotations | **map[string]string** <br> Annotations of the TCPRoute. |

### Annotations cheatsheet

{% note info %}

You can also configure these settings using [RoutePolicy](routepolicy.md#routerule). The RoutePolicy resource parameters and TCPRoute annotations are equivalent.

{% endnote %}

Specification provided below is not valid configuration. It's just demonstration of all `TCPRoute` annotations.

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: TCPRoute
metadata:
  annotations:
    # Backend group configuration
    gwin.yandex.cloud/rules.backends.balancing.mode: "MAGLEV_HASH"
    gwin.yandex.cloud/rules.backends.balancing.localityAwareRouting: "80"
    gwin.yandex.cloud/rules.backends.balancing.strictLocality: "false"
    gwin.yandex.cloud/rules.backends.balancing.panicThreshold: "50"

    # Common health check settings
    gwin.yandex.cloud/rules.backends.hc.timeout: "5s"
    gwin.yandex.cloud/rules.backends.hc.interval: "10s"
    gwin.yandex.cloud/rules.backends.hc.healthyThreshold: "2"
    gwin.yandex.cloud/rules.backends.hc.unhealthyThreshold: "3"
    gwin.yandex.cloud/rules.backends.hc.port: "5432"

    # TCP health checks
    gwin.yandex.cloud/rules.backends.hc.stream.send: "PING"
    gwin.yandex.cloud/rules.backends.hc.stream.receive: "PONG"

    # Stream backend configuration
    gwin.yandex.cloud/rules.backends.stream.enableProxy: "true"
    gwin.yandex.cloud/rules.backends.stream.keepConnectionsOnHostHealthFailure: "false"

    # Session affinity
    gwin.yandex.cloud/rules.sessionAffinity.connection.sourceIP: "true"

    # ALB resource naming
    gwin.yandex.cloud/rules.albBackendGroupName: "database-backend-group"
    gwin.yandex.cloud/rules.backends.albBackendName: "database-backend"

    # Rule-specific configuration
    gwin.yandex.cloud/rule.database-rule.backends.balancing.mode: "MAGLEV_HASH"

    # Per-backend configuration by index
    gwin.yandex.cloud/rules.backend.0.hc.port: "5432"
    gwin.yandex.cloud/rule.database-rule.backend.0.stream.enableProxy: "true"
```

### Annotations reference

#### Backend group configuration

| Annotation and description |
|------------|
| `gwin.yandex.cloud/rules.backends.balancing.mode` <br> _(string)_ <br> Load balancing algorithm for targets within a backend. Supported values are `ROUND_ROBIN`, `LEAST_REQUEST`, `RANDOM`, and `MAGLEV_HASH`. <br> Example: `MAGLEV_HASH` |
| `gwin.yandex.cloud/rules.backends.balancing.localityAwareRouting` <br> _(number)_ <br> Percentage of traffic a load balancer node sends to healthy targets in its availability zone. <br> Example: `80` |
| `gwin.yandex.cloud/rules.backends.balancing.strictLocality` <br> _(boolean)_ <br> Route traffic only to targets in the load balancer node's availability zone. <br> Example: `false` |
| `gwin.yandex.cloud/rules.backends.balancing.panicThreshold` <br> _(number)_ <br> Percentage of healthy targets below which the load balancer routes traffic to all targets. <br> Example: `50` |

#### Health check configuration

##### Common health check settings

| Annotation and description |
|------------|
| `gwin.yandex.cloud/rules.backends.hc.timeout` <br> _(duration)_ <br> Maximum time to wait for a health check response. <br> Example: `5s` |
| `gwin.yandex.cloud/rules.backends.hc.interval` <br> _(duration)_ <br> Interval between health checks. <br> Example: `10s` |
| `gwin.yandex.cloud/rules.backends.hc.healthyThreshold` <br> _(number)_ <br> Consecutive successful checks required to mark a target healthy. <br> Example: `2` |
| `gwin.yandex.cloud/rules.backends.hc.unhealthyThreshold` <br> _(number)_ <br> Consecutive failed checks required to mark a target unhealthy. <br> Example: `3` |
| `gwin.yandex.cloud/rules.backends.hc.port` <br> _(number)_ <br> Port used for health checks. <br> Example: `5432` |

##### Stream health checks

| Annotation and description |
|------------|
| `gwin.yandex.cloud/rules.backends.hc.stream.send` <br> _(string)_ <br> Data to send in a TCP health check. <br> Example: `PING` |
| `gwin.yandex.cloud/rules.backends.hc.stream.receive` <br> _(string)_ <br> Data that the TCP health check response must contain. <br> Example: `PONG` |

#### Stream backend configuration

| Annotation and description |
|------------|
| `gwin.yandex.cloud/rules.backends.stream.enableProxy` <br> _(boolean)_ <br> Enable PROXY protocol for backends that support it. <br> Example: `true` |
| `gwin.yandex.cloud/rules.backends.stream.keepConnectionsOnHostHealthFailure` <br> _(boolean)_ <br> Keep existing connections when a Stream health check marks a backend host unhealthy. <br> Example: `false` |

#### Session affinity

Session affinity requires exactly one backend with a positive weight and the `MAGLEV_HASH` balancing mode. See [Application Load Balancer session affinity](../../application-load-balancer/concepts/backend-group.md#session-affinity).

| Annotation and description |
|------------|
| `gwin.yandex.cloud/rules.sessionAffinity.connection.sourceIP` <br> _(boolean)_ <br> Use the client's IP address for session affinity. <br> Example: `true` |

#### ALB resource naming

| Annotation and description |
|------------|
| `gwin.yandex.cloud/rules.albBackendGroupName` <br> _(string)_ <br> Custom name for the ALB backend group. <br> Example: `database-backend-group` |
| `gwin.yandex.cloud/rules.backends.albBackendName` <br> _(string)_ <br> Custom name for an ALB backend. Use the per-backend form to give each backend a unique name. <br> Example: `database-backend` |

#### Rule-specific configuration

Use `rule.{rule-name}` in place of `rules` to apply an option to a named rule. If you specify the same option at both scopes, use the same value.

| Annotation and description |
|------------|
| `gwin.yandex.cloud/rule.{rule-name}.backends.balancing.mode` <br> _(string)_ <br> Load balancing mode for the named rule. <br> Example: `MAGLEV_HASH` |

#### Per-backend configuration by index

Use `rules.backend.{index}` or `rule.{rule-name}.backend.{index}` in place of `rules.backends` to apply an option to one backend. The index starts at `0` and matches the position in `backendRefs`. If you specify the same option at both scopes, use the same value.

| Annotation and description |
|------------|
| `gwin.yandex.cloud/rules.backend.{index}.hc.port` <br> _(number)_ <br> Health check port for one backend. <br> Example: `5432` |
| `gwin.yandex.cloud/rule.{rule-name}.backend.{index}.stream.enableProxy` <br> _(boolean)_ <br> Enable PROXY protocol for one backend in the named rule. <br> Example: `true` |

## TCPRouteSpec

TCPRoute specification defines the desired state of TCPRoute.

*Appears in:* [TCPRoute](#cheatsheet)

| Field | Description |
|-------|-------------|
| parentRefs | **[[]ParentReference](#parentreference)** <br> Parents with TCP listeners that this route should use. |
| rules | **[[]TCPRouteRule](#tcprouterule)** <br> A single rule defining where to forward connections. |

### ParentReference

Reference to a Gateway or ListenerSet with a TCP listener. The listener's `allowedRoutes` controls attachment and defaults to the parent resource's namespace.

If multiple TCPRoutes match the listener, Gwin picks the oldest, breaking ties by lexical order of `namespace/name`.

*Appears in:* [TCPRouteSpec](#tcproutespec)

| Field | Description |
|-------|-------------|
| group | **string** <br> Parent API group. Defaults to `gateway.networking.k8s.io`. <br> Example: `gateway.networking.k8s.io` |
| kind | **string** <br> Either `Gateway` or `ListenerSet`. Defaults to `Gateway`. <br> Example: `Gateway` |
| namespace | **string** <br> Parent namespace. Defaults to the route's namespace. |
| name | **string** <br> Name of the parent resource. <br> Example: `example-gateway` |
| sectionName | **string** <br> Optional listener name. <br> Example: `database` |
| port | **int32** <br> Optional listener port. If both `port` and `sectionName` are set, the listener must match both. <br> Example: `5432` |

### TCPRouteRule

TCPRouteRule defines how to forward TCP connections to backend services.

*Appears in:* [TCPRouteSpec](#tcproutespec)

| Field | Description |
|-------|-------------|
| name | **string** <br> Optional rule name. <br> Example: `database-rule` |
| backendRefs | **[[]BackendRef](#backendref)** <br> Kubernetes Services that receive connections. Gwin supports up to eight backend references per rule. |

### BackendRef

BackendRef identifies the Service and port to which the route forwards connections.

*Appears in:* [TCPRouteRule](#tcprouterule)

| Field | Description |
|-------|-------------|
| group | **string** <br> Core Kubernetes API group. Leave this field unset or use `""`. |
| kind | **string** <br> Backend kind. Defaults to `Service`, the only supported kind. |
| name | **string** <br> Service name. <br> Example: `stable` |
| namespace | **string** <br> Service namespace. Defaults to the route's namespace. |
| port | **int32** <br> Required TCP port exposed by the Service (`spec.ports[].port`). <br> Example: `5432` |
| weight | **int32** <br> Weight for distributing new connections between backends. <br> Example: `9` |