---
alternate:
  - href: en/stackland/cookbooks/installation/04-components-diagnostics.md
    type: text/markdown
    title: Markdown version
---
# Component diagnostics

This guide shows you how to collect diagnostic information about a {{ stackland-name }} cluster with the `sladm` utility and use it to find errors and their causes.

## Collecting diagnostic information {#collect-diagnostics}

To collect diagnostic information, the `sladm diag` command is used, which creates a `diagnostics-<date>-<time>.tar.gz` archive that contains a **full snapshot of the cluster state** at the time of launch. This archive can be used as a source of information for independent diagnostics, as well as when contacting support.

{% note tip %}

For more details about using the `sladm diag` command, see [Diagnostics and troubleshooting](../../operations/troubleshooting.md).

{% endnote %}

### How to start collecting diagnostics {#run-diag}

You can run the `sladm diag` command:

* Without parameters, if it is run from the same directory from which the installation was performed.

* With parameters, if it is run from a different directory.

Use this command:

```bash
sladm diag \
  --artifacts-dir /path/to/_out \
  --install-log /path/to/install.log
```

* `--artifacts-dir`: Path to the `_out` folder created during installation.

* `--install-log`: Path to the installation log file.

### Diagnostic archive contents {#archive-contents}

Unpack the archive and examine its structure:

```bash
tar -xvf diagnostics-*.tar.gz
tree
```

The archive consists of the following main directories:

#### k8s/ {#archive-k8s}

Kubernetes-level diagnostics: Cluster object states, logs, events, and configurations.

* **Cluster resources** `cluster/`: Contains the YAML manifests of cluster resources. Includes standard Kubernetes resources and the {{ stackland-name }} cluster's CRDs.

    * **Component configurations**, `*configs/main.yaml`: The current settings of each platform component: `iamconfigs`, `consoleconfigs`, `dnsconfigs`, and others.

    * **Component installation status**, `*configs/main.yaml`: The current phase and message for each component, including `certificate-manager-main.yaml`, `console-main.yaml`, `dns-main.yaml`, and others.

    * **Component descriptions**, `components/`: Metadata about each component, including `ai-studio.yaml`, `certificate-manager.yaml`, `console.yaml`, and others.

    * **Platform state**, `platformconfigs/main.yaml`: Update channel, image registry, installation status.

    * **Platform environment**, `availablereleaseses/main.yaml`: API server endpoint, cluster domain, default StorageClass.

    * **Available updates**, `availablereleaseses/main.yaml`: The list of available {{ stackland-name }} versions with publication dates.

    * **Cluster nodes**, `nodes/`: Standard information about the Kubernetes cluster nodes.

    * **Access management**, `clusterroles/`, `clusterrolebindings/`, `clusteraccessbindings/`, `gizmoaccessbindings/`, `resourcetypeaccessbindings/`: A complete picture of cluster permissions.

    * **Certificates**, `clusterissuers/stackland-default.yaml`: Default cluster-level certificate issuer.

    * **Security policies**, `clusterpolicysets/stackland-default.yaml`: The cluster's security policies.

    * **Image catalogs**, `clickhouseimagecatalogs/`, `kafkaimagecatalogs/`: {{ CH }} images (`backup.yaml`, `clickhouse.yaml`, `keeper.yaml`) and Kafka® (`kafka.yaml`, `strimzi.yaml`).

    * **Network resources ** `ingressclasses/stackland-default.yaml`: Default Ingress class.

    * **Storage**, `persistentvolumes/`, `storageclasses/`: Persistent volumes (PVs) with names in `pvc-<UUID>.yaml` format and storage classes (`stackland-hdd`, `stackland-nvme`, `stackland-other`, `stackland-ssd`).

    * **Namespaces**, `namespaces/`: YAML descriptions of namespaces.

    * **CRDs** `customresourcedefinitions/`: All CRDs registered in the cluster.

    * **Additional component parameters**, `componentextraparamses/iam-main.yaml`: Additional settings of the IAM component.

    * **Webhooks**, `mutatingwebhookconfigurations/`, `validatingwebhookconfigurations/`: `MutatingWebhookConfiguration` and `ValidatingWebhookConfiguration`.

* **Access management**, `accessbindings/`, `rolebindings/`, `roles/`: Namespace-level IAM bindings, roles, and role bindings.

* **Certificates**, `certificates/`, `certificaterequests/`: States of all TLS certificates, including issuance requests and issued certificates, grouped by requesting service.

* **Network resources**, `services/`, `ingresses/`: Configuration of all services and Ingress rules, grouped by namespace.

* **Storage**, `persistentvolumeclaims/`: Persistent volume claims (PVCs), grouped by namespace.

* **Workload state**, `deployments/`, `daemonsets/`, `statefulsets/`, `replicasets/`, `pods/`: Configuration and status of all pods, grouped by namespace.

* **Configuration files**, `configmaps/`: Contents of ConfigMap resources, including component settings, Grafana dashboards, and operator configurations, grouped by namespace.

* **Projects and namespaces**, `projectnamespaces/`: Relationships between {{ stackland-name }} projects and Kubernetes namespaces.

* **Secrets** `secrets/`: Secret metadata and Helm release history (without the contents of the secret data), grouped by namespace.

* **Service accounts**, `serviceaccounts/`: All ServiceAccount resources in the cluster, grouped by namespace.

* **OAuth clients**, `oauthclients/`: Registered OAuth clients, grouped by service.

* **Hosts**, `stacklandhostconfigs/`: Configuration and status of each cluster node, including the role, network settings, OS installation disk, and current phase.

* **Logs**, `logs/`: Logs of all containers in all the cluster's pods.

* **Events**, `events/`, `Event/`: Kubernetes events in YAML format and textual platform event logs for key namespaces.

#### nodes/ {#archive-nodes}

Diagnostic data for each cluster node. Each node is represented by a dedicated directory named with its IP address.

* **System information**: Files with low-level data about the node's state:

    * `controller-runtime.log`: Talos controllers log.

    * `dmesg.log`: Linux kernel messages.

    * `dns-resolve-cache.log`: DNS cache state.

    * `devices`: Device table.

    * `io`: I/O statistics.

    * `mounts`: Mount table.

    * `processes`: List of processes.

* **Node resources**, `resources/`: YAML files with the states and configurations of Talos resources.

    * **Network**: State and configuration of the network subsystem. IP addresses on interfaces, link statuses (_up_/_down_, _MTU_, _driver_), routes, DNS servers and search domains, NTP servers, hostname and domain name, MAC addresses, network status. Examples of files: `addressstatuses.net.talos.dev.yaml`, `linkstatuses.net.talos.dev.yaml`, `routestatuses.net.talos.dev.yaml`.

    * **Kubernetes**: The configuration and status of the `control plane` and `kubelet` components, i.e., the full specifications of static pods, node status, `kubelet` parameters, API server and `controller-manager` settings (serviceCIDR, podCIDRs), and bootstrap manifests and their application status. Examples of files: `staticpods.kubernetes.talos.dev.yaml`, `staticpodstatuses.kubernetes.talos.dev.yaml`, `nodestatuses.kubernetes.talos.dev.yaml`.

    * **etcd**: Configuration and state of the `etcd` cluster, including the image, advertise/listen subnets, extraArgs, instance specification (name, addresses), and cluster member ID. Examples of files: `etcdconfigs.etcd.talos.dev.yaml`, `etcdspecs.etcd.talos.dev.yaml`, `pkistatuses.etcd.talos.dev.yaml`.

    * **Storage**: State of the disk subsystem and volumes, i.e., block devices and disks (path, size, UUID, symbolic links), volumes with file systems, the system disk, configuration and status of the system volumes (overlay/directory type, EPHEMERAL parentID, SELinux labels), mount requests from services (`cri`, `etcd`, `kubelet`) and their statuses, and the volume lifecycle. Examples of files: `disks.block.talos.dev.yaml`, `volumestatuses.block.talos.dev.yaml`, `mountstatuses.block.talos.dev.yaml`.

    * **Runtime**: System-wide node parameters, i.e., kernel parameters, host status, Talos version, loaded kernel modules with dependencies, system service status, extension configurations and metadata (`yc-credential-provider`, `local-registry`, `secret-bundle`), metadata load status, and so on. Examples of files: `kernelparamstatuses.runtime.talos.dev.yaml`, `machinestatuses.runtime.talos.dev.yaml`, `services.v1alpha1.talos.dev.yaml`.

    * **Secrets**: PKI and secret configuration (contents hidden): `etcd` secrets, Kubernetes root and operational secrets, `kubelet` secrets, API and `trustd` certificates, certificate SANs, maintenance secrets and certificates. Examples of files: `etcdsecrets.secrets.talos.dev.yaml`, `kubernetesrootsecrets.secrets.talos.dev.yaml`, `apicertificates.secrets.talos.dev.yaml`.

    * **Hardware**: Hardware information, including processors (number of sockets, cores, frequency, vendor), memory modules (count, size, vendor), PCI devices, and system information. Examples of files: `processors.hardware.talos.dev.yaml`, `memorymodules.hardware.talos.dev.yaml`, `systeminformations.hardware.talos.dev.yaml`.

    * **Performance**: Resource usage statistics, including per-core CPU load and detailed memory statistics. Examples of files: `cpustats.perf.talos.dev.yaml`, `memorystats.perf.talos.dev.yaml`.

    * **Service**: Talos meta-resources, i.e., namespaces with descriptions, resource type definitions with aliases, cluster information, node identity, SBOM components with versions and licenses. Examples of files: `namespaces.meta.cosi.dev.yaml`, `resourcedefinitions.meta.cosi.dev.yaml`, `infos.cluster.talos.dev.yaml`.

* **Node service logs** `service-logs/`: Logs and statuses of the Talos system services.

    * `.log`: Service operation log.

    * `.state`: Current state of the service.

* **`control plane` logs**, `kubernetes-logs/kube-system/`: Logs of the Kubernetes system pods running on this node.

#### cluster/ {#archive-cluster}

The {{ stackland-name }} cluster's configuration files and its installation logs.

* **Cluster configuration**, `config/`: Main configuration files:

    * `cluster.yaml`: General cluster configuration.

    * `hosts.yaml`: Configuration of each cluster host.

* **Diagnostic log**, `diagnostics.log`: Log of the diagnostic information collection process.

* **Installation logs**, `install/`: Installation process log.

### Use cases for the diagnostic archive {#scenarios}

#### Verifying the success of installation {#check-installation}

Open `cluster/platformconfigs/main.yaml` and check the state: `status.initialInstall.state: Installed`. If the state is different, the following actions will help locate the cause:

1. Check the installer logs in `cluster/install/install-*.log` for the overall installation progress and possible errors at various stages.

1. Check the status of all components. If any components are not in the `Ready` status, navigate to [Component diagnostics](#diagnose-component).

1. Open `cluster/nodes/` and make sure all nodes are in the `Ready` status. If a node is in a different status, navigate to [Node troubleshooting](#diagnose-node).

1. Check the system service logs on the nodes in `nodes/<IP>/service-logs/`. If you encounter issues during installation, first look at `etcd.log` and `kubelet.log`.

1. Open `nodes/<IP>/resources/machinestatuses.runtime.talos.dev.yaml` and check: `stage: running` and `ready: true`.

#### Component diagnostics {#diagnose-component}

Find the component in question at `cluster/componentinstallations/<component_name>-main.yaml` and check the phase (`phase`). If, after the component installation completes, the status differs from `Ready`, the following actions will help locate the cause:

1. Check the `message` field of the `cluster/componentinstallations/￼<component_name>-main.yaml` resource for errors.

1. Find the corresponding configuration in `cluster/<component_name>configs/main.yaml`. Make sure the parameters are correct if the component was configured.

1. Find the component pod logs in `logs/<namespace>/<pod-name>/` and check them for errors.

1. Check the events in `events/` for the component's namespace for errors. Events make it easy to determine the sequence of the failure.

#### Node troubleshooting {#diagnose-node}

1. Open `nodes/<IP>/resources/services.v1alpha1.talos.dev.yaml` and check the status of system services: `running`, `healthy`. Services with `healthy: false` require attention first.

1. Find the logs of the service in question in `nodes/<IP>/service-logs/<service>.log` and check them for errors. The `<service>.state` file contains the current state of the service.

1. If you suspect hardware or system-wide problems, open `nodes/<IP>/dmesg.log`. This log contains Linux kernel messages since the node booted and is useful for troubleshooting: OOM and process terminations, disk I/O errors, network driver problems, hardware failures, file system errors, kernel module loading problems.

1. Check `nodes/<IP>/processes` for processes that are frozen or consuming an abnormal amount of resources.

#### `control plane` troubleshooting {#diagnose-control-plane}

Open `nodes/<IP>/kubernetes-logs/kube-system/` on all control plane nodes and check the `kube-apiserver`, `kube-controller-manager`, and `kube-scheduler` logs. The presence of `*-exited.log` files indicates an abnormal termination of the component. Next:

1. Open `nodes/<IP>/resources/staticpodstatuses.kubernetes.talos.dev.yaml` and check the status of static pods: the containers' `restartCount` and `state`.

1. If `kube-apiserver` does not start, check `nodes/<IP>/resources/etcdmembers.etcd.talos.dev.yaml` and `pkistatuses.etcd.talos.dev.yaml`: the status of `etcd` and its PKI.

1. For a comprehensive analysis, open `logs/kube-system/` in `k8s/`, where the logs of the `control plane` pods from all nodes are collected.

1. Check `nodes/<IP>/service-logs/etcd.log` for quorum errors or issues with the `etcd` disk.

## Monitoring and logging for troubleshooting {#monitoring-and-logging}

In addition to `sladm diag`, built-in monitoring and logging tools can be used for diagnostics.

### kubectl {#kubectl}

To view logs in real time, you can use the standard Kubernetes commands:

```bash
# Logs of a specific pod
kubectl logs -n <namespace> <pod-name>

# Logs of all pods with the _app=console_ label
kubectl logs -n stackland-console -l app.kubernetes.io/name=stackland-console
```

### Grafana Loki {#grafana-loki}

To view logs, you can also use the built-in logging system based on Grafana Loki. Proceed as follows:

1. Open the Grafana web UI at `https://grafana.sys.<cluster_domain>`.

1. In the side menu, select **Explore**.

1. In the data source drop-down list, select **Loki**.

1. In the query field, configure filters to retrieve the relevant logs, specifying the namespace, pod name, log level, and other parameters.

    ![Built-in logging system based on Grafana Loki](../../_assets/cookbooks/installation/04-01-grafana-loki-logs.png)

The logs of all cluster pods are automatically collected by the Fluent Bit agent and sent to Loki, so they are available for search and analysis immediately after the platform is installed.

### Metrics and dashboards {#metrics-dashboards}

When diagnosing faults, it is useful to employ metrics and built-in dashboards together with logs. Grafana provides a variety of ready-made dashboards for monitoring the state of the cluster and its components. All dashboards are available in the **Dashboards** section of the Grafana web interface.

{% note warning %}

The credentials for logging in to Grafana are stored in the `grafana-admin-credentials` secret in the `stackland-monitoring` namespace.

{% endnote %}

![The _Dashboards_ section in the Grafana web interface](../../_assets/cookbooks/installation/04-02-grafana-dashboards-section.png)

### Grafana Alerts {#grafana-alerts}

The built-in set of alerts helps identify problems in the platform's operation and points to a possible source of the problem. All alerts can be viewed in the **Alerting** of the Grafana web UI.

![Alerts in the Grafana web UI in the _Alerting_ section](../../_assets/cookbooks/installation/04-03-grafana-alerting-section.png)

* **Components and situations covered by alerts**

    * **Pods and workloads**: CrashLooping, prolonged pending start, OOMKilled, pod eviction, replica mismatch in the Deployment, StatefulSet, or DaemonSet, stuck rollouts.

    * **Cluster nodes**: Node unavailability, file system and inode exhaustion, high CPU utilization, system saturation, network errors, file descriptor problems, degraded RAID, disk failure, clock desynchronization.

    * **etcd**: Missing cluster members, leader loss, high leader change rate, gRPC errors, slow requests, high `fsync` and `commit` duration, database filling up, fragmentation.

    * **Kubernetes API**: API server unavailability, high request latency, authentication errors, client certificate expiration, aggregated API errors.

    * **Monitoring**: Prometheus unavailability, configuration errors, issues when sending alerts to Alertmanager, high query load, remote write lag.

    * **Logging**: Fluent Bit unavailability, high output error rate, record loss, storage overflow, Loki query errors, high Loki latency.

    * **Storage**: `PersistentVolume` exhaustion, insufficient space in a `VolumeGroup`, `TopoLVM` or `TopoVGM` unavailability, `degraded` volume state.

    * **Certificates**: cert-manager certificate expiration, cert-manager unavailability.

    * **Quotas and resources**: Exceeding namespace quotas, CPU and memory overcommit, high CPU throttling.

## Summary {#summary}

You have learned how to perform diagnostics of a {{ stackland-name }} cluster. Here are the key takeaways to remember:

* The `sladm diag` command creates a full snapshot of the cluster state (logs, configs, events), which can be used for both independent diagnostics and contacting support.

* The archive structure allows you to quickly localize the problem. `cluster/` contains the installation configuration and logs for verifying deployment success. `k8s/` contains the full state of Kubernetes objects and platforms for diagnosing components, workloads, and access rights. `nodes/` contains the low-level state of each Talos node for diagnosing system services, networking, storage, `etcd`, and hardware issues.

* Use Grafana Loki and the built-in dashboards for real-time metric monitoring to identify problems before they reach a critical stage. Alerting can be configured using Grafana Alerts.
