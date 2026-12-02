---
alternate:
  - href: en/stackland/cookbooks/installation/03-installation-launch.md
    type: text/markdown
    title: Markdown version
---
# Running the installation

This recipe will help you run {{ stackland-name }} installation and get a functioning cluster ready for initial setup. You will learn how to manage the `sladm` utility, understand what happens at every installation stage, and check the status of the process and whether it was completed successfully.

{% note info %}

The recipe is based on version 26.2.1. The process may vary depending on the release.

{% endnote %}

## {{ stackland-name }} distribution components {#distribution}

* **The `sladm` utility**: Unified binary file that performs all operations with the cluster: installation, updates, and diagnostics collection. `sladm` does not require installation: you can just download it and make it executable.

* ** Installation ISO image**: Contains Talos Linux, the operating system that will be installed on all cluster servers. All future cluster nodes boot from this image during the initial installation.

## Main use cases for the utility `sladm` {#sladm-usage}

Before we proceed to the cluster installation, let's go over a basic set of commands that will come in handy both before and after the installation.

{% note tip %}

For more detailed information about the utility and its parameters, see the [Installation guide](../../quickstart.md) and the `sladm --help` utility reference.

{% endnote %}

* **Preparing secrets**

    Initial creation of a `StacklandSecretsConfig` resource. Generates a certificate and key for the internal certificate authority (CA) that will be used to sign the certificates of all {{ stackland-name }} services.

    ```bash
    sladm secrets add --out config/secrets.yaml --license-key key.json
    ```

* **Preparing secrets using a custom certificate and intermediate certificate authority key**

    What this means in practice:

    * All certificates that {{ stackland-name }} issues for its services will be signed by your corporate intermediate CA rather than by the platform's self-signed internal CA. Cross-service communication within the cluster, e.g., between {{ stackland-name }} components, will be secured with certificates issued by your CA.

    * Certificates issued by the `certificate-manager` component for Ingress, e.g., for the UI URLs of {{ stackland-name }} components, will also be signed by your CA.

    ```bash
    sladm secrets add \
      --out config/secrets.yaml \
      --license-key key.json \
      --int-ca-chain ca.crt \
      --int-ca-key ca.key
    ```

* **Updating an existing secret**

    This command will replace the intermediate CA certificate and key in your resource.

    ```bash
    sladm secrets update config/secrets.yaml \
      --int-ca-chain ca.crt \
      --int-ca-key ca.key
    ```

* **Checking configuration files**

    The following are checked:

    * General syntax.
    * Formats and acceptable field values.
    * Configuration consistency.
    * Availability of cluster nodes via `hostname` (a parameter from `StacklandHostsList`).

    ```bash
    sladm validate --config config/
    ```

* **Installing a cluster in an environment with internet access**

    All required artifacts are downloaded during installation:

    ```bash
    sladm install --config config/
    ```

* **Preparing artifacts**

    Used to download artifacts on a host with internet access so they can then be transferred to an isolated environment for installation:

    ```bash
    sladm pull \
      --config config/ \
      --image-bundle full
    ```

* **Installing a cluster in an isolated environment **

    ```bash
    sladm install \
      --config config/ \
      --image-bundle-folder stackland-full-oci \
      --image-bundle full
    ```

* **Collecting diagnostic information from an installed cluster**

    ```bash
    sladm diag \
      --artifacts-dir /path/to/_out \
      --install-log /path/to/install.log
    ```

## Running the installation {#run-installation}

{% note tip %}

Make sure all preparatory steps have been completed: the configuration files are complete, the secrets have been generated, and the infrastructure meets the minimum requirements. For more information, see the [Preparing for installation](02-installation-preparation.md) recipe.

{% endnote %}

{% note info %}

In this recipe, the installation is performed in an environment with internet access.

{% endnote %}

### Step 1. Checking configuration files {#validate-config}

Before installation, make sure the configuration files are correct. If there are errors, fix them.

```bash
sladm validate --config config/
```

### Step 2: Running the installation {#start-installation}

Run the {{ stackland-name }} cluster installation:

```bash
sladm install --config config/
```

The default timeout for installing {{ stackland-name }} is one hour. You can reset it if required using the `--installation-timeout` flag.

## Installation stages {#installation-stages}

Let's go over the installation steps in more detail. Understanding the processes that occur at each of these stages will help identify and fix errors if they arise.

### 1. Validating the installation configuration file {#stage-validation}

The installation files are checked for:

* Correctness of syntax.

* Formats and acceptable field values.

* General configuration consistency.

The result is a validated configuration for cluster installation, converted into `sladm`'s internal structures.

### 2. Preparing a local set of images {#stage-images}

The presence of a local directory with Docker images is checked. By default, it is named `stackland-<version>-<image_set>-oci`, e.g., `stackland-26.2.1-full-oci`. If the directory does not exist, the utility creates it and downloads the required set of images into it: `minimal` or `full`.

The `minimal` set contains only system images and assumes that the cluster has access to `cr.yandex`: any missing images will be pulled from there. If there is no access, the `full` set must be used. Until all images are fully downloaded, `sladm` performs no actions on the cluster nodes.

The result is the set of images required for installation. Then `sladm` begins deploying the cluster on individual nodes.

### 3. Preliminary node checks {#stage-node-checks}

After the node boots from the ISO image and becomes reachable over the network (port 50000), the utility checks:

* Presence of an installation IP address or resolvability of the DNS name.

* The hardware's compliance with the minimum requirements.

* Presence of the network interfaces listed in the installation files.

* Absence of filesystem metadata, LVM volumes, and RAID arrays on the target disks.

As a result, `sladm` filters out problematic nodes and explicitly points out errors that would have caused the installation to fail at later stages.

### 4. Installing Talos to disk {#stage-install-talos}

For each node, `sladm` generates its configuration: network, routes, authentication, audit logging. Then it applies this configuration to the node. After that, it installs the operating system to the hard disk and reboots it.

The result is an installed system that can boot from the hard disk. The ISO image can now be detached. If the system needs to be reinstalled on a node later, you will need to wipe the disks and re-attach the ISO image.

### 5. Loading images into the local registry {#stage-push-images}

Each node has its own registry for storing images. It is deployed on port 5001 and uses mTLS authentication. At this stage, `sladm` copies the images from the directory prepared in [Stage 2](#stage-images) into the node's local registry. Kubernetes system components, including `kubelet`, `kube-apiserver`, `etcd`, and others, are also distributed as Docker images and end up on the node during copying.

The result is a node with the set of images required to deploy the cluster. After copying, the `kubelet` service is started on the node.

### 6. Assembling an `etcd` cluster and starting static `kube-apiserver` pods {#stage-etcd}

First, `sladm` initializes `etcd` and `kube-apiserver` on a single `control-plane` node. Then the remaining `control-plane` nodes are added to this cluster. Next, the `worker` nodes are registered through the running API server. The nodes receive the secrets required for this at [Stage 4](#stage-install-talos) during the Talos installation.

The result is a running `kube-apiserver` on the `control-plane` nodes and connected `worker` nodes.

### 7. Installing CNI Cilium {#stage-cilium}

The Helm chart installs Cilium via `kube-apiserver`. It runs in `kube-proxy` replacement mode with native Kubernetes IPAM and ensures pod network connectivity, NodePort, and network policies. If the `cilium-l2` load balancer type is selected in the configuration, L2 load balancing resources are deployed additionally.

The result is an installed CNI and network connectivity between the cluster pods.

### 8. Installing extended features on the nodes {#stage-node-extensions}

If additional features are enabled for the node in the configuration, `sladm` installs the corresponding extensions, e.g., the _{{ nvidia }} GPU Support_ component. The installation is performed through the node update mechanism with messages output to the console. To apply the changes, `sladm` restarts the nodes. If the Talos OS was booted from RAW disk images, at this stage `sladm` also removes the extensions that were only needed for the initial installation.

The result is nodes with extended functionality support, if such functionality was defined in the installation files.

### 9. Installing Component Manager and providing it with settings via the CR {#stage-component-manager}

The Helm chart installs Component Manager (CM). After installation and startup, CM creates custom resource definitions (CRDs). Then `sladm` creates resources (CRs) based on these descriptions, through which the initial cluster settings are provided.

As a result, cluster deployment transitions from `sladm` to CM.

### 10. Installing components {#stage-components}

After receiving the settings, Component Manager deploys the platform components ({{ certificate-manager-name }}, {{ objstorage-name }}, Secrets Store, and others) and reconciles their state. For each component, there is a `ComponentInstallation` resource with the component name and status: `Pending`, `Installing`, `Ready`, `Error`. Progress can be tracked via these resources. Additional components are enabled via configuration CRs, e.g., `LoadBalancerConfig` for the load balancer type and address pool. `sladm` waits until the overall platform status switches to `Installed` and all components enter the `Ready` phase. If any component receives the `Error` status, `sladm` outputs the cause of the error to the log.

As a result, `sladm` saves the `kubeconfig`, outputs the cluster administrator password, and the installation is considered successful.

## Monitoring cluster installation {#monitor-installation}

The section below covers how to monitor the installation process.

### Tracking the installation command logs {#installation-logs}

The `sladm install --config ./config/` command writes a log file named `install-DDMMYY-HHMM.log` to the directory from which the installation is launched. Until `kubernetes-api` becomes available, this log is the primary source of information about the installation progress. It helps:

* **see at which stage the installation is**: The log contains messages from each controller with timestamps.

* **see the status of the nodes**, e.g.: `"Node installation status transition: from=Empty, to=Bootstrapping"`.

* **see the status of the components**, e.g.: `"Components not ready: [dns (phase: Installing), ...]"`.

* **detect errors**: Many errors may be normal at certain installation stages, and the system corrects them itself; e.g.:

    * `"Failed to create Kubeconfig resource: no ready control plane nodes found"`: An expected error at the early stages of installation.

    * `"Connection error: failed to start watching MachineStatus: rpc error: ... tls: certificate required"`: A problem with TLS certificates when connecting to a node.

    * `"the server could not find the requested resource"`: The component or CRD has not yet been created.

### Viewing component status via `kubectl` {#monitor-components}

{% note tip %}

If `kubernetes-api` remains unavailable for a long time, then an error likely occurred at the early stages of installation or there are DNS problems. Check the installation log file and DNS settings.

{% endnote %}

As a rule, `kubernetes-api` becomes available a few minutes after this message from the installer: `✓ Cluster network is ready`. After that, you can use `kubectl` or any other tools for interacting with the Kubernetes cluster to view the components' state.

```bash
# Installation status of all platform components
kubectl get componentinstallations
```

The output will show which components are not yet ready (`phase: Installing`, `phase: Pending`) and which have already received the `Ready` status.

### Viewing cluster events {#cluster-events}

You can view events (`Events`), which show problems with various Kubernetes resources:

```bash
# One-time viewing of events
kubectl get events -A --sort-by='.lastTimestamp'

# Real-time tracking
watch -n 10 kubectl get events -A --sort-by='.lastTimestamp'
```

This will help if some component has not received the `Ready` status for a long time. Events will indicate the cause, e.g., `ImagePullBackoff`, `CrashLoopBackoff`, or a lack of resources.

### Viewing pod status {#pod-status}

Shows whether all pods are running and operational:

```bash
# Output all pods from all namespaces in a state other than _Running_, and sort them by creation time
kubectl get pods -A --field-selector=status.phase!=Running,status.phase!=Succeeded --sort-by=.metadata.creationTimestamp
```

At the early stages of installation, many pods will be in the `Pending` or `ContainerCreating` status, which is normal. By the end of the installation, all pods should switch to `Running` or `Completed`.

## Post-installation cluster check {#check-cluster}

The methods we described in [the previous section](#monitor-installation) are also suitable for checking the cluster after installation. Let's describe additional methods.

### DNS check {#check-dns}

It makes sense to check DNS against the hostname written to the `kubeconfig` file after installation, that is, `api.sys.<base_domain>`. If the name resolves successfully, verify that zone delegation is working correctly. When attempting to resolve the hostname, you should get records pointing to the IP addresses of all `control-plane` or `combined` nodes in the cluster.

```bash
nslookup api.sys.stackland.internal
Server:		127.0.0.53
Address:	127.0.0.53#53

Non-authoritative answer:
Name:	api.sys.stackland.internal
Address: 172.19.11.136
Name:	api.sys.stackland.internal
Address: 172.19.11.138
Name:	api.sys.stackland.internal
Address: 172.19.11.137
```

### Checking that the LoadBalancer is working {#check-load-balancer}

Get the IP address assigned to the `envoy` service of the `LoadBalancer` type from the `stackland-ingress` namespace. The IP address must be from the `ipPools` range that you specified in `StacklandClusterConfig`.

```bash
kubectl get svc -n stackland-ingress | grep LoadBalancer | grep envoy
envoy                          LoadBalancer   10.111.3.71      172.19.11.73   80:32721/TCP,443:32444/TCP   25m
```

To verify that the virtual IP address is working correctly, check the availability of TCP port 443, since the Ingress controller is behind it.

```bash
nc -zv 172.19.11.73 443
Connection to 172.19.11.73 443 port [tcp/https] succeeded!
```

### Checking Ingress {#check-ingress}

Once you have verified that DNS and the LoadBalancer are working correctly, check the availability of the web interfaces published via Ingress. Open the {{ stackland-name }} management console in your browser: `https://console.sys.<domain>`. You will see the login and password entry page:

![Login and password entry page in the management console](../../_assets/cookbooks/installation/03-01-console-login-page.png)

### Checking the availability of the Kubernetes API and `kubeconfig` {#check-api}

Run this command:

```bash
kubectl cluster-info
Kubernetes control plane is running at https://api.sys.stackland.internal:6443
CoreDNS is running at https://api.sys.stackland.internal:6443/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy

To further debug and diagnose cluster problems, use 'kubectl cluster-info dump'.
```

The output will show the addresses of the API server and CoreDNS. If the command runs successfully, this means the cluster is running and `kubeconfig` is configured correctly.

### Checking platform status {#check-platform}

```bash
kubectl get platformconfigs
NAME   RELEASE CHANNEL   REGISTRY BASE URI     INITIAL INSTALLATION STATE   AGE
main   Stable            cr.yandex/stackland   Installed                    77m
```

When `PlatformConfig` is in the `Installed` status, the platform is ready for operation.

### Checking component status using `kubectl` {#check-components-kubectl}

`kubectl` shows whether the component has been installed:

```bash
kubectl get ComponentInstallation
NAME                       PHASE        VERSION   MESSAGE                                                                      AGE
certificate-manager-main   Ready        26.2.1    Component is in the target state                                             48m
console-main               Ready        26.2.1    Component is in the target state                                             16m
dns-main                   Ready        26.2.1    Component is in the target state                                             48m
...
```

More detailed information on specific components is also available, e.g.:

```bash
kubectl describe ComponentInstallation iam-main
Name:         iam-main
Namespace:
Labels:       <none>
Annotations:  <none>
API Version:  stackland.yandex.cloud/v1alpha1
Kind:         ComponentInstallation
Metadata:
  Creation Timestamp:  2026-08-24T18:34:52Z
  Generation:          1
  Resource Version:    115399
  UID:                 ca399c0d-cc5f-4640-993b-10688c6b7bcb
Spec:
  Component Name:  iam
Status:
  Installed Version:  26.2.1
  Message:            Component is in the target state
  Phase:              Ready
Events:               <none>
```

* `Spec.Component Name`: Component name.

* `Status.Phase`: current phase. The possible values are `Pending`, `Installing`, `Ready`, `Error`, `Updating`, `Uninstalling`.

* `Status.Installed Version`: Installed version of the component.

* `Status.Message`: Message about the current status or error.

### Checking component status via the management console {#check-components-console}

You can get information about components in the console can via this link: `https://console.sys.<domain>/system/components`.

![Viewing components in the management console](../../_assets/cookbooks/installation/03-02-console-components-view.png)

### Checking component status in Grafana {#check-components-grafana}

The status of all components can be viewed in the built-in dashboard in Grafana: _Stackland Cluster components availability_.

The login and password for accessing Grafana are stored in the `grafana-admin-credentials` secret in the `stackland-monitoring` namespace.

![_Stackland Cluster components availability_ dashboard in Grafana](../../_assets/cookbooks/installation/03-03-grafana-components-availability-dashboard.png)

## Summary {#summary}

You started the {{ stackland-name }} installation and got a working cluster. Now you know that:

* The {{ stackland-name }} distribution consists of an installation ISO image and the `sladm` utility that performs cluster installation, update, and diagnostics.

* The installation process consists of ten stages: from configuration validation and image downloading to installing Talos, configuring `etcd`, and deploying Cilium and the platform components.

* Installation progress can be tracked via the installation logs, node statuses, cluster component statuses, and cluster events.

* The success of installation can be verified via the management console, `kubectl`, and dashboards in Grafana.
