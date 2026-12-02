---
alternate:
  - href: en/stackland/cookbooks/dev-team-onboarding/04-quotas.md
    type: text/markdown
    title: Markdown version
---
# Setting up quotas

This recipe will show you how to control the utilization of CPU, memory, and other project-level resources.

You will learn:

* How quotas work in {{ stackland-name }}.

* How to set up a project-level quota via the `Project` resource.

* How to check quota usage.

* What to do if quotas are exceeded.

## How quotas work in {{ stackland-name }} {#how-quotas-work}

In {{ stackland-name }}, you set up quotas at the **project level** via the `Project` resource. A quota limits the **total** of resources consumed by all namespaces that are part of the project.

### Supported quota types {#quota-types}

#|
|| **Resource** | **Description** ||
|| `requests.cpu` | Total requested CPU for all pods across all project namespaces ||
|| `requests.memory` | Total requested memory for all pods ||
|| `limits.cpu` | Total CPU limit for all pods ||
|| `limits.memory` | Total memory limit for all pods ||
|| `requests.storage` | Total storage capacity for all PVCs ||
|| `count/pods` | Maximum number of pods per project ||
|| `count/persistentvolumeclaims` | Maximum number of PVCs per project ||
|| `secrets` | Maximum number of secrets per project ||
|| `requests.nvidia.com/gpu` | Total number of GPUs for all pods ||
|| `storage.stackland.yandex.cloud/buckets-count` | Maximum number of {{ objstorage-name }} buckets you can create ||
|| `storage.stackland.yandex.cloud/volume-size` | Maximum total volume of data you can store in all {{ objstorage-name }} buckets ||
|#

## Creating a project-level quota {#create-project-quota}

{% note info %}

You can set project quotas both via the CLI and the management console.

{% endnote %}

{% list tabs group=instructions %}

- Management console {#console}

  1. In the management console, navigate to the **Projects** page.

  1. Click **···** (three dots) next to the `team-alpha` project. If you had not created this project, see the [Preparing a project and team namespaces](02-project-and-namespaces.md) recipe.

      ![Project display in the management console](../../_assets/cookbooks/dev-team-onboarding/04-02-console-project-view.png)

  1. Select **Edit**.

  1. Under **Quotas**, specify the resource type and quota value. Use the following values for the example:

      * `limits.cpu`: 4

      * `limits.memory`: 4 Gi

      * `pods`: 1

      * `requests.cpu`: 2

      * `requests.memory`: 2 Gi

      * `secrets`: 1

  1. Click **Save**.

  ![Project editing page in the management console](../../_assets/cookbooks/dev-team-onboarding/04-03-console-edit-project.png)

- CLI {#cli}

  **Step 1. Add quotas to the project**

  1. Edit the `Project` resource:

      ```bash
      kubectl edit project team-alpha
      ```

  1. Add the `spec.quotas` section if it is not there already:

      ```yaml
      apiVersion: stackland.yandex.cloud/v1alpha1
      kind: Project
      metadata:
        name: team-alpha
      spec:
        description: "Project of team Alpha"
        quotas:
          requests.cpu: "2"
          limits.cpu: "4"
          requests.memory: "2Gi"
          limits.memory: "4Gi"
          secrets: "1"
          pods: "1"
      ```

  **Step 2. Check quota application**

  Use the `describe` command to check quotas:

  ```bash
  kubectl describe project team-alpha
  ```

  In the output, you will the quotas that were set up earlier:

  ```plaintext
  ...
  Spec:
    Description:   Project of team Alpha
    Display Name:  Team Alpha
    Quotas:
      limits.cpu:       4
      limits.memory:    4Gi
      Pods:             1
      requests.cpu:     2
      requests.memory:  2Gi
      Secrets:          1
  ...
  ```

{% endlist %}

## Checking quota usage {#check-quota-usage}

Create cluster objects to see how the use of resources changes in quotas.

### Step 1. Check current quota usage {#view-usage}

Before you create a workload, view the current status:

```bash
kubectl describe project team-alpha | grep -A 20 Usage
```

If you had never created resources in the namespace, you will see **zero usage** of all resources.

### Step 2: Create a pod with a request for resources {#create-pod}

Create a file named `test-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: test-pod-1
  namespace: team-alpha-dev
spec:
  containers:
  - name: nginx
    image: nginx:latest
    resources:
      requests:
        cpu: "500m"
        memory: "256Mi"
      limits:
        cpu: "1000m"
        memory: "512Mi"
```

Apply the manifest:

```bash
kubectl apply -f test-pod.yaml
```

### Step 3: Check the change in quota usage {#check-usage-change}

You can look up quota usage with the help of `describe`:

```bash
kubectl describe project team-alpha | grep -A 20 Usage
```

The following values should now appear in `status.usage`:

```plaintext
  Usage:
    count/persistentvolumeclaims:  0
    count/pods:                    1
    limits.cpu:                    1
    limits.ephemeral-storage:      0
    limits.memory:                 512Mi
    requests.cpu:                  500m
    requests.ephemeral-storage:    0
    requests.memory:               256Mi
    requests.storage:              0
    Secrets:                       0
```

You can also view quota usage in the management console by going to the **Main** section in the project of interest.

![Quota display on the project page in the management console](../../_assets/cookbooks/dev-team-onboarding/04-04-console-quota-usage.png)

### Step 4: Create a second pod with quotas exceeded {#exceed-quota}

Create a second pod with CPU quotas exceeded but in a different namespace: `team-alpha-dev`.

Create a file named `test-pod-2.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: test-pod-2
  namespace: team-alpha-dev
spec:
  containers:
  - name: nginx
    image: nginx:latest
    resources:
      requests:
        cpu: "2000m"
        memory: "256Mi"
      limits:
        cpu: "3000m"
        memory: "512Mi"
```

```bash
kubectl apply -f test-pod-2.yaml
```

As you proceed, you will get an error message saying which quota limit has been exceeded and by how much:

```plaintext
Error from server (Forbidden): error when creating "test-pod-2.yaml": admission webhook "validate-v1-pod-quota.stackland.yandex.cloud" denied the request: quota exceeded: requests.cpu (requested: 2, available: 1500m, limit: 2)
```

The error text says that you have reached your `requests.cpu` quota limit, and that, with 2 CPUs (or `2000m`) requested, only `1500m` is available, with the maximum quota of 2 CPUs (`2000m`). `1500m` available because to create `test-pod-1` you spent `500m` from your `2000m` quota.

## What to do if the limit is reached {#quota-exceeded}

Once the limit is reached, you cannot create new resources. Read on to learn how to handle this issue.

{% note info %}

We are discussing CPU and memory quotas.

{% endnote %}

* **Optimization**. Reduce `requests` and `limits` in your app manifests if possible.

* **Deleting resources**. Delete unused resources.

* **HPA**. Turn on HPA (Horizontal Pod Autoscaler) for autoscaling. Services that are not under a lot of load will be deployed in fewer instances thus freeing up resources for other workloads.

* **Increasing quotas** if possible.

* **Reallocation of resources**. If possible, transfer workloads to other projects.

## Summary {#summary}

You have set up quotas for the `team-alpha` project. Key takeaways:

* A project-level quota limits the total of resources consumed by all project namespaces.

* You can check quota usage via `describe` or the management console.

* If trying to create a resource in excess of the quota, you will get the `quota exceeded` error.

* If you exceed your quotas, try reducing `requests` and `limits` in the app manifests, deleting unused resources, turning on HPA, redistributing your resources, or increasing your quotas.
