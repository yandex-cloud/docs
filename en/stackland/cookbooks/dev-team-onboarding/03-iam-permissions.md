---
alternate:
  - href: en/stackland/cookbooks/dev-team-onboarding/03-iam-permissions.md
    type: text/markdown
    title: Markdown version
---
# Setting up permissions in IAM

This recipe will help you set up access permissions for your development team in the `team-alpha` project. You will learn how to create local users and groups and assign permissions to them.

For how to create the `team-alpha` project, see the [Preparing a project and team namespaces](02-project-and-namespaces.md) recipe.

In this recipe, you will:

* Create three local users: `alice`, `bob`, and `andy`.

* Create the `developers-team-alpha` and `project-admins-team-alpha` groups and add users to them.

* Create service accounts: `ci-runner` for CI/CD and `sa-s3-access` for the developer's access to the S3 API.

* Assign the necessary permissions to users, groups, and the service account.

Before you proceed to create your resources, here is a brief reminder about the access subjects and possible permission assignment levels.

## Access subjects {#access-subjects}

In {{ stackland-name }} IAM, roles can be assigned to the following subject types:

#|
|| **Type** | **Description** | **Example** ||
||
`User`
|
Local user {{ iam-short-name }}
|
`alice@stackland`

`andy@stackland`

`bob@stackland`
||
||
`Group`
|
User group
|
`developers-team-alpha`

`project-admins-team-alpha`
||
||
`ServiceAccount`
|
Automation service account
|
`ci-runner`

`sa-s3-access`
||
|| `FederatedUser` | User from external IdP (SAML) | `sso:alice` (none in this recipe) ||
|#

## Binding scheme for users and groups {#bindings-scheme}

The table below presents the types and scopes of bindings used to assign proper permissions to each user.

#|
|| **User** | **Role in team** | **Binding type** | **Area** | **Role in system** ||
|| `andy@stackland` | Cluster administrator | `ClusterAccessBinding` ({{ iam-short-name }}) | Cluster | `admin` ||
|| `andy@stackland` | Cluster administrator | `ClusterRoleBinding` (RBAC) | Cluster | `stackland:admin` ||
|| `alice@stackland` | Project administrator | `ProjectAccessBinding` ({{ iam-short-name }}) | `project-team-alpha` (project) | `admin` ||
|| `alice@stackland` | Project administrator | `ProjectRoleBinding` (RBAC) | `project-team-alpha` (project) | `stackland:admin` ||
|| `bob@stackland` | Developer | `ProjectRoleBinding` (RBAC) | `project-team-alpha` (project) | `stackland:project-member` ||
|| `bob@stackland` | Developer | `RoleBinding` (RBAC) | `team-alpha-dev` (namespace) | `stackland:editor` ||
|| `ci-runner` | Service account for CI/CD | `RoleBinding` (RBAC) | `team-alpha-dev` (namespace) | `stackland:editor` ||
|| `sa-s3-access` | Service account for access to S3 API | `AccessBinding` ({{ iam-short-name }}) | `team-alpha-dev` (namespace) | `storage.editor` ||
|#

* User `andy`, as a cluster administrator, has full permissions for the whole cluster.

* User `alice`, as a project administrator, gets the `stackland:admin` role via `ProjectRoleBinding`. This role gives full control over all the project resources, including the permission to set up IAM bindings (`AccessBinding`) for other roles. The project-level `admin` IAM role allows it to interact with the S3 API, manage data and platform services, such as {{ speechsense-full-name }} and {{ ai-studio-full-name }}, inside S3.

* User `bob`, as a developer, gets the `stackland:editor` role via `RoleBinding` only in its own namespace `team-alpha-dev` for deployment and workload management. For the user to see the project and its namespaces in the management console, the `stackland:project-member` role is additionally issued.

* The `ci-runner` service account gets the `stackland:editor` role in the `team-alpha-dev` namespace to be able to deploy the application from CI/CD.

* The `sa-s3-access` service account gets the `storage.editor` role via `AccessBinding` in the `team-alpha-dev` namespace for the developer to be able to get the static access key (`APIKey`) for this service account to access buckets in its namespace (`team-alpha-dev`) using the S3 API.

## Creating users and groups {#create-users-and-groups}

{% note warning %}

Local users and groups are created via the management console. You can use the CLI to assign a role to an existing user or group.

{% endnote %}

### Step 1. Create users {#create-users}

1. In the management console, navigate to **Users and groups**.

1. On the **Users** tab, click **Create user**.

1. Enter a user name: `alice`. The `@stackland` suffix gets added automatically.

1. Specify the full name.

1. Set a temporary password or leave the automatically generated one.

1. Click **Create**.

{% note info %}

On first login, the user will need to change their temporary password.

{% endnote %}

Repeat the steps for users `bob` and `andy`.

### Step 2: Create the `developers-team-alpha` group {#create-group}

1. In the management console, navigate to **Users and groups**.

1. On the **Groups** tab, click **Create group**.

1. Enter a group name: `developers-team-alpha`.

1. Optionally, add a description.

1. Click **Create**.

Repeat the steps for the `project-admins-team-alpha` group.

### Step 3: Add users to the group {#add-users-to-group}

{% note warning %}

You can only manage group membership via the management console.

{% endnote %}

Add users to groups according to their roles: `alice` to `project-admins-team-alpha`, `bob` to `developers-team-alpha`:

1. In the management console, navigate to **Users and groups**.

1. On the **Groups** tab, select the group you need.

1. Go to the **Group members** tab.

1. Click **Add member**.

1. Select the user.

1. Click **Add**.

## Assigning permissions {#assign-permissions}

Now assign user permissions according to the model you designed. All bindings will be created via the CLI with the help of YAML manifests.

{% note tip %}

You can also grant the cluster administrator permissions. To do that, add a user to the preconfigured `stackland-cluster-admins` group.

{% endnote %}

### Assigning cluster administrator permissions (`andy`) {#cluster-admin-permissions}

**Step 1. Cluster-level RBAC role `stackland:admin`**

Create a file named `andy-cluster-admin-rbac.yaml`:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: andy-cluster-admin-rbac
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: stackland:admin
subjects:
- kind: User
  name: andy@stackland
```

Apply the manifest:

```bash
kubectl apply -f andy-cluster-admin-rbac.yaml
```

**Step 2. Cluster-level IAM role `admin`**

Create a file named `andy-cluster-admin-iam.yaml`:

```yaml
apiVersion: iam.stackland.yandex.cloud/v1alpha1
kind: ClusterAccessBinding
metadata:
  name: andy-cluster-admin-iam
spec:
  roleID: admin
  subject:
    kind: User
    name: andy@stackland
```

Apply the manifest:

```bash
kubectl apply -f andy-cluster-admin-iam.yaml
```

### Assigning project administrator permissions (`alice`) {#project-admin-permissions}

**Step 1. Project-level RBAC role `stackland:admin` for the `project-admins-team-alpha` group**

Create a file named `alice-project-admin-rbac.yaml`:

```yaml
apiVersion: stackland.yandex.cloud/v1alpha1
kind: ProjectRoleBinding
metadata:
  name: stackland-projects-alice-admin
  namespace: project-team-alpha
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: stackland:admin
subjects:
- kind: Group
  name: project-admins-team-alpha
```

Apply the manifest:

```bash
kubectl apply -f alice-project-admin-rbac.yaml
```

**Step 2. Project-level IAM role `admin` for the `project-admins-team-alpha` group**

Create a file named `alice-project-admin-iam.yaml`:

```yaml
apiVersion: iam.stackland.yandex.cloud/v1alpha1
kind: ProjectAccessBinding
metadata:
  name: alice-project-admin-iam
  namespace: project-team-alpha
spec:
  roleID: admin
  subject:
    kind: Group
    name: project-admins-team-alpha
```

Apply the manifest:

```bash
kubectl apply -f alice-project-admin-iam.yaml
```

### Assigning permissions to developer `bob` (`developers-team-alpha` group) {#developer-permissions}

**Step 1. Project-level RBAC role `stackland:project-member`**

Create a file named `developers-project-member.yaml`:

```yaml
apiVersion: stackland.yandex.cloud/v1alpha1
kind: ProjectRoleBinding
metadata:
  name: stackland-projects-developers-member
  namespace: project-team-alpha
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: stackland:project-member
subjects:
- kind: Group
  name: developers-team-alpha
```

Apply the manifest:

```bash
kubectl apply -f developers-project-member.yaml
```

**Step 2. RBAC role `stackland:editor` in the `team-alpha-dev` namespace**

{% note info %}

Together with the project member role (`stackland:project-member`), this role will allow the user to view workloads in the `team-alpha-dev` namespace through the management console.

{% endnote %}

Create a file named `developers-dev-editor.yaml`:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: developers-dev-editor
  namespace: team-alpha-dev
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: stackland:editor
subjects:
- kind: Group
  name: developers-team-alpha
```

Apply the manifest:

```bash
kubectl apply -f developers-dev-editor.yaml
```

### Assigning permissions to the `ci-runner` service account {#ci-runner-permissions}

**Step 1. Create Kubernetes ServiceAccount**

Create a file named `ci-runner-sa.yaml`:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: ci-runner
  namespace: team-alpha-dev
```

Apply the manifest:

```bash
kubectl apply -f ci-runner-sa.yaml
```

**Step 2. Assign an RBAC role to the service account**

Create a file named `ci-runner-rbac.yaml`:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: ci-runner-editor
  namespace: team-alpha-dev
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: stackland:editor
subjects:
- kind: ServiceAccount
  name: ci-runner
  namespace: team-alpha-dev
```

Apply the manifest:

```bash
kubectl apply -f ci-runner-rbac.yaml
```

**Step 3. Get a token for CI/CD**

Create a `kubernetes.io/service-account-token` type secret. First create a file named `ci-runner-token.yaml`:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: ci-runner-token
  namespace: team-alpha-dev
  annotations:
    kubernetes.io/service-account.name: ci-runner
type: kubernetes.io/service-account-token
```

Apply the manifest:

```bash
kubectl apply -f ci-runner-token.yaml
```

Get a token:

```bash
kubectl get secret ci-runner-token -n team-alpha-dev -o jsonpath='{.data.token}' | base64 -d
```

You can use this token in CI/CD for authentication in Kubernetes API.

### Assigning permissions to the `sa-s3-access` service account {#s3-access-permissions}

For access to the S3 API, the developer needs a **service account** with the `storage.editor` IAM role and its **access keys** (Access Key ID and Secret Access Key).

**Step 1. Create a service account**.

Create a file named `sa-s3-access.yaml`:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: sa-s3-access
  namespace: team-alpha-dev
```

Apply the manifest:

```bash
kubectl apply -f sa-s3-access.yaml
```

**Step 2. Assign the `storage.editor` IAM role**

For access to S3 via the S3 API to read and write objects, assign the `storage.editor` role to the service account: First create a file named `sa-s3-access-binding.yaml`:

```yaml
apiVersion: iam.stackland.yandex.cloud/v1alpha1
kind: AccessBinding
metadata:
  name: sa-s3-access-binding
  namespace: team-alpha-dev
spec:
  roleID: storage.editor
  subject:
    kind: ServiceAccount
    name: sa-s3-access
    namespace: team-alpha-dev
```

Apply the manifest:

```bash
kubectl apply -f sa-s3-access-binding.yaml
```

**Step 3. Create access keys for the service account**

Create a static access key (`AccessKey`) for work with S3. First create a file named `sa-s3-access-key.yaml`:

```yaml
apiVersion: iam.stackland.yandex.cloud/v1alpha1
kind: AccessKey
metadata:
  name: sa-s3-access-key
  namespace: team-alpha-dev
spec:
  serviceAccountRef: sa-s3-access
  description: "Access key for S3 storage"
```

Apply the manifest:

```bash
kubectl apply -f sa-s3-access-key.yaml
```

**Step 4. Get access keys**

Use this command to get the name of the new secret:

```bash
kubectl get accesskeys sa-s3-access-key -n team-alpha-dev -o yaml | grep secretName
```

```plaintext
secretName: stackland-accesskey-sa-s3-access-key
```

Extract Access Key ID and Secret Access Key from the new secret:

```bash
export AWS_ACCESS_KEY_ID=$(kubectl get secret stackland-accesskey-sa-s3-access-key -n team-alpha-dev -o jsonpath='{.data.access-key-id}' | base64 -d)
export AWS_SECRET_ACCESS_KEY=$(kubectl get secret stackland-accesskey-sa-s3-access-key -n team-alpha-dev -o jsonpath='{.data.access-key-secret}' | base64 -d)
```

Output the keys:

```bash
echo "Access Key ID: $AWS_ACCESS_KEY_ID"; \
echo "Secret Access Key: $AWS_SECRET_ACCESS_KEY"
```

**Step 5. Create a test S3 bucket**

Use the S3 bucket to test access. First create a file named `bucket.yaml`:

```yaml
apiVersion: storage.stackland.yandex.cloud/v1alpha1
kind: Bucket
metadata:
  name: bucket-private
  namespace: team-alpha-dev
spec:
  anonymousAccessFlags:
    configRead: true
    list: true
    read: true
```

Apply the manifest:

```bash
kubectl apply -f bucket.yaml
```

**Step 6. Check access to S3**

To check your connection to {{ objstorage-name }}, get the list of files in the bucket after you upload a test file there. Do it by running these commands:

```bash
# Getting the cluster domain name
export CLUSTER_DOMAIN=$(kubectl get platformenvironments main -o jsonpath='{.status.clusterDomain}')
```

```bash
# Uploading files to the bucket 
aws --endpoint-url=https://storage.sys.$CLUSTER_DOMAIN s3 cp bucket.yaml s3://bucket-private --no-verify-ssl
```

```bash
# Getting a list of files in the bucket
aws --endpoint-url=https://storage.sys.$CLUSTER_DOMAIN s3 ls s3://bucket-private --no-verify-ssl
```

## Summary {#summary}

You have successfully set up access permissions for your development team in the `team-alpha` project. Key takeaways:

* You can create local users and groups and manage group memberships only via the management console.

* RBAC bindings and IAM bindings have to be configured separately.

* For developers to be able to work with an object storage via an S3 compatible interface, they need an access key of a service account with the necessary IAM role explicitly assigned to it.
