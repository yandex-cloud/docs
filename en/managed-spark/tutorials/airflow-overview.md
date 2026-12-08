---
title: Integrating {{ msp-full-name }} with {{ maf-full-name }}
description: The page presents the list of tutorials on how to run PySpark jobs in {{ msp-name }} using {{ maf-name }} and how to work with tables in {{ objstorage-name }} using {{ metastore-name }}.
canonical: '{{ link-docs }}/tutorials/dataplatform/spark-airflow-overview'
noIndex: true
alternate:
  - href: en/managed-spark/tutorials/airflow-overview.md
    type: text/markdown
    title: Markdown version
---

{% include [airflow-overview](../../_tutorials/dataplatform/spark/airflow-overview.md) %}

* [{#T}](airflow-spark-min.md) gives a simple example to introduce you to service integration. The job creates data in the memory and logs the result. The {{ objstorage-name }} bucket stores the DAG file and job script.
* [{#T}](airflow-automation.md) gives an example of working with tables, whose data is stored in {{ objstorage-name }}, and metadata, in {{ metastore-name }}. The guide gives the infrastructure setup options with role-based access control and simplified configuration.
