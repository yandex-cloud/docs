---
title: Data model in {{ monium-name }}
description: '{{ monium-name }} uses a single data model for metrics, logs, and traces.'
alternate:
  - href: en/monium/concepts/data-model.md
    type: text/markdown
    title: Markdown version
---

# Data model in {{ monium-name }}

{{ monium-name }} uses a single data model for telemetry: metrics, logs, and traces. The service identifies data with the help of [configuration objects](configuration-model.md) (project, cluster, service) and divides it into labels and meta-information.

This section describes data organization and the features of each telemetry type. For details on how to search the data, see [{#T}](querying.md).

## Types of telemetry and general concepts {#telemetry-common}

* A _metric_ is a [time series](https://en.wikipedia.org/wiki/Time_series) that shows how a value has changed over time. For example, it may indicate the state of a {{ yandex-cloud }} service resource, e.g., used disk space or network data transfer rate. Metrics allow you to monitor resource or application loads on charts and send notifications when indicators approach critical values.

* _Logs_ are structured event records containing the event name and its attributes. You can search logs for error details and use them to investigate incidents.

* A _trace_ is the path a request takes through a distributed system. The path is a chain of operations (spans) with their start time and duration. Traces are helpful when you need to analyze application performance, find bottlenecks, and discover the root cause of errors in interconnected services.

To identify each data type and facilitate cross-sectional search, use the required attrubutes and custom labels.

Required telemetry attributes (for more on configuration objects, see [{#T}](configuration-model.md)).

- `time`: Time of the event in the user system, to nanoseconds.
- `project`: Project with data from a specific folder. Project ID: `folder__<folder_ID>`.
- `cluster`: {{ monium-name }} object, usually the client application environment (installation). The cluster is set in the telemetry collection configuration.
- `service`: {{ monium-name }} object, usually the name of a client application (web server, database). The service is set in the telemetry collection configuration.

To identify and search data, you can assign labels to metrics, logs, and traces.

### Labels {#label}

A _label_ is a property of a metric, log, or trace in `key: value` format. Usually, this is a parameter with limited possible values, e.g., an HTTP status code or database operation type. Labels are used in the query language for more targeted data search.

Labels have no order, they are all of equal priority, and cannot be nested.

#### Label constraints and their values {#label-limits}

The following constraints apply to labels and their values:

* Each metric can have a maximum of {{ labels_per_mtetric_limit }} labels, including the required `project`, `cluster`, and `service`.
* Each log line can have a maximum of 16 labels, including required ones.
* Label name must match this regular expression: `^[a-zA-Z][0-9a-zA-Z_.]{1,63}$`.
* Label value must match this regular expression: `^[ -!#-&(-)+->@-_a-{}-~]{1,1024}$`. It may have 1 to 1024 printable ASCII characters, excluding `` |*?"'\` ``.
* The `labels` field cannot contain the `project`, `cluster`, `service`, `name` labels because these are reserved. You can provide them in the POST request URL parameters.

Quotas for labels per shard:

* Number of labels (keys from `labels`) in logs written to long-term storage: 1,000.

Due to label restrictions, you may want to assign label names statically and not generate them from code, e.g., `label_1`, `label_2`, ... `label_10`. Label values should be of low cardinality, e.g., it is normal for labels to have values for 1,000 hosts. High-cardinality values are best stored in `meta`.

Labels support two value types: Unicode strings and numbers (integer or real). The query language automatically converts data types based on the operator a label is used with.

### Metadata {#meta}

Use structured metadata (`meta`) to break down a log row or other data into named segments for easier navigation.

The requirements for metadata are less strict than those for labels. Labels are highly selective data helping you narrow the search scope, while metadata contains diverse, semi-structured, and detail-rich event information.

There are virtually no restrictions on metadata size apart from incoming data quotas and size per record.

For metadata keys, the following restrictions apply:
* Key name: Unicode sequence of printable characters.
* Key length: Up to 100 characters.

Keys may be generated dynamically and not repeat across records. There are no limits on the number of keys, neither in the system nor in a single record. Key values have no fixed limit aside from the general record size quotas.

{% include [labels-vs-meta](../../_includes/monium/labels-vs-meta.md) %}

For more information on selecting labels or metadata for logs, see [this section](../logs/concepts/attributes-guide.md).

## Reserved field names in labels and metadata {#reserved-names}

Some attributes in the data model are top-level, which implies restrictions on names within `labels` and `meta`.

You cannot use the following keys in `labels` and `meta`:

Key name | Description
--- | ---
`project`, `cluster`, `service`, `name` | Top-level attributes
`labels.*` | Key names which begin with the `labels.` substring, also the `labels.` key name.
`meta.*`   | --/--
`trace.*`  | --/--
`span.*`   | --/--
`_*`       | Key names starting with the `_` character are reserved for service use.

Also, a single entry, e.g., a log string, may not contain identical key names in `labels` and `meta`.

## Metrics {#metric}

When writing metrics, queries may be aggregated into buckets.

### Query aggregation {#aggregation}

Some metrics, e.g., `disk.write_latency` in {{ compute-full-name }}, track massive numbers of queries, at times reaching tens of thousands per second. In metrics like these, queries are initially aggregated into buckets depending on their values.

Such metrics have multiple buckets, e.g., `1`, `2`, `5`, `10`, etc. Thus, bucket `1` stores queries that took up to 1 ms to complete, bucket `2` up to 2 ms, bucket `5` up to 5 ms, etc.

When executing a query, the service measures its completion time and decides which bucket to put it into. For example, a query completed in 7 ms will go into bucket `10`, same as all other queries which took from 5 to 10 ms to complete.

Such metrics have a fractional number for value: the average number of queries per a unit of time, e.g., 5 seconds.

Metrics like that are usually analyzed using the `histogram_percentile` [filter](./querying-functions.md), which takes for parameter the percentage share of queries for which to calculate the minimum time it takes to complete this share of queries.

Here is an example:

> There were 1,000 queries, of which:
> - 500 queries were completed in 0.5 ms.
> - 499 queries were completed in 1.5 ms.
> - One query was completed in 1,000 ms.

The arithmetic mean per query is around 2 ms. However, this value will be of little use due to the large peak value that is not inlcluded in the calculation. It would be much more useful to know that maximum query execution time was 1,000 ms, but 99% of queries were completed within 2 ms, i.e., the 99th percentile of the queries was 2 ms. You can get this percentile by providing `99` to the `histogram_percentile` filter.

Metric values are also affected by the [data decimation policy](decimation.md).

### Metric types {#metric-types}

Type | Description
----- | -----
`DGAUGE` | Numeric value (decimal). It shows the metric value at a certain point in time. For example, the amount of used RAM.
`IGAUGE` | Numeric value (integer). It shows the metric value at a certain point in time.
`COUNTER` | Counter. It shows the metric value that increases over time. For example, the number of days of service continuous running.
`RATE` | Derivative value. It shows the change in the metric value over time. For example, the number of queries per second.
`HIST_RATE` | Histogram counter. Shows the average number of events that entered each bucket per unit of time.

## Logs {#logs}

The log transfer unit is a _log line_. A log line is a set of data fields.

Required top-level fields (common to all telemetry types): `time`, `project`, `cluster`, `service`.

Optional top-level fields:

- `level`: Message level in the log: `info`, `debug`, `error`, `fatal`, etc.
- `message`: [Unicode](https://wikipedia.org/wiki/Unicode) string with any text.
- `host`: Name of the log row source host.
- `labels`: `key: value` labels to group similar logs for search and filtering.
- `meta`: Structured metadata from a single log row, broken down by various keys.
- `trace.id`: Trace ID, [hex](https://wikipedia.org/wiki/Hexadecimal) string, 32 bytes.
- `span.id`: Subquery (span) ID in a subset of one `trace.id`, hex string, 16 bytes.

When transferring logs, you can select which data to send. For example, here is what you can write if an HTTP call fails:

* `message`: Brief error description as text.
* `labels`: Attributes for grouping and searching: response code, method or endpoint name, client or service.
* `meta`: Structured details: [stack tracing](https://en.wikipedia.org/wiki/Stack_trace), query duration, call parameters.

Log rows reside in long-term storage; you can search and aggregate them by selecting an aggregation key and displaying the results on charts and dashboards.

### Examples of log search and filtering {#log-examples}

* Logs where the `api/v1/push` method responded with a code other than successful:
    ```js
    {method="api/v1/push", response_code!=200}
    ```

* Logs where the `api/v1/write` method was called by the `ugc` client:
    ```js
    {method="api/v1/write", client_name="ugc"}
    ```

When collecting logs, you can specify `labels` for each log line or do it once for the whole set of them to reduce the amount of data to transfer.

#### See also {#see-also}

* [{#T}](configuration-model.md)
* [{#T}](querying.md)
* [{#T}](visualization/query-string.md)
* [{#T}](querying-functions.md)