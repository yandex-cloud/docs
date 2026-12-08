---
title: Working with data in {{ objstorage-name }} from {{ msp-full-name }}
description: The page presents a list of tutorials on how to work with tables in {{ objstorage-name }} from PySpark jobs in {{ msp-name }} using a local Hive catalog, {{ metastore-name }}, and {{ IBRG }} format.
canonical: '{{ link-docs }}/tutorials/dataplatform/spark-object-storage-overview'
noIndex: true
alternate:
  - href: en/managed-spark/tutorials/object-storage-overview.md
    type: text/markdown
    title: Markdown version
---

# Working with data in {{ objstorage-full-name }}

{% include notitle [object-storage-overview](../../_tutorials/dataplatform/spark/object-storage-overview.md) %}

* [{#T}](spark-objstorage-integration.md): Example of how to work with a table using a built-in local Hive catalog. This option is suitable if only one {{ msp-name }} cluster requires metadata.
* [{#T}](metastore-and-spark.md): Example of connecting a global {{ metastore-name }} catalog for centralized metadata storage. This option is suitable if the tables need to be accessed from different clusters.
* [{#T}](spark-simple-rw-job.md): Example of creating an {{ IBRG }} table and reading its current and previous states. An {{ metastore-name }} cluster is used for metadata storage.
