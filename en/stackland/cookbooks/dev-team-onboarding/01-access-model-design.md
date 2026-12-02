---
alternate:
  - href: en/stackland/cookbooks/dev-team-onboarding/01-access-model-design.md
    type: text/markdown
    title: Markdown version
---
# Designing an access model

In this recipe, you will learn about IAM in {{ stackland-name }}, how it integrates with Kubernetes RBAC, and build an access matrix for your development team.

{% note info %}

You will implement this access model in the next recipes.

{% endnote %}

## Authorization in {{ stackland-name }} {#authorization}

{{ stackland-name }} handles authorization of user actions using a combination of two systems: Kubernetes RBAC and IAM AccessBinding.

* Kubernetes RBAC authorizes operations on Kubernetes resources.

* IAM AccessBinding manages users, groups, and API requests to services such as S3, {{ speechsense-name }}, {{ datalens-name }}, etc.

### Kubernetes RBAC {#rbac}

Kubernetes RBAC authorizes operations on all Kubernetes resources, including both native and custom resources (CRs) used to control {{ stackland-name }} services. You can grant permissions using standard roles (`Role`, `RoleBinding`, `ClusterRole`, and `ClusterRoleBinding`) as well as {{ stackland-name }}’s own resources for project-level access management: `ProjectRole` and `ProjectRoleBinding`.

#### When to use Kubernetes RBAC {#when-to-use-rbac}

Kubernetes RBAC is your primary tool for infrastructure and configuration management. Use it to configure access to the following resources:

* Native Kubernetes resources: `Pod`, `Deployment`, `Service`, `Ingress`, `Secret`, `ConfigMap`, `PersistentVolumeClaim`, etc.

* Resources of managed (platform) services. Use RBAC to create, modify, and delete managed services and their resources, such as:

    * `PostgreSQLCluster`, `ClickHouseCluster`, `KafkaCluster`.

    * `KafkaTopic`, `KafkaUser`.

    {% note info %}

    Access to the data plane, such as database connections and read/write operations, is managed by the respective service engine.

    {% endnote %}

* `Bucket` CR for {{ objstorage-name }}. Managing the bucket itself, including creation, deletion, and CORS configuration.

    {% note info %}

    IAM controls access to objects inside the bucket. For details, see [IAM AccessBinding](#access-binding).

    {% endnote %}

* IAM CRs. These are the resources you use to manage platform access:

    * `ApiKey`, `AccessKey`, `OAuthClient`, and `SAMLFederation`.

    * `AccessBinding`, `ClusterAccessBinding`, i.e., to set up IAM configuration, you use resources controlled by Kubernetes RBAC.

#### Kubernetes RBAC resources and roles {#rbac-resources}

#|
|| **Resource** | **Level** | **Scope** ||
|| `ClusterRoleBinding` | Cluster-wide | Resources across all cluster namespaces ||
|| `ProjectRoleBinding` | Project | Resources across all project namespaces ||
|| `RoleBinding` | Namespace | Resources within the specified namespace ||
|#

#### {{ stackland-name }} primitive roles {#primitive-roles}

{{ stackland-name }} provides primitive roles you can assign to users and groups via `RoleBinding` or `ClusterRoleBinding`, depending on the required access scope.

* `stackland:admin`: Grants full permissions for all resources (`'*'`) across all API groups.

* `stackland:editor`: Grants the same permissions as `stackland:admin`, excluding IAM objects and projects.

    {% note warning %}

    Unlike `admin`, this role does not allow you to manage IAM objects such as `AccessBinding`, `ClusterAccessBinding`, `OAuthClient`, etc. This means you cannot use this role to configure access permissions for other users. It also does not grant you permission to create projects or manage namespaces.

    {% endnote %}

* `stackland:viewer`: Grants read-only access (`get`, `list`, and `watch`) to core resources such as pods, deployments, configurations, managed service resources, and certificates.

* `stackland:auditor`: Grants all `stackland:viewer` permissions plus wider view access to secret metadata, network and security policies, certificates, and RBAC objects (roles and bindings).

Example. Assigning editor permissions to a user within the `team-alpha-dev` namespace:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: developer-edit
  namespace: team-alpha-dev
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: stackland:editor # Using a predefined Stackland role
subjects:
- kind: User
  name: alice@stackland  # Subject from IAM
```

### IAM AccessBinding {#access-binding}

IAM AccessBinding is an {{ iam-name }} mechanism. It assigns permissions to subjects at various levels, such as the cluster, project, namespace, etc.

#### When to use IAM AccessBinding {#when-to-use-access-binding}

Use this mechanism to handle the following tasks:

* **User and group management**: Creating and managing local users and groups.

    {% note alert %}

    Currently, you can only manage users and groups from the management console.

    {% endnote %}

* **{{ objstorage-name }} (S3) data-plane operations**: Reading, writing, and deleting objects inside a bucket via the S3 API. You grant these permissions using `storage.*` roles.

* **Access to platform services**: Authorizing all actions within {{ speechsense-name }} and Yandex AI Studio on-premises.

#### IAM AccessBinding resources and roles {#access-binding-resources}

#|
|| **Resource** | **Level** | **Scope** ||
|| `ClusterAccessBinding` | Cluster-wide | All cluster projects and resources ||
|| `ProjectAccessBinding` | Project | All projects and project resources ||
|| `AccessBinding` | Namespace | Only the specified namespace ||
|#

#### IAM roles {#iam-roles}

Primitive roles:

* `admin`: Administrator. Includes all `editor` permissions plus user and group management via the console.

* `editor`: Editor. Creates and modifies resources.

* `viewer`: Viewer. Read-only access.

Specialized roles:

* `storage.admin`: Full management access to bucket objects via the S3 API.

* `storage.editor`: Reading and writing bucket objects via the S3 API.

* `datalens.admin`: Full access to {{ datalens-name }}, including management of users, collections, workbooks, and data sources.

* `datalens.creator`: Permission to create and modify objects (dashboards, charts, datasets, and connections).

More specialized roles are available for other components.

Example. Assigning a role to read and write objects in S3 buckets within a specific project:

```yaml
apiVersion: iam.stackland.yandex.cloud/v1alpha1
kind: ProjectAccessBinding
metadata:
  name: bob-storage-editor
  namespace: team-alpha
spec:
  roleID: storage.editor # IAM role for data-plane access
  subject:
    kind: User
    name: bob@stackland
```

#### IAM limitations {#iam-limitations}

* You cannot create custom roles. Only predefined roles, such as `admin`, `editor`, or `storage.editor`, are available.

* You can only create users and groups via the management console.

* Only SAML federations are supported.

## Subject types {#subject-types}

Both Kubernetes RBAC and IAM AccessBinding support the following subject types in role bindings:

#|
|| **Type** | **Description** ||
|| `User` | Local user {{ iam-short-name }} ||
|| `Group` | {{ iam-short-name }} user group ||
|| `ServiceAccount` | Kubernetes® service account ||
|| `FederatedUser` | External IdP user ||
|#

## Resource hierarchy {#resource-hierarchy}

Permissions are inherited top-down across a three-level model:

#|
|| **Level** | **RBAC resource** | **{{ iam-short-name }} resource** ||
|| Cluster | `ClusterRoleBinding` | `ClusterAccessBinding` ||
|| Project | `ProjectRoleBinding` | `ProjectAccessBinding` ||
|| Namespace | `RoleBinding` | `AccessBinding` ||
|#

## Use cases {#use-cases}

This table shows which method to choose for your specific task:

#|
|| **Task** | **Authorization method** | **Configuration resource** ||
|| Deploying applications, managing pods | Kubernetes® RBAC | `RoleBinding`, `ProjectRoleBinding`, `ClusterRoleBinding` ||
|| Creating a PostgreSQL cluster | Kubernetes® RBAC | `RoleBinding`, `ProjectRoleBinding`, `ClusterRoleBinding` ||
|| Creating an S3 bucket | Kubernetes® RBAC | `RoleBinding`, `ProjectRoleBinding`, `ClusterRoleBinding` ||
|| Reading or writing objects inside a bucket | {{ iam-short-name }} AccessBinding | `RoleBinding`, `ProjectRoleBinding`, `ClusterRoleBinding` ||
|| Granting permissions to create buckets | Kubernetes® RBAC | `RoleBinding`, `ProjectRoleBinding`, `ClusterRoleBinding` ||
|| Creating a new user via the console | {{ iam-short-name }} AccessBinding | `ClusterAccessBinding` ||
|| Managing projects (creating or deleting them) | Kubernetes® RBAC | `ClusterRoleBinding` ||
|#

## Team access model {#team-access-model}

A typical team consists of a cluster administrator, a project administrator, and a developer.

* **Cluster administrator**

    Holds maximum permissions across the entire cluster. This role manages projects, users, and groups, assigns any role at any level, and works with all Kubernetes resources in the cluster.

* **Project administrator**

    Manages resources within a single project: creates managed databases and S3 buckets, and assigns IAM roles to other users inside that project. This role grants full access to all project namespaces, but its scope is restricted to a single project, not the whole cluster.

* **Developer**

    Holds the minimum required permissions. Using IAM (the `stackland:project-member` role), they can view the list of available projects and platform services. Via RBAC (the `edit` role in a specific namespace), they can deploy applications, view logs, and read or modify secrets within their own namespace. This role cannot manage project configurations or the platform.

### Access matrix {#access-matrix}

#|
|| **Action** | **Cluster administrator** | **Project administrator** | **Developer** ||
||
RBAC role
|
`stackland:admin` (`ClusterRoleBinding`)
|
`stackland:admin` (`ProjectRoleBinding`)
|
`stackland:project-member` (`ProjectRoleBinding`)

`stackland:editor` (`RoleBinding` in `team-alpha-dev`)
||
|| Role {{ iam-short-name }} | `admin` (`ClusterAccessBinding`) | `admin` (`ProjectAccessBinding`) | — ||
|| **Platform management (cluster level)** | > | > | > ||
|| Creating projects | Yes (RBAC) | No | No ||
|| User and group management | Yes ({{ iam-short-name }}) | No | No ||
|| Assigning {{ iam-short-name }} roles | Yes (RBAC) | No | No ||
|| **Project management (project level)** | > | > | > ||
|| Configuring project quotas | Yes (RBAC) | No | No ||
|| Creating and deleting namespaces within a project | Yes (RBAC) | Yes (RBAC) | No ||
|| Assigning {{ iam-short-name }} roles | Yes (RBAC) | Yes (RBAC) | No ||
|| Creating and configuring PostgreSQL, {{ CH }}, and {{ KF }} clusters | Yes (RBAC) | Yes (RBAC) | No ||
|| Creating and configuring S3 buckets | Yes (RBAC) | Yes (RBAC) | No ||
|| **Namespace management (namespace level)** | > | > | > ||
|| Creating and configuring PostgreSQL, {{ CH }}, and {{ KF }} clusters | Yes (RBAC) | Yes (RBAC) | Yes (RBAC) ||
|| Creating and configuring S3 buckets | Yes (RBAC) | Yes (RBAC) | Yes (RBAC) ||
|| Deploying applications | Yes (RBAC) | Yes (RBAC) | Yes (RBAC) ||
|| Viewing logs and metrics | Yes (RBAC) | Yes (RBAC) | Yes (RBAC) ||
|| Viewing and modifying secrets | Yes (RBAC) | Yes (RBAC) | Yes (RBAC) ||
|| Viewing RBAC resources | Yes (RBAC) | Yes (RBAC) | No ||
|| Creating and modifying RBAC resources | Yes (RBAC) | Yes (RBAC) | No ||
|#

## Summary {#summary}

You have designed an access model for your development team. Here are the key takeaways to remember:

* Kubernetes RBAC is your primary tool for accessing all resources, including CRs. Use it to manage infrastructure and configuration.

* IAM AccessBinding controls S3 data access via the S3 API, manages users and groups, as well as actions in some platform services, such as {{ speechsense-name }} and Yandex AI Studio on-premises.

* Permissions are inherited top-down: cluster, project, and namespace.

* The access matrix maps team roles and responsibilities to specific privileges in both authorization systems.
