---
alternate:
  - href: en/stackland/cookbooks/dev-team-onboarding/02-project-and-namespaces.md
    type: text/markdown
    title: Markdown version
---
# Preparing a project and namespaces for the team

This recipe demonstrates how to create the `team-alpha` project with two namespaces inside it: `team-alpha-dev` for development workflows and `team-alpha-prod` for production. You will also learn about the naming and placement constraints to keep in mind when organizing your your team's resources.

## {{ stackland-name }} resource model {#resource-model}

Before we proceed to creating a project, let’s define what a project is and where it fits into the overall resource model. {{ stackland-name }} uses a three-level hierarchy:

#|
|| **Level** | **Description** | **Example** ||
|| Cluster | Root entity used to manage nodes, components, and federations | Entire {{ stackland-name }} cluster ||
|| Project | Logical grouping of namespaces for a team or application | `team-alpha` ||
|| Namespace | Standard resource isolation unit in Kubernetes | `team-alpha-dev`, `team-alpha-prod` ||
|#

A **project** groups together several **namespaces** you want to manage in the same way. This helps with:

* Organizing development environments (dev, staging, and production).

* Separating microservices within an application.

* Managing team or department resources.

For more information, see [Resource model](../../concepts/resource-model.md).

## Limitations {#limitations}

### Multi-tenancy limitations {#multitenancy-limitations}

{{ stackland-name }} projects do not provide complete isolation by default; they are used for logical resource grouping. {{ stackland-name }} follows the same multi-tenancy rules as standard Kubernetes.

{% note info %}

For more on multi-tenancy in Kubernetes, see [this official guide](https://kubernetes.io/docs/concepts/security/multi-tenancy/).

{% endnote %}

* **Network isolation**. In the standard configuration, all pods within a cluster can interface with one another even if residing in different projects or namespaces. To restrict traffic between pods across different projects, you must manually create network policies (`NetworkPolicy`), which act as a network firewall. Learn more about network policies in [this Kubernetes guide](https://kubernetes.io/docs/concepts/services-networking/network-policies/).

* **Resource isolation**. Namespaces and projects do not mitigate resource contention caused by _noisy neighbor_ applications. To prevent a single team's applications from consuming all cluster resources, you need to configure quotas. For a setup guide, see [Setting up quotas](../../operations/postgresql/new-copy.md).

* **Node-level isolation**. By default, pods from different projects may be co-located on the same node. To allocate nodes to a specific tenant, use `nodeSelector`, `taints`, and `tolerations`. For more information, see [this Kubernetes guide](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/).

### Project limitations {#project-limitations}

Projects and namespaces are subject to the following naming and placement constraints:

* **Namespace naming**. All namespaces within a project must be prefixed with `<project_name>-`. For example, for a project named `team-alpha`, the possible names would be `team-alpha-dev` or `team-alpha-backend`.

* **Reserved prefixes**. Namespace names cannot start with `stackland-` or `project-`; these prefixes are reserved for system use.

* **One namespace per project**. Each namespace belongs to a single project and cannot be moved between projects.

* **Namespaces without a project**. Namespaces created without an explicitly specified project are automatically added to the `default` project. A prefix is not required for these namespaces.

* **Access inheritance**. A role assigned at the project level applies across all of its namespaces.

* **System projects**. You cannot delete the `default` and `stackland` projects.

## Creating a project and namespaces {#create-project-and-namespaces}

### Projects and ProjectNamespace {#projects-and-projectnamespace}

In {{ stackland-name }}, a project integrates two entities:

1. **`Project` resource** (CRD `projects.stackland.yandex.cloud`): Defines the project, its name, and settings.

1. **`ProjectNamespace` resource** (CRD `projectnamespaces.stackland.yandex.cloud`): Binds the project to a specific Kubernetes namespace. This resource is created in the `project-<project_name>` system namespace.

**How it works**:

![Stackland project diagram](../../_assets/cookbooks/dev-team-onboarding/02-02-project-structure-diagram.png)

### Creating a project {#create-project}

You can create a project in two ways: using the {{ stackland-name }} management console or via the CLI.

{% list tabs group=instructions %}

- Management console {#console}

  1. In the left-hand menu, select **Projects**.

  1. In the top-right corner, click **+ Create**.

  1. Under **Main parameters**, specify the following:

      * **Name**: Project name. In our example, it is `team-alpha`. The name must be unique within the cluster. This is a required field.

      * **displayName**: Project name displayed in the UI. This is an optional field.

      * **Description**: Brief description of the purpose of the project. This is an optional field.

  1. Leave the values in the **Quotas** section as is for now.

  1. Click **Create**.

  ![Project creation page in the management console](../../_assets/cookbooks/dev-team-onboarding/02-03-console-create-project.png)

  After you create a project, {{ stackland-name }} will automatically create a service namespace named `project-<project_name>`. It will contain the project management resources.

- CLI {#cli}

  Use the `Project` resource to create a project:

  1. Create a manifest file, e.g., `project.yaml`:

      ```yaml
      apiVersion: stackland.yandex.cloud/v1alpha1
      kind: Project
      metadata:
        name: team-alpha
      spec:
        displayName: "Team Alpha"
        description: "Project of team Alpha"
      ```

      Where:

      * `metadata.name`: Project name. Specify `team-alpha`. It must be unique within the cluster. This is a required field.

      * `spec.displayName`: Displayed project name. This is an optional field.

      * `spec.description`: Project description. This is an optional field.

  1. Apply the manifest:

      ```bash
      kubectl apply -f project.yaml
      ```

      After you create a project, {{ stackland-name }} will automatically create a service namespace named `project-<project_name>`. It will contain the project management resources.

  1. Check that the system namespace has been created:

      ```bash
      kubectl get ns | grep 'team-alpha'
      project-team-alpha              Active   8m55s
      ```

{% endlist %}

### Creating namespaces in a project {#create-namespaces}

In this recipe, we describe how to create two namespaces within the `team-alpha` project: `team-alpha-dev` and `team-alpha-prod`. Create one using the management console and the other via the CLI.

#### Management console {#create-namespace-console}

1. In the left-hand menu, select **Projects**.

1. Select `team-alpha` from the project list.

1. Click **Namespaces** on the project’s side panel.

1. Click **+ Create namespace**.

1. Specify the parameters:

    * **Name**: `dev` namespace suffix. The `team-alpha-` prefix gets added automatically. This is a required field.

    * **Allow deletion**: Flag that controls whether the namespace can be deleted. The flag is removed by default. You can use either option.

1. Click **Create**.

![Namespace creation page in the management console](../../_assets/cookbooks/dev-team-onboarding/02-04-console-create-namespace.png)

#### CLI {#create-namespace-cli}

To create a namespace, use the `ProjectNamespace` resource. This resource is created in the service namespace of the `project-<project_name>` project.

1. Create a manifest file, e.g., `namespace.yaml`:

    ```yaml
    apiVersion: stackland.yandex.cloud/v1alpha1
    kind: ProjectNamespace
    metadata:
      namespace: project-team-alpha
      name: team-alpha-prod
    spec:
      allowDeletion: false
      template:
        labels:
          environment: production
        annotations:
          description: "Production environment"
    ```

    Where:

    * `metadata.namespace`: Project's service namespace in `project-<project_name>` format. Specify `project-team-alpha`. This is a required field.

    * `metadata.name`: Name of the new namespace. Must be prefixed with `<project_name>-`. This is a required field.

    * `spec.allowDeletion`: Allows or prohibits the deletion of this resource and its associated namespace.

    * `spec.template.labels`: Additional labels for the namespace. This is an optional field.

    * `spec.template.labels`: Additional annotations for the namespace. This is an optional field.

1. Apply the manifest:

    ```bash
    kubectl apply -f namespace.yaml
    ```

{{ stackland-name }} will automatically create the `team-alpha-backend` namespace labeled with `stackland.yandex.cloud/project-name: team-alpha`.

### Checking the result {#check-result}

Now that your project and namespaces are created, run a few checks:

1. Check the list of projects:

    ```bash
    kubectl get projects
    NAME         DISPLAY NAME               PHASE    AGE
    default      Default Project            Active   7d3h
    stackland    Stackland System Project   Active   7d3h
    team-alpha   Team Alpha                 Active   28m
    ```

1. Check the list of `ProjectNamespace` resources in the system namespace:

    ```bash
    kubectl get projectnamespaces -n project-team-alpha
    NAME              PHASE    ALLOW DELETION   AGE
    team-alpha-dev    Active   false            11m
    team-alpha-prod   Active   false            4m1s
    ```

1. Check that the user namespaces have been created:

    ```bash
    kubectl get namespaces | grep team-alpha
    project-team-alpha              Active   29m
    team-alpha-dev                  Active   12m
    team-alpha-prod                 Active   4m26s
    ```

## Summary {#summary}

You have created a project and namespaces for your development team. Here are the key takeaways to remember:

* {{ stackland-name }} uses a three-level resource hierarchy: a cluster contains projects, and projects group namespaces.

* All namespaces within a project must be prefixed with `<project_name>-`. The `stackland-` and `project-` prefixes are reserved by the system.

* Each namespace belongs to a single project and cannot be moved between projects.

* The `default` and `stackland` projects are system projects and cannot be deleted. Namespaces created without an explicitly specified project are automatically added to the `default` project.

* A project is defined by the `Project` resource and is bound to a specific Kubernetes namespace via the `ProjectNamespace` resource.
