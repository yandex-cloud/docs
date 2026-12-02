---
alternate:
  - href: en/stackland/release-notes.md
    type: text/markdown
    title: Markdown version
---
# What's new in {{ stackland-name }} 26.3.1

In {{ stackland-name }} version 26.3.1, support for VLAN during cluster installation has been added, and vulnerability reports and security event auditing have been expanded. Bugs have been fixed in cluster upgrades, {{ mch-name }} backup, and project access management.

## Important updates

* In the `TrinoCluster` and `TrinoCatalog` resources, the `status.state` field has been renamed to `status.phase`. Update the scripts and integrations that read the state of these resources. For more information, see [{{ mtr-name }} cluster states](concepts/components/trino.md#states).
* The [ACL rules for buckets](concepts/components/storage.md#bucket-settings) in the `Bucket` resource have been clarified: only `READ`, `WRITE`, and `FULL_CONTROL` are supported. The `WRITE` permission requires `READ` or `FULL_CONTROL` for the same grantee. Unsupported `READ_ACP` and `WRITE_ACP`, as well as `WRITE` without read permissions, are rejected when the resource is saved.

## New features

### VLAN support

Cluster nodes can now be connected to switch trunk ports. To configure VLANs, an optional `StacklandHostConfig` field with a value from `1` to `4094` has been added to the network interface description of the `vlanId` resource. The VLAN interface supports static IP addresses, DHCP, routes, and the Kubernetes API's virtual IP address.

### Policy Manager: data from FSTEC's BDU

If there is a CVE match, the [vulnerability reports](operations/policy-manager/view-vulnerability-reports.md) display identifiers from the FSTEC of Russia's Information Security Threat Data Bank (BDU), severity levels, and available CVSS scores. The BDU snapshot is included in the distribution, so the matching is available without an internet connection.

### Audit and alerting

* Events from a container image signature verification are now sent to the Logging Stack audit log.
* Added alerts for critical vulnerabilities detected by Trivy and for image signature verification errors. Alerts are sent to Alertmanager. A signature error triggers an alert even in `log-only` mode, in which image pulling is not blocked.

## Improvements

### Installation and diagnostics

* The `sladm validate` and `sladm install` commands validate custom component configurations against the built-in CRD schemas and CEL rules before contacting the cluster. Errors from different files are output together, indicating the file path and YAML document number.
* Improved diagnostics for signature verification in isolated environments. A missing signature in local mirrors when the external registry is unavailable is now indicated by a separate reason: `signature_absent_on_mirrors`. The log shows the results of query to each registry and mirror.

### {{ iam-name }}

The `iam.saFederatedCredentials.count` quota has been increased from 200 to 5,000,000. Removed the limitation that caused synchronization of new Kubernetes service accounts with {{ iam-name }} to fail after reaching 200 federated credentials per cluster.

### {{ monitoring-name }}

Removed parameters that did not affect the component's operation from `MonitoringConfig`: `ingressEnabled` for Prometheus and Alertmanager, as well as `additionalSettings` for Prometheus, Alertmanager, Grafana Operator, and {{ grafana-name }}. For more information, see [{{ monitoring-name }} configuration](concepts/components/monitoring.md#configuration).

## Fixed issues

### Cluster installation and update

* The `sladm config gen-defaults components` command now creates component configuration templates instead of an empty directory.
* When upgrading and adding nodes, the pre-check of image signatures takes the cluster's current mode into account. Clusters with `log-only` mode no longer receive an error due to `enforce` mode being applied by default. An explicitly specified `--image-verification` parameter takes priority.
* Fixed the detection of the signature verification mode after the upgrade job restarts. All existing control-plane nodes are taken into account, even if their state in the upgrade configuration differs from `Installed`.

### {{ mch-name }}

* Backup and restore jobs use an image with pre-installed tools. When running the jobs, downloading packages from the internet is no longer required.
* Fixed the updating of backup statuses in case of errors or disappearance of copy jobs. Waiting for storage preparation is no longer displayed as copy in progress.
* Configuration errors in the built-in {{ objstorage-name }} for backups are no longer interpreted as bucket creation in progress.

### {{ yt-name }}

Fixed data loading via the {{ yt-name }} web UI. Cookie settings, CORS, and the API proxy address have been adjusted. Updated the web UI version to 3.26.0.

### Access management

Fixed the bug where, after shared project visibility was disabled, users temporarily saw projects in the resource tree that they did not have access to.

### Certificates

Increased the default memory limit of the Reloader in {{ certificate-manager-name }} from 128 to 256 MiB, reducing the likelihood of OOM termination. When overriding only CPU or memory, the other resources' default values are preserved.

### Policy Manager

* Enhanced resilience to incomplete data in the local image cache. Implemented rescanning if the results of the original scan are corrupted.
* Large vulnerability reports are split into multiple `PolicyReport` resources. Fixed the transmission of reports with multiple BDU matches to Loki and the loading of long report lists in the management console.

# What's new in {{ stackland-name }} 26.3.0

In {{ stackland-name }} 26.3.0, we added managed {{ AF }} clusters, scanning images for vulnerabilities, and {{ iam-name }} data backups. Expanded the {{ objstorage-name }} and {{ rest-catalog-name }} features, upgraded {{ ai-studio-name }} to _generic 2.0_.

## Important updates

* Updated the [{{ rest-catalog-name }}](concepts/components/rest-catalog.md) model: now the `StacklandRestCatalog` and `StacklandRestCatalogAccessBinding` resources are used instead of `RestCatalog` and `RestCatalogPrincipal`. Use the updated manifests from our guides to create catalogs and assign permissions.
* Updated the `TrinoCatalog` format: the `spec.type` field was deleted; for the Iceberg catalog, `spec.stacklandRestCatalog` is used instead of `spec.iceberg`. Update your {{ mtr-name }} connection manifests.
* Now you can manage an {{ objstorage-name }} bucket's settings by declaring them in the `Bucket` resource. For more information, see [Additional bucket settings](concepts/components/storage.md#bucket-settings).
* Prior to upgrading {{ stackland-name }} to version 26.4.0 or higher, you will need to migrate the internal {{ objstorage-name }} service database (metabase) from PostgreSQL 15 to PostgreSQL 17. This requirement does not apply to custom {{ mpg-name }} clusters: updating the PostgreSQL major version is not supported for them yet. In version 26.3.0, upgrading the metabase is optional. For new {{ objstorage-name }} installations, PostgreSQL 17 is used automatically. You can learn about the preparation process and restrictions when the metabase is under maintenance in [this upgrade guide](operations/cluster/upgrade-cluster.md#storage-postgresql-upgrade).
* When [assigning permissions](operations/iam/assign-role.md) via Kubernetes resources, e.g., `AccessBinding` or `ClusterAccessBinding`, the role is bound to the unique ID of a user or user group in {{ iam-name }}. Changing `spec.subject` does not result in transferring the role to a different user. You need to delete the permission assignment resource and create a new one. If you delete a user or user group and recreate it under the same name, the old permissions will not be restored automatically.
* For new installations, increased the default size of each {{ iam-name }} storage disk from 10 to 100 GiB. Take this into account when planning your disk space usage.
* The `sladm pull` and `sladm copy` commands now require the `--config` parameter with the path to the cluster configuration file or folder.

## New features

### {{ maf-name }}

Added the {{ maf-name }} component for task orchestration and data processing. {{ AF }} 3.1.8 is supported. Now you can create and configure clusters using the `AirflowCluster` resource.

Main features:

* Importing DAG files from a Git repository or S3-compatible storage.
* Storing task logs in a built-in {{ objstorage-name }} or external S3 storage.
* Installing additional Python and Debian packages, including from private repositories.
* Pausing and resuming a cluster, protection against accidental deletion.

### {{ ai-studio-name }}

Added the [{{ ai-studio-name }} generic 2.0](concepts/components/ai-studio.md) release to the platform for local deployment. Added the following features:

* Code Interpreter in {{ agent-atelier-name }}: Code execution in isolated sessions. You can set the inactive session retention period and maximum session duration.
* Multimodal Gemma 3 27B and Qwen 3.6 35B models in {{ model-gallery-name }}: Processing queries containing images.
* Text recognition (OCR) you can enable regardless of language models.

Code Interpreter, new multimodal models, and OCR are enabled separately. You need GPUs for models and OCR. You can select nodes for their location and set CPU and memory. Learn how to enable them in [this guide on setting up {{ ai-studio-name }}](operations/ai-studio/configure.md).

### Policy Manager: Image scanning

[Policy Manager](concepts/components/policy-manager.md) now enables scanning custom application images for known vulnerabilities. You can get the results in the management console and in Kubernetes reports. Detected vulnerabilities do not block starting up and restarting pods.

OS and Java library package vulnerability bases are included in the distribution; therefore, scanning is available in isolated runtimes without internet access.

You can set up the re-scanning period, number of concurrent checks, timeout, and exceptions by namespace. Scanning is disabled by default. You can enable it in the Policy Manager settings. You can specify your custom registry for updating vulnerability bases regardless of the platform version.

### {{ iam-name }}: Backup and recovery

Added the option to [create a {{ iam-name }} database backup](operations/iam/ydb-backup.md) in YDB and [restore it](operations/iam/ydb-restore.md) from a local archive. The `ydb-backup.sh` and `ydb-restore.sh` scripts are available for operations.

Restoring a database replaces the current data with the backup data and requires a maintenance window, as the cluster becomes unavailable during this operation.

### Configuring components before installation

Added the option to [configure components at the cluster's first installation](quickstart.md#component-configuration), e.g., connect {{ objstorage-name }}, select the Prometheus storage size, or set the Loki log retention period.

The `sladm config gen-defaults components` command generates configuration templates. You can edit and provide them with the cluster configuration. The `sladm validate` command validates the settings before installation.

### Verifying signatures for images

Added verification of signatures for the platform's container images when installing or uploading to nodes. The administrator can check the presence of images and trusted signatures in the registry beforehand by running the `sladm images verify` command. This can also be done when preparing for installation without internet access.

## Improvements

### {{ iam-name }}

* When assigning permissions via Kubernetes resources, you can specify a user by their ID or name with the federation ID. Thus you can distinguish between users with the same names in different federations.
* At installation, you can specify the disk type for the {{ iam-name }} storage: SSD, NVMe, or HDD.

### {{ objstorage-name }}

* Upgraded {{ objstorage-name }} to version `26.3.9-stackland`.
* Added [temporary STS access keys](operations/storage/create-accesskey.md#create-sts-key) with a limited validity period and access policy.
* Extended the [bucket settings](concepts/components/storage.md#bucket-settings), which now include a size limit, versioning, labels, ACL, S3 access policies, lifecycle rules, and object version deletion protection using Object Lock.
* In `StorageConfig`, you can configure CPU, memory, and the service volume size. For more information, see [Configuration](concepts/components/storage.md#configuration).

### {{ rest-catalog-name }} and {{ mtr-name }}

* For the Iceberg catalog, an {{ objstorage-name }} bucket is created automatically with the option to configure access to it.
* Permissions for the catalog, Iceberg namespace, table, and view can be [assigned to {{ iam-name }} users, user groups, and service accounts](operations/rest-catalog/create-principal.md).
* You can [connect the catalog to {{ mtr-name }} by name](operations/trino/create-catalog.md) via `spec.stacklandRestCatalog` without manually setting up addresses and credentials for the storage. When running requests, the permissions of a logged-in user or service account are factored in.
* Added support for {{ mtr-name }} connection under a service account with an IAM token.
* {{ TR }} upgraded to version 483.

### {{ mch-name }}

Enhanced the security of [backups](operations/clickhouse/new-copy.md) when replication is delayed or individual cluster replicas are not available.

### {{ yt-name }}

[{{ yt-name }}](concepts/components/ytsaurus.md) upgraded to version 25.4.1.

### Resource configuration and component availability

* Extended the CPU and memory settings for DNS, {{ iam-name }}, the license server, Logging Stack, and {{ monitoring-name }}.
* Increased availability of the management console, {{ iam-name }}, and Ingress during scheduled node maintenance.

### Management console

* In the management console, moved modules with a separate license to the **Modules** section, while the other platform components are available in the **Components** section.
* Added `Job` deletion from the management console, including bulk deletion.
* Updated the dialogs for connecting to {{ mpg-name }}, {{ mch-name }}, and {{ mkf-name }}: after selecting the connection parameters, you get the guides and code samples for different programming languages.
* You can select a new {{ CH }} version in the {{ mch-name }} cluster edit form. The form verifies the update's validity and prohibits version downgrading.
* The node page correctly shows the full disk space size, as well as the size of and used up space in the ephemeral storage.
* In the permission assignment list, added search by access subject name and navigation to linked users and groups.

## Fixed issues

### {{ ai-studio-name }}

Fixed the authorization errors when starting Workflows and calling MCP tools in {{ agent-atelier-name }}.

### Databases and analytics

* In the management console, you can restore a {{ mch-name }} cluster from a backup after deleting the initial cluster.
* The {{ mch-name }} cluster status does not show readiness until {{ CK }} start is complete.
* When editing {{ mpg-name }} users and databases, as well as {{ mch-name }} users and roles via the management console, fields missing in the form are saved, including labels and annotations.
* Fixed the CORS errors when using {{ datalens-name }} with {{ objstorage-name }}.

### {{ objstorage-name }}

* Fixed object filtering in a bucket in the management console.
* You can now delete a `Bucket` resource with an invalid name if you did not create the bucket in the storage.

### Access management

* Excluded the possibility of issuing access keys for another user's service account.
* Fixed the checks for resource permissions in the management console.
* Logging out on the authentication page now terminates an {{ iam-name }} session.

### Projects

Fixed the processing of namespace re-creation for a project: now you can only create a namespace with the same name after completing deletion of the old one.

# What's new in {{ stackland-name }} 26.2.2

{{ stackland-name }} version 26.2.2 is mostly a maintenance release delivering bug fixes for the installer, licensing, {{ ai-studio-name }} components, and monitoring.

## New features

### Licensing

Upgrading clusters installed prior to the introduction of licensing (versions earlier than 26.1.5 and 26.2.0) is no longer blocked by license validation checks. These clusters are now automatically recognized and will continue to operate normally both during license validation and during upgrades.

Extended the license verification for new installations: in online mode, the absence of a {{ stackland-name }} license now results in an error instead of further installation.

### {{ ai-studio-name }}

The [{{ model-gallery-name }}](concepts/components/overview.md#model-gallery) and [{{ agent-atelier-name }}](concepts/components/overview.md#agent-atelier) components have been migrated to the Contour ingress controller to replace ingress-nginx. For more on ingress migration, see [{#T}](operations/cluster/upgrade-cluster.md).

### Interface

Now you can correctly enable and disable the [{{ mtr-name }}](concepts/components/overview.md#trino) component in the {{ stackland-name }} management console.

### Installation and upgrades

* `sladm` now checks node DNS names when validating the configuration: if no `installationIp` is specified for a host, its `hostname` cannot be a part of the cluster’s `baseDomain`. This prevents naming conflicts during DNS resolution upon installation.
* Before installation, `sladm` verifies that each Cilium L2 LoadBalancer IP address range is available from the network of at least one node. Configuration errors are detected before installation.
* [`sladm diag`](operations/troubleshooting.md) now gathers an expanded range of diagnostic information, including data on deleted nodes from Kubernetes events. These events record disk cleanup results and the node's IP address, if the latter is known.
* Migration compatibility with the current cluster version is taken into account when selecting an upgrade version. Incompatible migration is blocked before running an upgrade.

## Fixed issues

### Cluster installation and update

* Resolved an issue where the installation crashed at the `helm install` stage due to the use of an incorrect release name in the status check.
* Restored support for the `minimal` image set during upgrades. Upgrades no longer fail when updating kubelet images and those of its associated components. Added a check to verify the local registry on each node contains a complete set of images before restarting a cluster upgrade in air-gapped installations.
* Increased the acceptable time period without any progress when uploading images from five minutes to one hour. It reduces the possibility of errors when uploading large AI/ML images via slow connections.
* The Talos version match check at installation is only performed in air-gapped installations. In clusters with internet access, version mismatch does not block installation anymore: required images are uploaded during the installation.
* Increased the tolerance of the initial `etcd` configuration: if the service goes into the `Failed` state, `sladm` automatically restarts the control-plane node, making up to three attempts. If the temporary `FailedPrecondition` error occurs, the `etcd` configuration re-runs instead of completing the installation with an error.
* The Cilium L2 LoadBalancer now only announces VIP addresses from worker and combined nodes. Nodes only with the control-plane role do not pull in the traffic they cannot handle anymore.

### Certificates and Ingress

Ingress annotations now correctly override the class specified in `ClusterIssuer` for the Let's Encrypt HTTP-01 solver. Any existing `ClusterIssuer` migrates automatically.

### {{ ai-studio-name }}

* Fixed TLS certificate generation for {{ model-gallery-name }} and {{ agent-atelier-name }} and the automatic synchronization of the relevant secret across namespaces. This eliminates TLS errors when accessing these services.
* The Responses endpoint (`/v1/responses`, `/v1/files`, and `/v1/vector_stores`) now has a dedicated Ingress controller. This ensures its availability does not depend on the FOMO API endpoints (`/v1/chat/completions`, `/v1/embeddings`, and `/v1/models`).
* Vector search in Responses now uses the folder ID mapped to the {{ agent-atelier-name }} namespace, eliminating errors when working with multiple folders.

### {{ objstorage-name }}

* Fixed an infinite reconciliation loop when updating or deleting a bucket.

### Monitoring

Revised the {{ grafana-name }} dashboard for persistent volumes to restore the display of usage statistics for Kubernetes 1.34.1, where kubelet fails to export `kubelet_volume_stats_*` metrics when dynamic resource allocation is enabled. Added panels to monitor TopoLVM pools and CSI operation frequency.

# What's new in {{ stackland-name }} 26.2.1

{{ stackland-name }} 26.2.1 introduces cluster scaling, the {{ ai-studio-name }} component, and a new ingress controller named Contour.

## New features

### Scaling a cluster

Added support for adding and deleting nodes in an already installed {{ stackland-name }} cluster. For more information, see [{#T}](operations/cluster/scale-cluster.md).

### {{ ai-studio-name }}

Added the {{ ai-studio-name }} component that includes the [{{ model-gallery-name }}](concepts/components/overview.md#model-gallery) and [{{ agent-atelier-name }}](concepts/components/overview.md#agent-atelier) modules.

### Contour ingress controller

Added a new ingress controller, Contour, to replace older `ingress-nginx`. Please note the following:

* The `ingress-nginx` controller is no longer supported and will be fully removed in {{ stackland-name }} 27.
* In fresh installations of {{ stackland-name }} 26.2.1, both system and custom ingresses use the new Contour-based implementation.
* When upgrading to {{ stackland-name }} 26.2.1, existing custom ingress controllers based on the old implementation remain unchanged, while system ingress controllers migrate to Contour.
* Users planning to upgrade to {{ stackland-name }} 27 must proactively schedule migration of their custom ingresses to Contour. For details, see [{#T}](operations/cluster/upgrade-cluster.md).

## Fixed issues

### Cluster installation and update

* Fixed a deadlock scenario where installation over an ongoing upgrade would freeze at the Cilium readiness stage.
* Restored support for the `available` image set: `sladm` now checks for the `full` image set in the registry and falls back to pulling `minimal` if missing the required images.
* Fixed image validation when working with TLS-enabled container registries: `sladm` now correctly provides TLS options to the Docker client.
* Resolved a potential air-gapped environment upgrade failure due to missing required images.
* Fixed the issue causing a cluster upgrade task to crash with the `bundle "ytsaurus" references unknown component(s): ytsaurus` error.
* Accelerated cluster recovery after node reboots.
* Fixed a startup failure affecting the `iam-uber` init-container following node reboot.

### {{ mch-name }}

* Automatic {{ CH }} parameter configuration now respects individual shard resources, ensuring correct behavior in heterogeneous clusters.
* The `ClickhouseBackup` finalizer is now properly freed up if S3 credentials are already absent during namespace deletion, thus preventing deletion freezes.

### {{ yt-name }}

* The container image registry for job environments and pause containers can now be overridden via `YTsaurusConfig`, now that `ImagePullBackOff` errors in custom registries have been resolved.
* The {{ yt-name }} image registry host is now dynamically injected during reconciliation, eliminating `ImagePullBackOff` errors in production clusters.

### {{ iam-name }}

* Fixed an infinite reconciliation loop in `AccessBinding`.
* Fixed a folder deletion issue in {{ iam-name }} during project resource cleanup.
* Fixed the `get-tree` method in resource-manager.
* Increased the YDB query limit for the `iam-role-list` method.

### Monitoring and logging

* Increased the Prometheus resources for stable operation under load.
* Reduced the default Prometheus disk size.
* {{ grafana-name }} now uses `prometheus.stackland.svc.cluster.local`, a stable DNS alias, instead of direct Thanos Query access.
* Added explicit mounting of the Thanos Object Storage secret into the `thanos-sidecar` container, resolving secret access issues in certain configurations.
* {{ grafana-name }} image version is now dynamically pulled from the component registry, preventing version desynchronization.
* Fixed a re-login issue in {{ grafana-name }} after session expiration.
* Added a network policy for the `logging` component to restrict Loki access exclusively through the proxy; fixed the {{ grafana-name }} OAuth client for {{ iam-name }} refresh-token policies.

### {{ objstorage-name }}

* Migrated the {{ objstorage-name }} dashboard to Thanos Querier, so now it correctly displays object sizes and counts.

### Interface

* Fixed access errors during bucket deletion, with deletion now possible even without read permissions.
* Improved the user password update form.
* {{ mtr-name }} access rules now use a card-based layout instead of tables, improving readability.
* The `sinceSeconds` parameter in the pod log filter is now correctly provided to the Kubernetes API: the invalid `-1` value is no longer sent.
* The stuck operations panel now displays in the correct color.

# What's new in {{ stackland-name }} 26.2.0

{{ stackland-name }} version 26.2.0 introduces new components for data analytics: {{ yt-name }}, {{ mtr-name }}, and {{ rest-catalog-name }}. It also offers more options for declarative user and database management in {{ mpg-name }} and {{ mch-name }}.

## Important updates

* Added the {{ yt-name }} component, a distributed platform for big data storage and processing.
* Added the {{ mtr-name }} component, a distributed SQL engine for analytical queries.
* Added the {{ rest-catalog-name }} component, a REST metadata catalog for Apache Iceberg tables.

## New features

### {{ yt-name }}

Added the {{ yt-name }} component, a platform for big data storage and distributed processing. It is configured via the custom `YTsaurusConfig` resource and offers the following features:

* Deployment of a single YTsaurus cluster with automatic subcomponent management.
* Web interface and HTTP proxy for cluster access.
* User authentication via {{ iam-name }}.
* Cluster state monitoring using {{ grafana-name }} dashboards.

### {{ mtr-name }}

Added the {{ mtr-name }} component, a distributed SQL engine for analytical queries to data from various sources. Main features:

* Ability to create Trino clusters with coordinators and workers via the custom `TrinoCluster` resource.
* Catalogs for data sources such as {{ PG }}, {{ CH }}, and Apache Iceberg.
* Support for both external S3 storage and native {{ objstorage-name }} for Iceberg catalogs.
* Ability to configure folder access rules.

### {{ rest-catalog-name }}

Added the {{ rest-catalog-name }} component, a REST metadata catalog for Apache Iceberg tables, compatible with the Iceberg REST Catalog API. Main features:

* Catalog management via the custom `RestCatalog` resource.
* Catalog user management via the custom `RestCatalogPrincipal` resource with OAuth2 credentials.
* Access control through user groups and catalog roles.

### {{ mpg-name }}: User and database management.

Added declarative management of users and databases via custom Kubernetes resources:

* `PostgresqlRole`: Managing users and their permissions. Supports generated passwords or passwords from secrets.
* `PostgresqlDatabase`: Managing databases, schemas, and locale providers: `libc`, `ICU`, and `builtin`.

### {{ mch-name }}: Managing users, roles, and databases.

Added declarative management of users, roles, and databases via custom Kubernetes resources:

* `ClickhouseDatabase`: Managing databases.
* `ClickhouseRole`: Managing roles with multiple privileges; the guides provide examples for the `reader` and `writer` roles.
* `ClickhouseUser`: Managing users with passwords stored in secrets.

### {{ mch-name }}: Automatic storage expansion

Added the ability to automatically increase disk space for {{ mch-name }} clusters when a specified usage threshold is reached. This is configured in the `autoScaling` section of the custom `ClickhouseCluster` resource:

* `enabled`: Enabling autoscaling.
* `maxSize`: Maximum storage size.
* `standardIncreasePercent`: Increment size for storage expansion.
* `resizeTriggerPercent`: Threshold to trigger expansion.
* `readOnlyTriggerPercent`: Threshold to switch the cluster to read-only mode.

### Installing {{ stackland-name }} on {{ baremetal-full-name }} via PXE

Added guides for installing {{ stackland-name }} on {{ baremetal-full-name }} servers using PXE boot.

### Installing {{ stackland-name }} on {{ yandex-cloud }} VMs

Added guides for installing {{ stackland-name }} on {{ compute-full-name }} VMs.

## Improvements

### Cluster upgrade

Updated the cluster upgrade form interface in the management console.

### Guides

* Added a guide for {{ yt-name }}.
* Added a guide for {{ mtr-name }}.
* Added a guide for {{ rest-catalog-name }}.
* Added sections on user and database management in {{ mpg-name }}.
* Added sections on user, role, and database management in {{ mch-name }}.
* Added a description of automatic storage expansion for {{ mch-name }}.
* Added new Secrets Store guides: described injection into ConfigMap, environment variables, and troubleshooting.
* Added guides for PXE installation on {{ baremetal-full-name }}.
* Added guides for installation on {{ yandex-cloud }} VMs.
* Added a page on Secrets Store troubleshooting.

## Fixed issues

### Cluster installation and update

* `sladm` now synchronizes `PlatformEnvironment` IP addresses when cluster size changes.
* Restored correct `endpointURL` behavior at the end of installation.
* Fixed `endpointURL` in the custom kubeconfig file.
* `sladm` now starts the kubelet only after images are loaded, preventing race conditions on node startup.
* Images are pushed to the local registry upon `sladm` restart.
* Fixed stale node detection during cluster upgrades.
* Improved TCP keepalive parameters in the Talos client.
* Refined preflight disk checks in `sladm`.
* Fixed CNI validation during upgrades.
* Host configuration is now stored using custom `StacklandHostConfig` resources.

### Component platform

* Migrated component resources from `corev1.ResourceRequirements` to `v1alpha1.ResourceRequirements`, with unified resource specification formats.
* Added {{ objstorage-name }} namespaces to the list of system namespaces, protecting them from accidental deletion.

### {{ iam-name }}

* Fixed the slow appearance of the folder-id annotation.
* Asynchronous folder deletion in {{ iam-name }} now works correctly.
* Fixed the removal of the service account finalizer when the namespace is in `Terminating` status.
* Multiple CRDs (`AccessBinding`, `ClusterAccessBinding`, `ProjectAccessBinding`, and `GizmoAccessBinding`) are now correctly unified into a single {{ iam-name }} `AccessBinding`.
* A dedicated `GizmoAccessBinding` is now used for the OAuth token exchange role, resolving naming conflicts with custom resources.
* Cluster access binding names now follow this template: `stackland-<chart_name>-<short_role>`.
* Removed an excessive default `iam-api` ingress.
* `iam-uber` now recovers from error states after node reboot.
* Fixed the {{ iam-name }} endpoint in the management console.

### Projects

* Fixed the deletion of `ProjectNamespace` and its associated namespace when manually removed via `kubectl`.
* Fixed namespace disappearance when toggling the `ownedByNamespace` flag and deleting a PNS.
* Prohibited using `project` as a project name.
* Fixed overflow in the `managed-by` field length.

### {{ mch-name }}

* Increased `max_concurrent_queries` for small clusters.
* Set default resources for sidecar containers.
* Restored the ability to delete a cluster without the superuser secret.
* Fixed Kyverno checks for {{ CH }} and Keeper installation.
* Removed an excessive port of the `accesscontroller` sidecar.
* Resolved cleanup errors when deleting a cluster, with excessive Jobs now removed properly.
* Consolidated {{ CH }} dashboards; fixed the backup dashboard.

### {{ mpg-name }}

* Raised the WAL-G operator limits that were previously too low.
* Fixed a {{ PG }} version labeling issue in images where those with tags 15 and 16 actually contained PostgreSQL 17. The actual database version remains unchanged. If your manifests specify version 15 or 16, update it to 17. For more information, see [{#T}](concepts/components/postgresql.md#pg-image-version).

### {{ datalens-name }}

* You now see a correctly displayed error when an access key's service accounts do not match.
* Removed deprecated `api-key-*` secret keys.
* The default configuration is one {{ PG }} instance for GA.

### {{ speechsense-name }}

* Fixed the password generator.
* Fixed bucket name generation when using external S3.

### Monitoring and logging

* Reduced `kube-state-metrics` memory usage, eliminating OOM crashes.
* Fixed the `retentionSize` configuration for Prometheus.
* Restored the HWM disabling feature.
* Updated default system metric alerts to working condition.
* {{ grafana-name }} now uses the correct Loki application version.
* Loki is sourced locally, with no external application download required.

### Interface

* Sanitized {{ CH }} resource names to comply with RFC 1123.
* Fixed WebSocket idle timeout in pod terminal.
* Expanded RBAC permissions for launching pod shell terminals to cover the required scope.
* `OwnerReference` on {{ CH }} user secrets is now set correctly.
* Restored shard override flags in the {{ CH }} cluster edit form.
* The {{ PG }} cluster creation form now correctly provides the `fromBackup` parameter.
* The backup creation button is now hidden for clusters without backup configuration.
* Restored the `withHeader` parameter in the S3 object table.
* Improved object sorting in buckets and refined S3 bucket tips and UX elements.
* The redirect after bucket editing now leads to the detail page, not the bucket list.
* The issuer URL validator error now displays a clear message.
* Revised the {{ rest-catalog-name }} catalog form validation for improved consistency.
* Fixed validation and saving issues in {{ rest-catalog-name }} and {{ mtr-name }} forms.
* Fixed handling of an unbounded `sinceSeconds` value in the pod log filter.
* In namespace forms, fixed texts and validation.
* The `scheduledBackupEnabled` toggle now works correctly for {{ PG }} clusters.
* The cluster creation form no longer leaves an orphaned superuser secret on failure.
* Improved Auth-UI error handling and localized messages.
* Updated the Kubeconfig page and refined texts in project and namespace forms.
* Unified breadcrumbs, `namespace-not-found` redirects, the favorites provider, and the project path/name display logic.

# What's new in {{ stackland-name }} 26.1.5

{{ stackland-name }} version 26.1.5 has fixed cluster installation and upgrade issues related to Talos release images and OS version checks.

## Fixed issues

### Cluster installation and update

Fixed Talos version check during update: `sladm` now compares the full version string, including Stackland kernel build, to correctly identify obsolete nodes.

# What's new in {{ stackland-name }} 26.1.4

Updated the base Talos build in {{ stackland-name }} 26.1.4.

## Improvements

### Cluster installation and update

Uses Linux kernel `6.12.85‑lvc19` with a fix for vulnerability CVE‑2026‑31431 (Copy Fail).

# What's new in {{ stackland-name }} 26.1.3

{{ stackland-name }} version 26.1.3 features improved cluster installation and upgrade stability, interface updates, and fixes in managed database services.

## Improvements

### {{ mpg-name }}

* Added support for {{ PG }} for 1C versions, which are now available in the cluster creation form.
* Unified the backup management interface between cluster creation and editing forms: the backup, schedule, and retention period toggles now work in the same way.
* In the cluster view form, the backup settings fields are read-only.
* Set resource requests and limits for {{ PG }} cluster containers.

### {{ mkf-name }}

Set resource requests and limits for UserOperator, TopicOperator, CruiseControl, and Exporter containers.

### {{ mch-name }}

Set default resources for sidecar containers.

### Cluster installation and update

* Disk checks now recognize that some block devices are LVM volumes and look for the total size of data disks, not that of each individual disk. For control-plane nodes, no total data disk size checks are performed.
* The update process uses local registry-based extension images instead of re-downloading them from an external registry.
* Migrated cluster host configuration to a new custom resource named `StacklandHostConfig`.

## Fixed issues

### Security

Further restricted the use of Pod Security Admission labels on namespaces: now the action is allowed only to cluster administrators.

### Projects

Fixed deletion of `ProjectNamespace` and the associated folder in {{ iam-name }} when deleting a namespace created manually via `kubectl`.

### Cluster installation and update

* Fixed Talos installation freeze when adding nodes to a baremetal cluster due to "half-open" TCP connections after node reboot.
* Fixed an intermittent cluster deployment fault at the node update stage (`Upgrade failed: system is still outdated`).
* Improved reconciliation error processing in `sladm`: reconciliation is no longer interrupted on recoverable errors.

### {{ mpg-name }}

* Fixed the superuser secret name in the Performance Diagnostics configuration.
* Fixed a port conflict between backup sidecars and Performance Diagnostics: now both functions can be used simultaneously.
* Fixed the resumption of the backup schedule when the schedule is returned to the cluster specification.
* Fixed the `fromBackup` parameter in the cluster creation form when restoring from a backup.
* Fixed the processing of the backup schedule toggle in the cluster creation form.
* Updated the `cloudnative-pg` and `pg-perfdiag` images.

### {{ mch-name }}

* Fixed the resumption of the backup schedule when the schedule is returned to the cluster specification.
* Removed an excessive port of the `accesscontroller` sidecar container.

# What's new in {{ stackland-name }} 26.1.0

In version 26.1.0, {{ stackland-name }} enters the [General Availability](https://yandex.cloud/ru/docs/overview/concepts/launch-stages) stage. We introduced new features and improvements that make the platform more user friendly and versatile.

## Important updates

* Added support for projects, i.e., logical resource organization units that help you manage namespaces, access, and quotas at the team or application level.
* Added the {{ datalens-name }} component for data visualization and analysis.
* Added the {{ speechsense-name }} component for voice and text communication analysis.
* Integrated {{ objstorage-full-name }}. Renamed `yandex-object-storage` to `storage`.
* Implemented updating an existing cluster.
* Implemented automatic creation of storage classes based on disk type (HDD, SSD, NVMe, other). All disks other than the installation ones get added to one of the classes and become available for data storage right after {{ stackland-name }} is installed.
* Changed the configuration installation file format.
* Upgraded the {{ nvidia }} driver to version 580.126.

## New features

### {{ iam-name }}: support for Active Directory

Added support for syncing Active Directory users and groups. Main features:

* Automatic creation of a user pool when setting up syncing.
* LDAPS support for secure connections to domain controller.
* Setting up user and group attribute mapping.
* Behavior management when deleting an AD user: blocking or deleting.

### {{ mpg-name }}: performance diagnostics

Implemented performance diagnostics for {{ mpg-name }} clusters. The feature collects and analyzes the performance statistics of your SQL queries and sessions. Its data is visualized on a {{ grafana-name }} dashboard.

### {{ datalens-name }}

Added the {{ datalens-name }} component for data visualization and analysis. Use it to create interactive dashboards and reports, connect to various data sources, and share your findings with your team.

### {{ speechsense-name }}

Added the {{ speechsense-name }} component for voice and text communication analysis. The component allows you to process conversations in audio and text formats for QoS assessment and debottlenecking.

### Cluster upgrade

The UI got a cluster upgrade form where you can select a version from the list of available releases. Added the `sladm validate` command to pre-check the configuration before an installation or upgrade. This command validates the configuration file and checks the nodes for availability. The installation of the cluster will not begin if it certain to fail.

## Improvements

### UI improvements

* The component management dialogs got meaningful names (displayName) instead of internal IDs.
* Added a feature for returning to the last viewed project.
* Added the pop-up window to confirm a logout.
* Added the projectMember access level.
* Blocked deletion of projects in _terminating_ status.
* Improved validation of the project creation form.
* Updated the Kubeconfig page theme.

### Guides

* Added the _Projects_ and _Resource model_ section to the concepts.
* Added a guide for {{ speechsense-name }}.
* Added a guide for {{ datalens-name }}.
* Added a guide on disk subsystem and its diagnostics.
* Added a guide on upgrading a cluster.
* Added a guide on {{ mpg-name }} performance diagnostics.
* Expanded guides on projects related to namespace management, roles, quotas.
* Updated the quick start section.
* Updated the _Access management_ section.

## Fixed issues

* Fixed the issue with AccessService cache in {{ iam-name }} when creating or updating OAuthClient.
* Fixed the sidecar manager's scope of monitoring in {{ mch-name }}. Now only the current cluster's pods are monitored.
* Fixed access permissions for the sidecar service account in {{ mch-name }}.
* Fixed the display of {{ objstorage-name }} name in the UI.
* Fixed the default storage class configuration in {{ mch-name }} manifests.
* Fixed the processing of blank values in numeric fields of UI forms.
* Changed the wording and validation in the project creation form.

# What's new in {{ stackland-name }} 0.5.0

{{ stackland-name }} 0.5.0 introduces new features and improvements that make the platform more user friendly and versatile.

## New features

{% note info %}

Installation may now take longer due to the large size of {{ stackland-name }} 0.5.0 components. We recommend increasing the default timeout in `sladm` to three hours by adding the `--installation-timeout 3h` key.

{% endnote %}

{% note warning %}

Before installation, remove LVM partitions on data storage disks. Use a command in this format:

```
nvme format -s 1 --force /dev/nvme0n1
```

{% endnote %}

### {{ gpu-operator }}

Added the {{ gpu-operator }} component, a tool that manages your GPU resources in a {{ stackland-name }} cluster. It automates deployment and configuration of {{ nvidia }} drivers, device plugins, and other components for GPU provisioning. Added Grafana dashboards for monitoring of GPU resources.

### {{ iam-name }}

Added the {{ iam-name }} component, which is a system for centralized management of users, groups, and access permissions. Its main features include:

* SAML federation support.
* AWS-compatible AccessKeys for software access to services.
* OAuth clients for integration with applications.
* {{ grafana-name }} integration with {{ iam-name }} OAuth for a single authentication point.

## Improvements

### Deletion protection

Added protection against accidental deletion for database clusters and resources:

* {{ mpg-name }} clusters
* {{ mkf-name }} clusters and topics
* {{ mch-name }} clusters

### {{ mch-name }}

* Added the autotuner for automatic optimization of cluster settings.
* Implemented storage availability checks before creating or deleting backups.

### {{ mkf-name }}

Simplified ACL role selection in the user creation and editing form.

### {{ mpg-name }}

Improved the UX of the dialog with cluster connection info.

### UI improvements

* Added the ability to adjust column width in tables.
* Component deactivation is now blocked if there are active resources.
* Improved the deletion confirmation dialog.
* Added a table for {{ iam-name }} group members.
* On the Policy Manager page, added the **Mutes** and **Reports** tab.

## Fixed issues

* Fixed the issue with the internal FQDN for {{ mch-name }}.
* Fixed name length validation of {{ mch-name }} clusters when restoring them from a backup.
* Fixed the critical IPv6 address handling error.
* Fixed the issue when deleting an iptables rule of a local VMware registry.
* Fixed the compatibility issue that made it impossible to deploy Cilium on certain ESXi / NSX configurations.

# What's new in {{ stackland-name }} 0.4

{{ stackland-name }} 0.4 introduces new features and improvements that make the platform more user friendly and versatile.

## New features

### {{ mch-name }}

Added the {{ mch-name }} component, a managed service for working with an open-source column-oriented {{ CH }} DBMS. It simplifies database cluster deployment and upgrades, ensures fault tolerance through replication and sharding, and provides tools for backup and monitoring. With {{ mch-name }}, you can create and restore cluster using the `ClickhouseCluster` custom resource, take one-off backups using the `ClickhouseBackup` custom resource, configure data replication between hosts to ensure high availability, and use sharding for horizontal scaling and load distribution.

### Policy Manager

* Added the Policy Manager component, a tool to check Kubernetes resources for compliance with security policies. The tool generates reports in OpenReports format. Policy Manager supports two policy presets: _baseline_, which is the basic Kubernetes security standard for pods, and _restricted_, which is the secure standard for critical applications. You can select a default cluster policy preset using the `PolicyManagerConfig` custom resource or activate an additional preset using the `ClusterPolicySet` resource. To temporarily or permanently disable violation notifications for certain policies, use the `ClusterPolicyMute` resource.
* Implemented the Policy Manager GUI which enables you to view reports, select policy presets to be used, use the interactive YAML editor, configure mutes and their duration.
* Optimized state handling and resource status updates in Policy Manager to improve performance and reduce cluster load.
* Updated the policy-reporter version, a component collecting and displaying policy violation reports.

### Hardware monitoring

Added a module for monitoring cluster hardware state. The module collects data from kernel logs, sysfs, and SMART data from drives. For hardware state metrics and notifications, see the **Hardware Monitoring** Grafana dashboard.

## Improvements

### Stackland Diagnostic Tool

Added the ability to collect information about the following entities:

* storageClass
* ingressClass
* clusterIssuer
* PVC
* statefulset
* ingress
* cert-manager certificates (without secrets)
* Webhook configurations

### Databases

* Added default resources for {{ mch-name }}, which automatically apply when you create a cluster.
* Added default resources for {{ mpg-name }} clusters and connection poolers.
* Fixed infinite reconciliation of the {{ mpg-name }} component.

### Message broker

Added default resources for {{ mkf-name }}, which automatically apply when you create a cluster.

## Fixed issues

* Fixed the issue with the internal FQDN for {{ mch-name }}.
* Improved {{ mpg-name }} status handling to prevent excessive update operations.
* Fixed a bug where refresh tokens expired prematurely, requiring frequent kubeconfig updates.
* Multiple minor fixes and improvements.

# What's new in {{ stackland-name }} 0.3

{{ stackland-name }} 0.3 introduces new features and improvements that make the platform more user friendly and versatile.

## Important updates

* Updated the Managed PostgreSQL specification. Use the examples from the current version of our guides.

## New features

* Added the {{ mkf-name }} component. It enables creating message queues for data exchange between services.
* Introduced the `combined` server role. It combines the `control-plane` and `worker` functions, reducing the minimum size of a fault-tolerant cluster to just three servers.
* Support for servers with a single disk for the `control-plane` role is now available. It is convenient for working with small clusters.
* Point-in-time recovery is now supported for the PostgreSQL clusters. The cluster now can be recovered from a specific moment in the past.

## Improvements

* Optimized naming system for platform components.
* New Grafana dashboards for Storage and Object Storage.

### UI improvements

* Added **Role bindings** and **Cluster role bindings** to the **Access management** section.
* New **Replicas**, **DaemonSets**, and **CronJobs** tabs in the **Workload** section.
* Implemented timeline filtering in the **System dashboard** section.
* You can now add projects to your favorites.
* You can select the UI language.
* The UI now displays information about the PostgreSQL cluster fault tolerance.

## Fixed issues

* Implemented static file compression, reducing the first load time by 0.3-0.4 seconds.
* Fixed the key name display on the overview page.
* Improved the error message display: now you will see a clear message when you try to create an access key without any buckets.
* Fixed the error where trying to delete a non-empty bucket incorrectly displayed a message about successful deletion.
