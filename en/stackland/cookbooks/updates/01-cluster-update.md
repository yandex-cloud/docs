---
alternate:
  - href: en/stackland/cookbooks/updates/01-cluster-update.md
    type: text/markdown
    title: Markdown version
---
# Cluster upgrade

In this recipe, you will learn about the mechanics of the {{ stackland-name }} update process, the risks involved, and how to get ready for a cluster update. You will also learn how to start and monitor the update process.

## How {{ stackland-name }} update works {#how-update-works}

Understanding the update architecture will help you prepare your cluster for the procedure and overcome the problems you may encounter during the update.

### Process overview {#process-overview}

{{ stackland-name }} update is an idempotent procedure of bringing the cluster to the target state described in installation configurations. The update process spans three levels:

* Operating system (Talos)

* System images (`kubelet`, `etcd`, Cilium)

* Platform components (IAM, Monitoring, {{ objstorage-name }}, other)

#### Key principles {#key-principles}

* **Idempotency**. Running `sladm` is idempotent. If the process is interrupted (e.g., if the pod is restarted on another node) `sladm` once again checks what state the nodes are in and resumes operation from where it left off. The already updated nodes are skipped.

* **Rolling update.** Nodes are updated one by one, which makes stateful services available during the update.

* **Node update procedure.** `control-plane` nodes are updated before the `worker` nodes.

* **Rollback.** Unsuccessful updates are automatically rolled back.

{% note warning %}

Manual rollback is not supported.

{% endnote %}

The `sladm` utility compares the cluster's actual state against preferred state, calculates the difference, and applies the changes in correct order thereby ensuring fault tolerance and ability to resume operation following an interruption.

### Update process {#update-process}

An update can be divided into five key stages.

#### Stage 1. Update execution and configuration validation {#stage-validation}

1. The `sladm` job begins operating in the `stackland-install` namespace.

1. Mounting the cluster configuration:

    * ConfigMap: `stackland-cluster-config` (`cluster.yaml`), `stackland-hosts-list` (`hosts.yaml`)

    * Secret: `stackland-secrets-config` (`secrets.yaml`).

1. Validating the configuration files.

#### Stage 2. Image loading {#stage-images}

1. `sladm` loads images for the release from `cr.yandex`.

1. `sladm` forms an OCI bundle.

#### Stage 3. Rolling update of nodes {#stage-update-nodes}

1. Nodes are updated strictly one by one, with `control-plane` going first.

1. For each node:

    * `sladm` connects to the node's Talos API.

    * `sladm` loads images to the node's local registry (`<hostname>:5001`).

    * `sladm` runs `kubelet`.

    * `sladm` checks the Talos version and list of extensions.

    * If the installed Talos version is not the same as the target one, `sladm` starts a Talos update through `stackland-installer`.

    * Once Talos is updated, the node reboots.

    * After the reboot, the system components get configured (`kubelet`, `etcd`, etc.).

    * If there are changes in the system components, the node reboots.

    * After all the reboots, the node changes its status to `Configuring`.

#### Stage 4. `sladm` shutdown {#stage-sladm-complete}

1. The `sladm` job waits for all nodes to go `Ready`.

1. The `sladm` job is completed.

{% note warning %}

Platform components continue to be updated asynchronously.

{% endnote %}

#### Stage 5. Updating platform components {#stage-components}

1. The Manager component takes over control when the infrastructure is ready.

1. The Manager component calculates the difference between the current and target state for each component.

1. The Manager component applies the changes in the following sequence:

    * **Add**: Installing new components.

    * **Edit**: Updating existing components.

    * **Delete**: Deleting components that are not in the target manifest.

    Each component is updated taking into account its dependencies. For example, IAM depends on `certificate-manager` and `volumes`.

1. Component Manager notes down the update status in the `ComponentInstallation` resource.

## Recommendations prior to an update {#before-update}

Same as with other critical operations, you should perform a number of actions and checks prior to updating the platform. We have grouped our recommendations into several blocks.

* {{ stackland-name }} and its components

* User loads

* Managed services

### {{ stackland-name }} and its components {#check-platform}

Make sure the platform is ready for an update. Follow these recommendations:

1. **Release channel check**

    The release channel determines which {{ stackland-name }} versions are available for the upgrade: stable releases (Stable) or new function testing releases (Alpha). The default channel is Stable.

    To perform a release channel check, run this command:

    ```bash
    kubectl describe platformconfig main | grep 'Release Channel'
    ```

    ```plaintext
    Release Channel:            Stable
    ```

1. **Reading the target version Release Notes**

    Prior to any update, make sure you have read the Release Notes of your target version. The new version may contain updates calling for extra actions.

1. **Cluster health check**

    The `talosctl health` command performs a comprehensive cluster health check. For more information, see [{#T}](../../operations/troubleshooting.md#talosctl-usage).

    All checks must be successful:

    ```bash
    # Specify the IP address of any control-plane node
    talosctl --nodes 172.19.11.136 health
    ```

    ```plaintext
    discovered nodes: ["172.19.11.136" "172.19.11.137" "172.19.11.138"]
    waiting for etcd to be healthy: ...
    waiting for etcd to be healthy: OK
    waiting for etcd members to be consistent across nodes: ...
    waiting for etcd members to be consistent across nodes: OK
    waiting for etcd members to be control plane nodes: ...
    waiting for etcd members to be control plane nodes: OK
    waiting for apid to be ready: ...
    waiting for apid to be ready: OK
    ...
    ```

1. **Checking the status of platform components**

    All components should be `Ready`.

    ```bash
    kubectl get componentinstallations
    ```

    ```plaintext
    NAME                       PHASE      VERSION   MESSAGE                            AGE
    certificate-manager-main   Ready      26.2.1    Component is in the target state   2d17h
    console-main               Ready      26.2.1    Component is in the target state   2d16h
    dns-main                   Ready      26.2.1    Component is in the target state   2d17h
    ```

1. **Checking for available resources**

    * **Free disk space.** Make sure the nodes have enough free space because during the update they will have to receive new container images.

        ```bash
        # Output to GiB with filtering
        kubectl get volumegroups -n stackland-volumes -o json | jq '.items[] | select(.status.free != null) | {name: .metadata.name, free_bytes: .status.free, free_gib: (.status.free | tonumber / 1073741824)}'
        ```

        ```json
        ...
        {
          "name": "vg-other-node2",
          "free_bytes": "256750125056",
          "free_gib": 239.1171875
        }
        ...
        ```

        ```bash
        # Output to Bytes
        kubectl -n stackland-volumes get volumegroups -o custom-columns='NAME:.metadata.name,FREE:.status.free'
        ```

        ```plaintext
        NAME             FREE
        ...
        vg-nvme-node2    <none>
        vg-nvme-node3    <none>
        vg-other-node1   213800452096
        vg-other-node2   256750125056
        vg-other-node3   256750125056
        ...
        ```

    * **Memory and CPU.** Check memory and CPU headroom because during the update the workloads will migrate from the node to other nodes.

        You can check resource utilization via the built-in Grafana dashboards, e.g., the `Node Exporter Full` dashboard. Run the check for each node.

        ![Checking resource utilization via Grafana](../../_assets/cookbooks/updates/01-01-grafana-resource-usage.png)

        You can also do this check via `kubectl`:

        ```bash
        kubectl top nodes
        ```

        ```plaintext
        NAME    CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%
        node1   1826m        5%     11248Mi         17%
        node2   2436m        7%     11569Mi         18%
        node3   2529m        7%     11090Mi         17%
        ```

1. **Backing up `etcd`**

    Create an `etcd` snapshot on any `control-plane` node. This will allow you to restore the cluster in the event of a serious failure:

    ```bash
    # Specify the IP address of any control-plane node
    talosctl etcd snapshot ./etcd-pre-upgrade-$(date +%Y%m%d-%H%M%S).snapshot -n 172.19.11.136
    ```

    ```plaintext
    etcd snapshot saved to "./etcd-pre-upgrade-20260702-101107.snapshot" (458379296 bytes)
    snapshot info: hash c578568b, revision 53621386, total keys 4408, total size 458379264
    ```

1. **Creating a diagnostic archive**

    The diagnostic archive contains the cluster state information and all manifests. This information may help if you have problems during and after the update.

    ```bash
    sladm diag --artifacts-dir ./pre-upgrade-backup
    ```

### User loads {#user-workloads}

This block of recommendations is dedicated to user applications deployed in the cluster.

1. **Obsolete Kubernetes API check**

    One of the most common reasons of update failures is using API versions removed from the new Kubernetes release. Check the manifests and existing cluster resources ahead of time.

    {% note tip %}

    You can use the [`pluto`](https://github.com/FairwindsOps/pluto) utility to search for distressed objects.

    {% endnote %}

    All distressed objects must be updated to relevant API versions prior to updating the cluster.

1. **Pod status check**

    Make certain that all user pods are stable.

1. **`PodDisruptionBudget` (PDB) check**

    During the update, the nodes will be isolated (`drain`) one by one to evacuate the pods. If your application has just one replica or has no PDB, expect brief downtime. Check that your critical services have `PodDisruptionBudget` set up for them.

1. **Manual backup of application data**

    Even though updating does not directly affect Persistent Volume, we recommend you to initiate an out-of-schedule backup of all critical data.

### Managed services {#managed-services}

If the cluster hosts managed services, e.g., PostgreSQL, {{ CH }}, Kafka®, we recommend you to run additional software-specific checks and action before updating {{ stackland-name }}.

As an illustration, consider a three-node default configuration PostgreSQL cluster deployed in the `team-alpha-dev` namespace. The risks you run when updating a cluster like that are in the table below:

#|
|| **Risk** | **Description** ||
|| Loss of connection to the database | During node updates, PostgreSQL pods can restart thus causing the database to go briefly unavailable ||
|| Backup problems | During the update, you may temporarily lose the ability to back up in S3. ||
|| Reduced performance | During node updates, the cluster operates with a reduced number of replicas (two out of three), which may compromise performance at a high load ||
|| Data loss on failure | If an update is aborted during the replica switchover phase and the cluster loses quorum, it may result in a mismatch of WAL positions between replicas. This may cause already confirmed transactions to be irreversibly lost ||
|| WAL archiving problems | During node rebooting, WAL archiving in S3 may be interrupted ||
|#

#### Recommendations {#postgresql-recommendations}

1. **Cluster health check.** All nodes should be `Ready`.

    ```bash
    kubectl get postgresqlclusters -n team-alpha-dev
    ```

    ```plaintext
    NAME                      AGE   INSTANCES   READY   STATUS    PRIMARY                     VERSION
    postgresql-cluster-ug91   3d    3           3       running   postgresql-cluster-ug91-2
    ```

1. **Manual backup** in case of failure. The process is described in [{#T}](../../operations/postgresql/new-copy.md).

{% note warning %}

Make sure to verify that the backup process has completed successfully, and check that the backup in the S3 bucket.

{% endnote %}

## Running an update {#run-update}

Below is a description of how to update to version 26.2.2 for a cluster with internet access.

{% note info %}

For details about the update process, including in an isolated environment, see [Updating a cluster](../../operations/cluster/upgrade-cluster.md).

{% endnote %}

{% list tabs group=instructions %}

- Management console {#console}

  1. In the left-hand menu, select **Settings**.

  1. In the submenu, select **Update**.

  1. Change the release channel to Alpha and click **Save**.

      ![Configuring an update in the Stackland management console](../../_assets/cookbooks/updates/01-03-console-update-settings.png)

  1. Click **More** to go to the cluster update initiation page.

  1. Under **Version**, select 26.2.2.

      ![Selecting the target version for the update](../../_assets/cookbooks/updates/01-04-console-target-version.png)

  1. Click **Start update**.

- CLI {#cli}

  **Step 1. Getting current version**

  To check the cluster's current version, you can use the custom resource named `targetinstallationstates`:

  ```bash
  kubectl get targetinstallationstates -o yaml | grep currentVersion
  ```

  ```plaintext
      currentVersion: 26.2.1
  ```

  Or check the versions of the platform components:

  ```bash
  kubectl get ComponentInstallation
  ```

  ```plaintext
  NAME                       PHASE      VERSION   MESSAGE                            AGE
  certificate-manager-main   Ready      26.2.1    Component is in the target state   2d17h
  console-main               Ready      26.2.1    Component is in the target state   2d17h
  dns-main                   Ready      26.2.1    Component is in the target state   2d17h
  ...
  ```

  **Step 2. Changing the update release channel**

  To install version 26.2.2, change the update channel to Alpha. To do it, edit the `platformconfigs` custom resource by replacing the `releaseChannel` field value to Alpha.

  ```bash
  kubectl edit platformconfigs.stackland.yandex.cloud
  ```

  **Step 3. Getting available release versions**

  To check for available releases and the sequence of updates, run this command:

  ```bash
  kubectl get availablereleases main -o yaml
  ```

  Find target version 26.2.2 and ascertain that you can update to it from the current one:

  ```yaml
  apiVersion: stackland.yandex.cloud/v1alpha1
  kind: AvailableReleases
  metadata:
    name: main
  spec: {}
  status:
  ...
    releases:
    - installerImage: cr.yandex/stackland/system/sladm:26.2.2
      publishedAt: "2026-08-13T08:33:47Z"
      ready: true
      upgradeFrom:
      - 26.2.1
      - 26.1.5
      version: 26.2.2
  ...

  ```

  The example shows that you can update from current version 26.2.1 to the latest available 26.2.2.

  **Step 4. Running the update**

  Create a manifest file, e.g., using the `touch upgrade.yaml` command, and paste the content:

  ```yaml
  apiVersion: stackland.yandex.cloud/v1alpha1
  kind: TargetInstallationState
  metadata:
    name: main
  spec:
    targetVersion: "26.2.2"
    installationTimeout: "2h"
  ```

  In this file:

  * `targetVersion` is the target version for the update, in this case, 26.2.2.

  * `installationTimeout`: Update timeout.

  Apply the manifest:

  ```bash
  kubectl apply -f upgrade.yaml
  ```

{% endlist %}

## Node update process monitoring {#monitor-nodes}

After you run the update:

* In the `stackland-install` namespace, the `sladm-upgrade-main` job is run, its logs reflecting the whole update process:

    ```bash
    kubectl logs -n stackland-install job/sladm-upgrade-main
    ```

    Example of update logs with stages:

    ```plaintext
    # Stage 1: Start of update and configuration validation
    2026-08-27T12:53:19.207Z	INFO	sladm/main.go:446	PXE boot disabled
    2026-08-27T12:53:19.212Z	INFO	sladm/main.go:454	Starting SLADM installation process...
    2026-08-27T12:53:19.214Z	INFO	sladm/config.go:60	Loading Stackland configurations from directory	{"directory": "/config/"}
    2026-08-27T12:53:19.229Z	INFO	sladm/config.go:70	Stackland configurations loaded and validated successfully
    2026-08-27T12:53:19.229Z	INFO	sladm/license.go:160	In-cluster run: derived offline mode from licenseKey, license-server secrets will be materialized
    → Loaded release configuration: 26.2.2
    2026-08-27T12:53:19.231Z	INFO	sladm/main.go:497	Loaded release	{"version": "26.2.2"}
    2026-08-27T12:53:19.231Z	INFO	sladm/main.go:503	Detected sladm-upgrade job pod	{"hostname": "sladm-upgrade-main-kqclp"}
    ...

    # Stage 2: Downloading images
    ⚠ Image bundle path stackland-26.2.2-minimal-oci does not exist, downloading images
    2026-08-27T12:53:19.231Z	WARN	sladm/images.go:69	Image bundle path does not exist, will download images	{"path": "stackland-26.2.2-minimal-oci"}
    2026-08-27T12:53:19.231Z	INFO	sladm/images.go:74	Downloading images...	{"bundle": "minimal", "registry": "cr.yandex/stackland"}
    → Downloading minimal image bundle (15 images)
    2026-08-27T12:53:19.362Z	INFO	sladm/images.go:122	Downloading image bundle	{"bundle": "minimal", "imageCount": 15}
    2026-08-27T12:53:19.362Z	INFO	sladm/images.go:124	Creating image bundle folder	{"path": "stackland-26.2.2-minimal-oci"}
    ✓ Fetched the manifests for all images
    → Saving 15 images to OCI layout: stackland-26.2.2-minimal-oci
    → Pulled 2/15 images (10%)
    ...
    → Pulled 15/15 images (100%)
    ✓ Successfully saved 15 images to stackland-26.2.2-minimal-oci
    2026-08-27T12:55:24.556Z	INFO	sladm/images.go:132	Image bundle download completed	{"path": "stackland-26.2.2-minimal-oci", "imageCount": 15}
    2026-08-27T12:55:24.556Z	INFO	sladm/images.go:87	Image bundle downloaded successfully
    2026-08-27T12:55:24.556Z	INFO	sladm/images.go:90	Successfully loaded image bundle	{"imageCount": 15}
    ...

    # Stage 3: Rolling update of nodes 
    ## Initializing
    Creating COSI resources from configuration...
    Starting COSI runtime...
    Created ClusterConfig resource
    Created PlatformConfig resource	{"platform": "baremetal"}
    Created StacklandHostConfig resource for node	{"hostname": "node1.proxmox.internal", "role": "combined"}
    Created StacklandHostConfig resource for node	{"hostname": "node2.proxmox.internal", "role": "combined"}
    Created StacklandHostConfig resource for node	{"hostname": "node3.proxmox.internal", "role": "combined"}
    Created EtcdBootstrapper resource	{"hostname": "node1.proxmox.internal"}
    Created IntermediateCA resource
    Created StacklandClusterConfig resource
    Created StacklandSecretsConfig resource
    Running pre-installation node config checks...
    Starting Stackland 26.2.2 release reconciliation
    Installation workflow started, waiting for completion...	{"installationTimeout": 7200, "recoveryTimeout": 600}
    ...

    ## Connecting to Talos API
    Created initial NodeInstallationStatus	{"controller": "NodeInstallationController", "namespace": "sladm-manager", "type": "MachineStatuses.sladm.yandex.cloud", "id": "node1.proxmox.internal", "job": "reconcile", "hostname": "node1.proxmox.internal"}
    ...

    ## Pushing images to local registry
    Pushing images to node local registry	{"controller": "NodeInstallationController", "namespace": "sladm-manager", "type": "MachineStatuses.sladm.yandex.cloud", "id": "node1.proxmox.internal", "job": "reconcile", "hostname": "node1.proxmox.internal", "nodeIP": "172.19.11.136", "registry": "node1.proxmox.internal:5001", "imageCount": 14}
    → Pushing 14 images to node1.proxmox.internal:5001
    ✓ Successfully pushed 14 images to node1.proxmox.internal
    ...

    ## Running kubelet
    Service start requested	{"controller": "NodeInstallationController", "namespace": "sladm-manager", "type": "MachineStatuses.sladm.yandex.cloud", "id": "node1.proxmox.internal", "job": "reconcile", "hostname": "node1.proxmox.internal", "service": "kubelet"}
    ...

    ## Setting up system components and rebooting
    → Node node1.proxmox.internal: Empty → Configuring (Node is running and ready, starting post-installation configuration)
    → Initiating machine config update with reboot on node node1.proxmox.internal
    Applied machine config patches with reboot	{"controller": "NodeInstallationController", "namespace": "sladm-manager", "type": "MachineStatuses.sladm.yandex.cloud", "id": "node1.proxmox.internal", "job": "reconcile", "hostname": "node1.proxmox.internal", "nodeIP": "172.19.11.136"}
    Post-installation configuration triggered a reboot	{"controller": "NodeInstallationController", "namespace": "sladm-manager", "type": "MachineStatuses.sladm.yandex.cloud", "id": "node1.proxmox.internal", "job": "reconcile", "hostname": "node1.proxmox.internal"}
    Post-installation configuration triggered a reboot, waiting for node to restart	{"controller": "NodeInstallationController", "namespace": "sladm-manager", "type": "MachineStatuses.sladm.yandex.cloud", "id": "node1.proxmox.internal", "job": "reconcile", "hostname": "node1.proxmox.internal"}
    Node successfully rebooted after configuration change	{"controller": "NodeInstallationController", "namespace": "sladm-manager", "type": "MachineStatuses.sladm.yandex.cloud", "id": "node1.proxmox.internal", "job": "reconcile", "hostname": "node1.proxmox.internal"}
    ...

    # Step 4: Completing the update job 
    Node node2.proxmox.internal reconciled successfully
    Node node3.proxmox.internal reconciled successfully
    Node node1.proxmox.internal reconciled successfully
    → Node node2.proxmox.internal: Configured → Ready (All components are ready, node installation complete)
    → Node node1.proxmox.internal: Configured → Ready (All components are ready, node installation complete)
    → Node node3.proxmox.internal: Configured → Ready (All components are ready, node installation complete)
    ✓ Your Stackland cluster is ready
    Installation completed: success=true
    ✓ Reconciliation completed successfully
    Clusteradmin kubeconfig is now available at /root/.kube/config
    ```

* You now get the new `targetinstallationstate` resource you can use to monitor the overall update status:

    ```bash
    kubectl get targetinstallationstate main
    ```

    ```plaintext
    NAME   TARGET VERSION   CURRENT VERSION   PHASE       MESSAGE                                                         AGE
    main   26.2.2           26.2.2            Completed   Successfully upgraded to version 26.2.2, all components ready   2d19h
    ```

    To view detailed information, run:

    ```bash
    kubectl describe targetinstallationstate main
    ```

    The `status` field displays:

    * `currentVersion`: Currently installed version.

    * `phase`: Update stage:

        * `Pending`: Update pending.

        * `Running`: Update in progress.

        * `Completed`: Update completed.

        * `Failed`: Update failed.

    * `message`: Current state message.

    * `jobName`: Name of the Kubernetes update job.

    * `lastUpdateTime`: Status last update time.

## Component update process monitoring {#monitor-nodes}

After `sladm` finishes updating Talos and system components, the control goes to Component Manager. The latter is responsible for updating all the platform components.

For real-time component status monitoring run the following:

```bash
kubectl get componentinstallations -w
```

```plaintext
NAME                       PHASE      VERSION   MESSAGE
certificate-manager-main   Ready      26.2.2    Component is in the target state
console-main               Updating   26.2.1    Component is being updated
dns-main                   Ready      26.2.2    Component is in the target state
iam-main                   Updating   26.2.1    Component is being updated
...
```

Once the update is complete, all components should become `Ready`.

```bash
kubectl get componentinstallations
```

```plaintext
NAME                       PHASE   VERSION   MESSAGE                            AGE
certificate-manager-main   Ready   26.2.2    Component is in the target state   5h56m
console-main               Ready   26.2.2    Component is in the target state   5h33m
dns-main                   Ready   26.2.2    Component is in the target state   5h56m
iam-main                   Ready   26.2.2    Component is in the target state   5h48m
...
```

## Summary {#summary}

You have learned how to prepare your cluster for an update and followed the process. Key takeaways:

* A {{ stackland-name }} update is idempotent: first you update the `control-plane` nodes, then the `worker` nodes; and the process is automatically resumed if interrupted.

* To prepare a cluster for an update, you should check the platform components via `kubectl` and `talosctl`, create an `etcd` backup and a diagnostic archive.

* Version compatibility is set in the `AvailableReleases` object. Use it to check the available versions.

* To reduce risks for user workloads during the update, you should run an obsolete Kubernetes API check through `pluto`, make sure there is `PodDisruptionBudget` for critical services, and back up your data manually.

* To reduce risks for managed services during the update, consider each service individually. The general recommendation is to run a cluster health check and back up your data manually.

* You can run an update either from the management console or via the CLI.

* You can follow the progress of your update using the `sladm-upgrade-main` task logs (for nodes) and the `ComponentInstallation` resource (for platform components).

Please give us your feedback to help us improve our recipes. It will take you under 3 minutes.

[Take the survey](https://forms.yandex.ru/surveys/13904409.de2ec464d13f519954a1fab7fa333720a58d7c10/).
