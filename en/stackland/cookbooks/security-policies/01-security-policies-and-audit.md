---
alternate:
  - href: en/stackland/cookbooks/security-policies/01-security-policies-and-audit.md
    type: text/markdown
    title: Markdown version
---
# Implementing security policies and configuration audit

This recipe will help you implement security policies in a {{ stackland-name }} cluster. You will be able to activate a policy preset, create a test project and deploy an application in it, set up custom security policies, and run a basic project audit. For each policy violation you find, you will decide either to deactivate the violation or edit the configuration.

## Policy Manager {#policy-manager}

In {{ stackland-name }}, security policies are controlled by the component called **Policy Manager**. It consolidates the tools used to audit Kubernetes resources for policy compliance and generates reports in [OpenReports](https://openreports.io/docs/api/) format. For more about this component, see [Policy Manager](../../concepts/components/policy-manager.md).

Policy Manager comes with two ready-made presets. Both are based on [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/) (PSS), the Kubernetes standard describing three levels of requirements for pods: Privileged, Baseline, and Restricted. The platform uses two out of these three levels: Baseline and Restricted.

### Baseline preset {#baseline-preset}

**Baseline** is a preset with minimum restrictions which addresses the popular privilege escalation techniques. It allows running pods without explicitly stating security settings by relying on default Kubernetes parameters buts prohibits well-known dangerous practices. This is the starting point for regular applications to prevent containers from easily leaving the isolated environment.

The preset policies are briefly described in the table below.

#|
|| **Policy** | **Description** ||
|| `stackland-restrict-apparmor-profiles` | Prohibits the use of all AppArmor profiles other than `runtime/default` and `localhost/*` ||
|| `stackland-restrict-seccomp` | Prohibits setting the Seccomp profile to `Unconfined` ||
|| `stackland-restrict-sysctls` | Allows only a limited set of the `sysctls` kernel parameters which are considered secure ||
|| `stackland-disallow-capabilities` | Prohibits adding Linux Capabilities except for a strict allowed list ||
|| `stackland-disallow-host-namespaces-ipc` | Prohibits pods to use the `hostIPC` namespace ||
|| `stackland-disallow-host-namespaces-network` | Prohibits pods to use the `hostNetwork` namespace ||
|| `stackland-disallow-host-namespaces-pid` | Prohibits pods to use the `hostPID` namespace ||
|| `stackland-disallow-host-path` | Prohibits the mounting of `hostPath`-type volumes ||
|| `stackland-disallow-host-ports` | Prohibits the use of `hostPort` except port `0` ||
|| `stackland-disallow-proc-mount` | Prohibits changing the standard `procMount` proc mount ||
|| `stackland-disallow-privileged-containers` | Prohibits running privileged containers ||
|| `stackland-disallow-selinux` | Prohibits or restricts SELinux options ||
|#

### Restricted preset {#restricted-preset}

**Restricted** is a preset containing strict restriction policies. The Restricted preset follows the latest pod security (pod hardening) practices. It incorporates the strictest policies and requires applications to work without `root` (rootless), limits their capabilities, requires Seccomp, and enforces other restrictions. Restricted is for applications requiring maximum security.

The preset policies are described in the table below.

#|
|| **Policy** | **Brief description** ||
|| `stackland-disallow-capabilities-strict` | Prohibits adding any capabilities other than `NET_BIND_SERVICE` and requires `ALL` to be explicitly reset ||
|| `stackland-restrict-seccomp-strict` | Prohibits the Seccomp profile to be explicitly set to `RuntimeDefault` or `Localhost` ||
|| `stackland-disallow-privilege-escalation` | Prohibits privilege escalation: `allowPrivilegeEscalation: false` ||
|| `stackland-require-run-as-nonroot` | Requires `runAsNonRoot: true` ||
|| `stackland-require-run-as-non-root-user` | Requires the user in the container to other than `root`: `UID > 0` ||
|| `stackland-restrict-volume-types` | Forbids the use of non-secure volume types while allowing only the core types, e.g., `configMap`, `secret`, PVC ||
|#

{% note info %}

The presets can be used either separately or together. You can also create your own policies, e.g., to control public buckets or project quotas.

{% endnote %}

Commands used to view the full list of active cluster policies and the contents of individual policies.

```bash
# getting the full list of all cluster policies
kubectl get ClusterPolicy

# getting the contents of an individual policy
kubectl get ClusterPolicy stackland-disallow-privileged-containers -o yaml
```

## Implementing security policies {#implement-policies}

Security policies can be dangerous for existing and future workloads. To avoid problems, one should be aware how policies deal with violations and how the latter can be tracked and fixed. Read on to learn about the **secure** policy implementation process.

### Violation handling methods {#violation-handling}

Prior to activating any policies, you should understand which mode they will operate in. Each policy (`ClusterPolicy`) has the `validationFailureAction` parameter which determines the response to a violation.

```yaml
spec:
  validationFailureAction: Audit   # or Enforce
```

There are two policy operating modes: Audit and Enforce.

#### Audit {#audit-mode}

When the policy is in **Audit** mode:

* The request to create or modify the resource is **allowed** even if it violates the policy.

* Kyverno enters a violation record to the `Events` and `PolicyReport` resources.

* Nothing gets blocked; the applications remain operational.

This is an observation mode allowing you to collect the statistics: who is committing the violation, how massive the violation is, which manifesto fields are distressed.

#### Enforce {#enforce-mode}

When the policy is in **Enforce** mode:

* The request to create or modify the resource is **declined** if it violates the policy.

* Kyverno rejects the request with a message from the policy's `message` field.

* No pod is created; Deployment is not renewed.

This is active protection: you cannot create or update a resource that violates the policy.

{% note warning %}

By default, all {{ stackland-name }} policies are activated in Audit mode not to disrupt existing applications.

{% endnote %}

#### Transition from Audit to Enforce {#audit-to-enforce}

The transition to Enforce requires step-by-step preparation to avoid blocking legitimate workloads.

1. **Collection of information (Audit)**

    All policies must be in Audit mode. Policy Manager collects info on violations to the `Events` and `PolicyReport` resources.

1. **Fixing**

    All violations are fixed based on the resulting reports.

1. **Re-collection of information (Audit)**

    Make sure all violations are fixed except intentionally excluded ones.

1. **Switchover**

    When a policy has no unfixed violations left, it can be switched to Enforce.

{% note tip %}

It is best to switch policies one by one, starting from the least restrictive ones (Baseline), and monitor your applications after each change.

{% endnote %}

### Activating a policy preset {#enable-preset}

By default, only the Baseline preset is active in the cluster. For added security, add Restricted.

You can activate Restricted using teo methods: via the management console or CLI.

{% list tabs group=instructions %}

- Management console {#console}

  1. In the left-hand menu, select **Security policies**.

  1. Go to the **Settings** tab.

  1. In the **Kyverno** section, check both presets: **Baseline** and **Restricted**.

  The changes will be applied automatically.

  ![Activating the Baseline and Restricted presets in the management console](../../_assets/cookbooks/security-policies/01-03-console-policy-presets.png)

- CLI {#cli}

  Edit the `policymanagerconfigs` resource:

  ```bash
  kubectl edit policymanagerconfigs
  ```

  ```yaml
  apiVersion: v1
  items:
  - apiVersion: stackland.yandex.cloud/v1alpha1
    kind: PolicyManagerConfig
    metadata:
      name: main
    spec:
      enabled: true
      settings:
        defaultPolicySet:
          engines:
            kyverno:
              presets:
              - baseline
              - restricted       # add the Restricted preset
   ...
  ```

{% endlist %}

### Creating test resources {#create-test-resources}

Deploy a project with resources you are going to audit for security policy compliance: an application with excessive permissions and a public bucket. Proceed as follows:

1. Create a project named `security-demo`. Do not set `spec.quotas` for it: you will those for an audit later. For more on creating a project, see [{#T}](../../operations/projects/create-project.md).

    ```yaml
    apiVersion: stackland.yandex.cloud/v1alpha1
    kind: Project
    metadata:
      name: security-demo
    spec:
      displayName: "Security Demo"
      description: "Sandbox for policy violation analysis"
    ```

    ```bash
    kubectl apply -f project.yaml
    ```

1. Create a namespace named `security-demo-app`.

    For information on how to manage namespaces, see [{#T}](../../operations/projects/manage-namespaces.md)

    ```yaml
    apiVersion: stackland.yandex.cloud/v1alpha1
    kind: ProjectNamespace
    metadata:
      namespace: project-security-demo
      name: security-demo-app
    spec:
      allowDeletion: true
    ```

    ```bash
    kubectl apply -f namespace.yaml
    ```

1. Deploy the `legacy-agent` test application. Its pod intentionally violates several policies:

    * Runs in privileged mode

    * Is run by the `root` user

    * Runs with extra capabilities

    * Mounts the node root

    ```yaml
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: legacy-agent
      namespace: security-demo-app
    spec:
      replicas: 1
      selector:
        matchLabels:
          app: legacy-agent
      template:
        metadata:
          labels:
            app: legacy-agent
        spec:
          containers:
            - name: agent
              image: nginx:1.27
              securityContext:
                privileged: true              # Baseline violation
                runAsUser: 0                  # Restricted violation
                capabilities:
                  add: ["NET_ADMIN", "SYS_ADMIN"]   # Baseline/Restricted violation
              volumeMounts:
                - name: host
                  mountPath: /host
          volumes:
            - name: host
              hostPath:                       # Baseline violation
                path: /
    ```

    ```bash
    kubectl apply -f legacy-agent.yaml
    ```

    The cluster warns you about problems as early as at this step: `kubectl` returns a list of violations even before you open the report:

    ```plaintext
    Warning: would violate PodSecurity "restricted:latest": privileged (container "agent" must not set securityContext.privileged=true), allowPrivilegeEscalation != false (container "agent" must set securityContext.allowPrivilegeEscalation=false), unrestricted capabilities (container "agent" must set securityContext.capabilities.drop=["ALL"]; container "agent" must not include "NET_ADMIN", "SYS_ADMIN" in securityContext.capabilities.add), restricted volume types (volume "host" uses restricted volume type "hostPath"), runAsNonRoot != true (pod or container "agent" must set securityContext.runAsNonRoot=true), runAsUser=0 (container "agent" must not set runAsUser=0), seccompProfile (pod or container "agent" must set securityContext.seccompProfile.type to "RuntimeDefault" or "Localhost")
    deployment.apps/legacy-agent created
    ```

    `Warning` means the pod was created anyway: violations are only registered but not blocked.

1. **Create a public bucket** named `public-reports`. For more on creating a bucket, see [{#T}](../../operations/storage/create-bucket.md).

    ```yaml
    apiVersion: storage.stackland.yandex.cloud/v1alpha1
    kind: Bucket
    metadata:
      name: public-reports
      namespace: security-demo-app
    spec:
      anonymousAccessFlags:
        read: true        # anonymous reading – potential leak
        list: true
    ```

    ```bash
    kubectl apply -f bucket.yaml
    ```

### Creating custom security policies {#create-custom-policies}

Platform PSS presets audit only pods. For your audit to cover other resources as well (in this example, they are public buckets and quotas), add two Kyverno policies of your own.

{% note tip %}

There are ready-made solutions for popular scenarios in the [Kyverno Policies](https://kyverno.io/policies/) library. Adapt them to your specific needs.

{% endnote %}

#### Bucket anonymous access block policy {#bucket-policy}

The policy tags buckets with anonymous access enabled:

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: audit-public-buckets
spec:
  validationFailureAction: Audit
  background: true
  rules:
    - name: bucket-anonymous-access
      match:
        any:
          - resources:
              kinds:
                - storage.stackland.yandex.cloud/v1alpha1/Bucket
      validate:
        message: "Bucket is open for anonymous access. Confirm that the data was published intentionally."
        pattern:
          spec:
            =(anonymousAccessFlags):
              =(read): "false"
              =(list): "false"
```

```bash
kubectl apply -f audit-public-buckets.yaml
```

When you create a policy, `kubectl` outputs this warning:

```plaintext
Warning: system:serviceaccount:stackland-policy-manager:kyverno-reports-controller requires permissions get,list,watch for resource storage.stackland.yandex.cloud/v1alpha1/Bucket
clusterpolicy.kyverno.io/audit-public-buckets created
```

The new policy will not work right away because Kyverno has no permissions for custom platform resources, e.g., `Bucket`; those need to be granted separately.

To expand the permissions use the standard Kyverno method of role aggregation. Create an additional `ClusterRole` with aggregation tags, and its rules will be automatically added to the roles of Kyverno controllers.

For more information, see this Kyverno guide: [Customize Permissions](https://kyverno.io/docs/installation/customization/).

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: kyverno:view-buckets
  labels:
    rbac.kyverno.io/aggregate-to-reports-controller: "true"
    rbac.kyverno.io/aggregate-to-background-controller: "true"
rules:
  - apiGroups: ["storage.stackland.yandex.cloud"]
    resources: ["buckets"]
    verbs: ["get", "list", "watch"]
```

```bash
kubectl apply -f kyverno-view-buckets.yaml
```

#### Mandatory project quota policy {#project-quota-policy}

In {{ stackland-name }}, quotas are set at the project level in the `spec.quotas` field of the `Project` resource (see [Creating a project](../../operations/projects/create-project.md)). Write a policy to tag projects with any quotas set. The policy will inspect the `Project` object and trigger if the `spec.quotas` field is empty or missing:

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: require-project-quota
spec:
  background: true
  validationFailureAction: Audit
  rules:
    - name: check-project-quota
      match:
        any:
          - resources:
              kinds:
                - stackland.yandex.cloud/v1alpha1/Project
      validate:
        message: "Set project quotas in spec.quotas."
        deny:
          conditions:
            all:
              - key: "{{ request.object.spec.quotas || `{}` | length(@) }}"
                operator: Equals
                value: 0
```

```bash
kubectl apply -f require-project-quota.yaml
```

`Project` is a custom {{ stackland-name }} resource; therefore, same as with the buckets, Kyverno has to issue permissions to read it. Otherwise, you will be warned about lack of permissions when creating a policy:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: kyverno:view-projects
  labels:
    rbac.kyverno.io/aggregate-to-reports-controller: "true"
    rbac.kyverno.io/aggregate-to-background-controller: "true"
rules:
  - apiGroups: ["stackland.yandex.cloud"]
    resources: ["projects"]
    verbs: ["get", "list", "watch"]
```

```bash
kubectl apply -f kyverno-view-projects.yaml
```

## Project audit {#project-audit}

Now it is time to locate policy violations and pass decisions on them. The audit results are published:

* In the management console: **Security policies** → **Reports** or **System → Events**.

* Via `kubectl` as `PolicyReport` resources.

Project summary list:

```bash
kubectl get policyreport -n security-demo-app
```

```plaintext
NAME                                   KIND         NAME                           PASS   FAIL   WARN   ERROR   SKIP   AGE
4b234805-be91-4b27-a2eb-155ac9ff7d65   Deployment   legacy-agent                   20     0      0      0       0      16m
db997982-fe19-497e-9f5f-f8db709a1543   Pod          legacy-agent-656475ffb-rz9wt   20     0      0      0       0      2m
e84aa4fd-fd2d-43d4-9a77-61c4aa315553   Bucket       public-reports                0      1      0      0       0      17m

```

The `KIND` and `NAME` columns are for type and resource, `PASS` gives the number of audits, `FAIL`, the number of violations. To figure out what is wrong, look up the report details:

```bash
kubectl describe policyreport -n security-demo-app
```

Each record has the following fields:

* `Category`: PSS level of the audit (Baseline or Restricted).

* `Message`: Description of the policy or audit it performs. This is the key fixing prompt allowing you to see what was expected and what is still missing.

* `Policy`: Policy name.

* `Result`: Audit result: `pass` for passed, `fail` for a policy violation.

* `Rule`: Specific rule inside the policy.

### Violation 1. Excessive container permissions {#violation-privileges}

This is the zone of responsibility of platform PSS presets. The `describe` output for the `legacy-agent` pod gives you several failed audits at once (not all are shown below):

```plaintext
  Policy:   stackland-disallow-privileged-containers
  Rule:     autogen-privileged-containers
  Result:   fail
  Message:  validation error: Privileged mode is disallowed. The fields spec.containers[*].securityContext.privileged ... must be unset or set to `false`.

  Policy:   stackland-disallow-capabilities
  Rule:     autogen-adding-capabilities
  Result:   fail
  Message:  Any capabilities added beyond the allowed list (AUDIT_WRITE, CHOWN, ...) are disallowed.

  Policy:   stackland-disallow-host-path
  Rule:     autogen-host-path
  Result:   fail
  Message:  validation error: HostPath volumes are forbidden. The field spec.volumes[*].hostPath must be unset.

  Policy:   stackland-require-run-as-nonroot
  Rule:     autogen-run-as-non-root
  Result:   fail
  Message:  validation error: Running as root is not allowed. Either the field spec.securityContext.runAsNonRoot must be set to `true` ...
```

The pod violates several policies:

* Privileged mode: `stackland-disallow-privileged-containers`.

* Run as `root`: `stackland-require-run-as-nonroot`, `stackland-require-run-as-non-root-user`.

* Excessive capabilities `NET_ADMIN` and `SYS_ADMIN`: `stackland-disallow-capabilities`.

* Node root mounting via `hostPath`: `stackland-disallow-host-path`.

**Decision**

Most such violations are excessive privileges you applications does not need. You remove those by editing the manifest.

Each report entry is uniquely displayed in the manifest field. Map violations versus edits:

#|
|| **Report message** | **What to change in the manifest** ||
|| Any capabilities added beyond the allowed list are disallowed | Remove `NET_ADMIN`, `SYS_ADMIN` from `capabilities.add` ||
|| Any capabilities added other than NET_BIND_SERVICE are disallowed | Leave only `NET_BIND_SERVICE` or remove all capabilities ||
|| Containers must drop ALL capabilities | `capabilities.drop: ["ALL"]` ||
|| HostPath volumes are forbidden | Replace `hostPath` with `emptyDir`, PVC, or `configMap` ||
|| Only allowed volume types may be used | Use only allowed types: `configMap`, `csi`, `downwardAPI`, `emptyDir`, `ephemeral`, `persistentVolumeClaim`, `projected`, `secret` ||
|| Privilege escalation is disallowed | `allowPrivilegeEscalation: false` ||
|| Privileged mode is disallowed | Remove `privileged: true` or explicitly set `privileged: false` ||
|| Running as root is not allowed (runAsUser) | `runAsUser > 0` (unprivileged UID, e.g., `101`) ||
|| Running as root is not allowed (runAsNonRoot) | `runAsNonRoot: true` ||
|| Use of custom Seccomp profiles is disallowed | `seccompProfile.type: RuntimeDefault` ||
|#

Assemble a correct `securityContext`. Since running as `root` is not allowed, use an unprivileged nginx image which can operate without the superuser permissions, and replace `hostPath` with `emptyDir`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: legacy-agent
  namespace: security-demo-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: legacy-agent
  template:
    metadata:
      labels:
        app: legacy-agent
    spec:
      securityContext:
        runAsNonRoot: true                    # running as root not allowed
        runAsUser: 101                        # unprivileged user (nginx)
        seccompProfile:
          type: RuntimeDefault                # seccomp profile by default
      containers:
        - name: agent
          image: nginxinc/nginx-unprivileged:1.27   # image not requiring root
          ports:
            - containerPort: 8080
          securityContext:
            privileged: false                 # privileged mode not allowed
            allowPrivilegeEscalation: false   # privilege escalation not allowed
            capabilities:
              drop: ["ALL"]                   # resetting all capabilities
            runAsNonRoot: true                # root not allowed at container level
            runAsUser: 101                    # Unprivileged UID
          volumeMounts:
            - name: data
              mountPath: /data
      volumes:
        - name: data
          emptyDir: {}                        # temporary storage instead of hostPath
```

Apply the fixed manifest:

```bash
kubectl apply -f legacy-agent.yaml
```

Swapping the image for an unprivileged one and abandoning `hostPath` are typical nuances when migrating to Restricted: many official images are operate as `root` by default, and `hostPath` gives access to the node's file system. If your application truly needs a privilege or `hostPath` and they cannot be removed, you can deactivate the violation with the help of `ClusterPolicyMute`.

**Violation deactivation (mute)**

Let's assume your application needs access to the node directory via `hostPath`. In this case, instead of fixing the violation you should deactivate it for a specific policy via `ClusterPolicyMute`, stating the reason, timeframe, and assignee.

Read [{#T}](../../operations/policy-manager/apply-mute.md) to learn how to do it via the management console.

```yaml
apiVersion: policyreporter.kyverno.io/v1alpha1
kind: ClusterPolicyMute
metadata:
  name: mute-kyverno-stackland-disallow-host-path-legacy-agent
  labels:
    policy.stackland.io/engine: kyverno
    policy.stackland.io/policy: stackland-disallow-host-path
spec:
  engine: kyverno
  policyName: stackland-disallow-host-path
  resource:
    kind: Deployment
    name: legacy-agent
    namespace: security-demo-app
  reason: "Legacy agent needs temporary access to the node directory. Migration to sidecar is planned by Q3.
  expiresAt: "2026-09-01T00:00:00Z"
  createdBy: "admin@stackland"
```

```bash
kubectl apply -f clusterpolicymute.yaml
```

`ClusterPolicyMute` is a notification layer object (Policy Reporter), not the actual Kyverno audit engine object; therefore, it **does not change the report**. In `kubectl get policyreport`, the `stackland-disallow-host-path` violation will keep its `fail` status, and the `FAIL` counter will not decrease because this is normal operation. `ClusterPolicyMute` turns off the notifications and events related to this violation. In addition, the violation disappears from the list of active violations in **Security policies**. The purpose of the mute is to remove the noise related to the exclusion you chose to accept, not to "fix" the report.

{% note warning %}

`ClusterPolicyMute` mutes give **no protection** against blocking. If the policy switches to Enforce mode, it will block the creation of the resource even if it has an active mute.

{% endnote %}

{% note tip %}

For legitimate exclusions, when switching to Enforce you should add exclusions **inside the actual policies** via `preconditions` with `AnyNotIn`. For more information, see [this Kyverno guide](https://www.postgresql.org/docs/current/logicaldecoding.html).

{% endnote %}

You know you have an active mute if a mute resource was created and new notifications are no longer coming in.

```bash
kubectl get clusterpolicymute
mute-kyverno-stackland-disallow-host-path-legacy-agent   1m
```

As soon as it expires (`expiresAt`), the mute will cease to operate and notifications will resume. This is a safeguard against "perpetual" exclusions.

{% note tip %}

If there is a violation, we recommend that the resource that caused it should be **fixed** at all times. A mute is justified only if the requirement enforced by the policy is incompatible with the application, and if the mute decision has an owner, reason, and, preferably, timeframe.

{% endnote %}

### Violation 2. Public buckets {#violation-public-buckets}

To ascertain a violation, get the list of reports in the target namespace. Do it by running this command:

```bash
kubectl get policyreport -n security-demo-app | grep Bucket
e84aa4fd-fd2d-43d4-9a77-61c4aa315553   Bucket       public-reports                0      1      0      0       0      19m
```

Next, get into the details of the report to find a policy trigger event:

```bash
kubectl describe policyreport e84aa4fd-fd2d-43d4-9a77-61c4aa315553 -n security-demo-app
...
Policy:   audit-public-buckets
  Rule:     bucket-anonymous-access
  Result:   fail
  Message:  Bucket is open for anonymous access. Confirm that the data was published intentionally.
...
```

**Decision**

If you do not need a public bucket, correct the platform-side bucket configuration: remove the `anonymousAccessFlags` block from the bucket resource or edit the configuration via the management console.

```yaml
apiVersion: storage.stackland.yandex.cloud/v1alpha1
kind: Bucket
metadata:
  name: public-reports
  namespace: security-demo-app
spec: {}
```

```bash
kubectl apply -f bucket.yaml
```

After the next scan, the bucket report will be `PASS 1 / FAIL 0`. However, if the bucked was published intentionally (e.g., it contains the static files of your website), you can create a `ClusterPolicyMute` as in the example above.

### Violation 3. No project quotas {#violation-no-quota}

You created your `security-demo` projects without quotas: the project's resources are not restricted by anything. The custom `require-project-quota` policy must record this fact.

{% note warning %}

`Project` is a cluster-level resource; therefore, its report is not in the project's `PolicyReport` but in the `ClusterPolicyReport` resource. The `kubectl get policyreport -n ...` command will not show it.

{% endnote %}

```bash
kubectl get clusterpolicyreport
NAME                                   KIND      NAME                PASS   FAIL   WARN   ERROR   SKIP   AGE
1f48c5b6-f845-4519-804c-830dddc61188   Project   security-demo   0            1      0       0      5m
```

To view report details, use this command:

```bash
kubectl describe clusterpolicyreport
...
  Policy:   require-project-quota
  Rule:     check-project-quota
  Result:   fail
  Message:  Set project quotas in spec.quotas.
...
```

**Decision**

Correct the platform-side configuration: set project quotas in the `spec.quotas` field.

```yaml
apiVersion: stackland.yandex.cloud/v1alpha1
kind: Project
metadata:
  name: security-demo
spec:
  displayName: "Security Demo"
  description: "Sandbox for policy violation analysis"
  quotas:
    requests.cpu: "4"
    requests.memory: "8Gi"
    limits.cpu: "8"
    limits.memory: "16Gi"
    requests.storage: "100Gi"
```

```bash
kubectl apply -f project.yaml
```

### Re-audit {#re-audit}

After the measures that were taken, check the result. First, the reports on project resources:

```bash
kubectl get policyreport -n security-demo-app
```

```plaintext
NAME                                   KIND         NAME                           PASS   FAIL   WARN   ERROR   SKIP   AGE
4b234805-be91-4b27-a2eb-155ac9ff7d65   Deployment   legacy-agent                   20     0      0      0       0      25m
db997982-fe19-497e-9f5f-f8db709a1543   Pod          legacy-agent-656475ffb-rz9wt   20     0      0      0       0      10m
e84aa4fd-fd2d-43d4-9a77-61c4aa315553   Bucket       public-reports                1      0      0      0       0      25m
```

Separately, the project report (cluster resource):

```bash
kubectl get clusterpolicyreport
```

```plaintext
NAME                                   KIND      NAME                PASS   FAIL   WARN   ERROR   SKIP   AGE
9773e15d-d1f9-47d6-91a6-ac65b736935e   Project   security-demo       1      0      0      0       0      28m
```

What we see:

* `public-reports` bucket: `FAIL 0`, public access is closed by the configuration fix.

* `security-demo` project: `FAIL 0`, quotas are set in `spec.quotas`.

* `legacy-agent`: `FAIL 0`, all violations are fixed in the Deployment manifest.

## Summary {#summary}

You have implemented security policies in {{ stackland-name }}. Key takeaways:

* By default, all policies are run in Audit mode, which only records the violations. You can switch to the active protection mode (Enforce) only after you fix all the problems you find.

* The platform provides two ready-made presets: Baseline for minimal restrictions against known threats and Restricted for strict requirements, including prohibition to run as `root` and resetting of all privileges.

* To audit resources not covered by the standard presets, you need to make custom Kyverno policies. When auditing custom resources, {{ stackland-name }} will have to issue additional read permissions to Kyverno.

* The results of your audits are available from the management console and via `kubectl` as `PolicyReport` resources for namespaces and as `ClusterPolicyReport` resources for cluster resources. These provide detailed descriptions of the failures.

* When detecting a violation, you should either fix the resource configuration or temporarily deactivate (mute) the violation via `ClusterPolicyMute`. The mute will conceal the violation but will not remove the block in Enforce mode.
