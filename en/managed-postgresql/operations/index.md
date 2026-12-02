---
title: Step-by-step guides for {{ mpg-full-name }}
description: This page features step-by-step guides for {{ mpg-name }}.
alternate:
  - href: en/managed-postgresql/operations/index.md
    type: text/markdown
    title: Markdown version
---

# Step-by-step guides for {{ mpg-name }}

## Clusters {#clusters}

* [Getting information about existing clusters](cluster-list.md)
* [Creating a cluster](cluster-create.md)
* [Updating cluster settings](update.md)
* [Managing cluster aliases](cluster-aliases.md)
* [Stopping and restarting a cluster](cluster-stop.md)
* [Managing cluster hosts](hosts.md)
* [Managing host aliases](hosts-aliases.md)
* [Managing a {{ mdb-lb }} load balancer](load-balancer.md)
* [Migrating cluster hosts to a different availability zone](host-migration.md)
* [Managing replication slots](replication-slots.md)
* [Managing backups](cluster-backups.md)
* [Managing backup policies](backup-retention-policies.md)
* [Managing disk space](storage-space.md)
* [Managing cluster access](cluster-access.md)
* [Maintenance](cluster-maintenance.md)
* [{{ PG }} version upgrade](cluster-version-update.md)
* [Deleting a cluster](cluster-delete.md)

## Connections

* [Pre-configuration](connect/index.md)
* [FQDNs of hosts](connect/fqdn.md)
* [Connecting from applications](connect/clients.md)
* [Code examples](connect/code-examples.md)
* [{#T}](connect/update-tls-certificates.md)

## Databases {#databases}

* [Connecting to a database in a cluster](connect/index.md)
* [{#T}](web-sql-query.md)
* [Saving table data locally and populating a table from a local machine](copy-write-data.md)
* [Managing databases](databases.md)
* [Data repacking](managed-pg_repack.md)

## {{ PG }} users {#users}

* [User management](cluster-users.md)
* [Assigning privileges and roles to users](grant.md)

## {{ PG }} extensions and dictionaries {#extensions-and-dictionaries}

* [Managing extensions](./extensions/cluster-extensions.md)
* [Using `pg_cron`](./extensions/pg_cron.md)
* [Using `pg_repack`](./extensions/pg_repack.md)
* [Using `pgaudit`](./extensions/pgaudit.md)
* [Using `pgcrypto`](./extensions/pgcrypto.md)
* [Using `postgresql_anonymizer`](./extensions/pg_anon.md)
* [Using vector](extensions/vector.md)
* [Using a Hunspell dictionary for full-text search](./extensions/hunspell.md)

## Logs and monitoring {#logs-and-monitoring}

* [Viewing cluster logs](cluster-logs.md)
* [Performance diagnostics](performance-diagnostics.md)
* [Cluster and host state monitoring](monitoring.md)
* [Connecting to a cluster from {{ datalens-name }}](datalens-connect.md)
