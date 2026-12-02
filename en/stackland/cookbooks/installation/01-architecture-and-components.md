---
alternate:
  - href: en/stackland/cookbooks/installation/01-architecture-and-components.md
    type: text/markdown
    title: Markdown version
---
# {{ stackland-full-name }} architecture and component roles

This recipe will give you an overview of {{ stackland-full-name }} for you to learn what the product consists of, what problems it helps address, and what its value is.

## {{ stackland-name }} overview {#overview}

**{{ stackland-name }}** is a Kubernetes-based containerization platform with an integrated set of basic components and {{ yandex-cloud }} PaaS services onboard. When building a Kubernetes cluster by yourself, you select an OS, install and set up each component separately; in contrast, {{ stackland-name }} is an out-of-the-box solution. You get an all-in-one platform with all the components you need for centralized management of your microservice, analytical, and AI applications on-premises.

### {{ stackland-name }} components {#components}

![Main Stackland components](../../_assets/cookbooks/installation/01-01-stackland-components-diagram.png)
Main Stackland components.

At the heart of {{ stackland-name }} lie Talos and Kubernetes.

* **Talos-based Linux** is an operating system designed specifically for Kubernetes. It is a Linux-based minimalist immutable OS not supporting interactive access via SSH and managed solely via the API. Delivered as a {{ stackland-name }} distribution, it contains only the essential components.

    For more on Talos Linux, see the [official website](https://www.talos.dev/).

* **Kubernetes** is an industry standard for container orchestration.

* **CNI (Container Network Interface)** is an interface used to implement overlay networks in the cluster. {{ stackland-name }} uses Cilium. It ensures high performance and supports network policies.

    For more on Cilium, see the [official website](https://www.cilium.io/).

#### Main components {#core-components}

{{ stackland-full-name }} comes with a library of ready-to-use components. A user can modify their settings through a special custom resource.

The components can be enabled and disabled as needed. You can also deploy several instances of the same component, e.g., to build multi-stage environments. Components are managed via Component Manager.

* **{{ stackland-name }} IAM** ({{ iam-name }}) is an identity and access management component responsible for user authentication and authorization in clusters and projects. Users get roles which define their access permissions. SAML and LDAP federations are supported, as well as synchronization with Active Directory.

* **Load Balancer** is a component for `LoadBalancer`-type Kubernetes services. The load balancer in {{ stackland-name }} is built on Cilium and uses L2 announcements (ARP) to ensure fault tolerance. Future versions of {{ stackland-name }} may include alternative implementations of network load balancers and fault tolerance tools.

* **Logging Stack** is in charge of logging in the cluster. This component includes the log aggregation system (Loki), the log shipper (Fluent Bit), and the log viewing interface (Grafana).

* **DNS**. This component resolves all names used in the {{ stackland-name }} cluster. It is based on CoreDNS, the de facto Kubernetes ecosystem standard. Its DNS server is in charge of the zone assigned to the {{ stackland-name }} cluster during deployment.

    For more on CoreDNS, see the [official website](https://coredns.io).

* **Ingress** is a reverse proxy used as an L7 load balancer on pods that implement the backend of applications deployed in Kubernetes. It also terminates incoming HTTPS connections. {{ stackland-name }} uses the Ingress controller called Contour™.

    For more on Contour™, see the [official website](https://projectcontour.io/).

* **Certificate Manager** is a cert-manager-based cluster certificate managing service. It automates the issuance of certificates and their storage in cluster secrets.

    For more on cert-manager, see the [official website](https://cert-manager.io).

* **Policy Manager** consolidates the tools used to inspect Kubernetes resources for policy compliance and generates reports in OpenReports format. It is a Kyverno-based resource.

    For more on [OpenReports](https://openreports.io/docs/api/) and [Kyverno](https://kyverno.io/), see the official websites.

* **Secrets Store** manages secrets in the cluster. Secrets Store is responsible for secure storage and versioning of secrets, plus their embedding into pods at startup. Secrets Store is where you can keep your passwords, tokens, private keys, and other secrets. It is based on OpenBao, a fork of Vault.

    For more on [OpenBao](https://openbao.org/) and [Vault](https://www.vaultproject.io/), see the official websites.

* **Volumes (disk subsystem)** is a block storage management component based on [TopoLVM](https://github.com/topolvm/topolvm), a CSI (Container Storage Interface) driver for Kubernetes. It uses LVM on cluster nodes to create and manage volumes. This component can dynamically increase the size of volumes and accounts for available disk space before placing pods.

    TopoLVM repository on [GitHub](https://github.com/topolvm/topolvm).

* **{{ objstorage-name }}** is an S3-compatiable object storage based on {{ objstorage-full-name }}. You can use it with any tools and SDKs that support the S3 API. The component allows you to manage your buckets using the `Bucket` resource. Access is managed via {{ iam-name }}.

* **Monitoring** offers tools for monitoring, metric visualization, and alerting. Prometheus collects the metric of cluster resources, running applications, and infrastructure. It uses the PromQL query language and provides ready-to-use agents for popular databases, web servers, message queues, and other services. Alertmanager sets up the alerting rules. {{ stackland-name }} provides ready-to-use dashboards and alerts, you can also configure your own using familiar tools.

* **{{ nvidia }} GPU Support** is the {{ nvidia }} GPU support component in your cluster. It enables GPU discovery on nodes, driver installation, and integration with Kubernetes via Device Plugin.

#### Platform components {#platform-components}

* **{{ mpg-name }}** is an open-source object-relational DBMS, which simplifies database cluster deployment and upgrades, ensures fault-tolerance, and provides tools for backup and monitoring. The component allows you to create {{ PG }} entities – users and databases – with the help of custom Kubernetes resources `PostgresqlRole` and `PostgresqlDatabase`.

    Read this [{{ mpg-name }} article](../../concepts/components/postgresql.md) for details.

* **{{ mkf-name }}** is a message broker that. The component allows you to create {{ KF }} entities – users and databases – with the help of custom Kubernetes resources `KafkaCluster`, `KafkaTopic`, and `KafkaUserAccess`.

    Read this [{{ mkf-name }} article](../../concepts/components/kafka.md) for details.

* **{{ mch-name }}** is a columnar analytical DBMS. It simplifies {{ CH }} cluster deployment and management as well as ensures monitoring and scaling. It allows you to create {{ CH }} entities – users, roles, and databases – with the help of custom Kubernetes resources `ClickhouseUser`, `ClickhouseRole`, and `ClickhouseDatabase`.

    Read this [{{ mch-name }} article](../../concepts/components/clickhouse.md) for details.

* **{{ rest-catalog-name }}** is a metadata catalog for {{ IBRG }} tables based on the {{ rest-catalog-name }} protocol. This component allows you to create catalogs and users with OAuth2 access through custom resources, such as `RestCatalog` and `RestCatalogPrincipal`.

    Read this [{{ rest-catalog-name }} article](../../concepts/components/rest-catalog.md) for details.

* **{{ mtr-name }}** is a distributed SQL engine for analytical queries to various data sources. This component makes it easier to deploy {{ TR }} clusters, manage data source catalogs ({{ PG }}, {{ CH }}, {{ IBRG }}) and configure access rules.

    Read this [{{ mtr-name }} article](../../concepts/components/trino.md) for details.

* **{{ yt-name }}** is a distributed platform for big data storage and processing. This component deploys a single shared {{ yt-name }} cluster on the platform: MapReduce engine, dynamic tables, the YQL query engine, a web UI, and {{ iam-name }} integration. The list of subcomponents and resources is set via the `YTsaurusConfig` custom resource.

    Read this [{{ yt-name }} article](../../concepts/components/ytsaurus.md) for details.

#### Modules {#modules}

* **{{ datalens-name }}** is a business analytics and data visualization platform. Use it to create interactive dashboards and charts based on various data sources. The component does not come with the basic package and requires a separate license.

    Read this [{{ datalens-name }} article](../../concepts/components/datalens.md) for details.

* **{{ speechsense-name }}** is a speech analytics module for analyzing call recordings and text conversations. The component does not come with the basic package and requires a separate license.

    Read this [{{ speechsense-name }} article](../../concepts/components/speechsense.md) for details.

* **{{ model-gallery-name }}** is a module for hosting and inferencing large language models and embedding models. It includes a model registry, weight storage, inference queue, and a gRPC server for generative models from the YandexGPT family. Also, this module acts as a single point of access to foundation models for other platform modules. The component does not come with the basic package and requires a separate license.

* **{{ agent-atelier-name }}** is a module for creating and starting AI agents and assistants. It helps you build workflow-based scenarios, connect tools via the MCP gateway, prepare datasets, and fine-tune models. The module employs {{ model-gallery-name }} as a model source and {{ iam-name }} for access control. The component does not come with the basic package and requires a separate license.

### Kubernetes vs {{ stackland-name }} {#kubernetes-vs-stackland}

The comparison table showcases the differences between {{ stackland-name }} and Kubernetes.

#|
|| **Aspect** | **Kubernetes®** | **{{ stackland-name }}** ||
|| **Operating system** | Any Linux distribution: Ubuntu, CentOS, RHEL, other. The OS is selected and set up by the administrator | Specialized OS Talos Linux designed for Kubernetes® ||
|| **Cluster installation** | kubeadm, kubespray, k3s, or other tools | Single installer `sladm`. Single-command installation ||
|| **Network plugin (CNI)** | Selected and set up by the administrator: Calico, Flannel, Cilium, other | Cilium installed ||
|| **DNS** | CoreDNS installed | **DNS** component. CoreDNS installed ||
|| **Access management** | Native RBAC Kubernetes® | **{{ iam-short-name }}**: implements centralized authentication and authorization across all services offered by the platform (integrated with RBAC) and client IdP support ||
|| **Security policies** | Basic mechanism: Pod Security Standards | Kyverno-based **Policy Manager** component ||
|| **Secret management** | Native Secrets Kubernetes® | OpenBao-based **Secrets Store** component, a fork of Vault ||
|| **Load balancer** | Not installed: `LoadBalancer`-type services get no external IP address | Cilium-L2-based **Load Balancer** component. `LoadBalancer`-type services get an external IP address from a specified range ||
|| **Ingress controller** | Not installed: no external traffic routing | **Ingress** component; Contour™ installed ||
|| **Monitoring** | Not installed: no metric collection, no dashboards, alerts | **{{ monitoring-name }}** component; Prometheus, Grafana, Alertmanager installed ||
|| **Logging** | Not installed: no storage, no log management tool | **Logging Stack** component: Loki and Fluent Bit, access to logs via Grafana ||
|| **{{ certificate-manager-name }}** | Not installed: certificates are not issued automatically | cert-manager-based **{{ certificate-manager-name }}** component ||
|| **Storage (StorageClass)** | Not installed: PVC cannot be initialized, pods with volumes cannot be started | TopoLVM-based **Volumes (disk subsystem)** component. Ensures dynamic allocation of block storage for Kubernetes® workloads ||
|| **Object storage (S3)** | Not installed | **{{ objstorage-name }}** component ||
|| **Databases** | Not installed | Managed services **{{ PG }}**, **{{ CH }}**, and **{{ KF }}** are available out of the box ||
|| **Management console** | Not installed | **{{ stackland-name }} Console** component: cluster management web interface ||
|| **GPU** | Not installed | **{{ gpu-operator }}** component ||
|| **FSTEC certification** | None | The platform is listed on the Russian software register; Level 4 FSTEC certification pending ||
|#

## {{ stackland-name }} features {#features}

Learn about the key engineering and business tasks that can be approached with the help of {{ stackland-name }}, and which of its components are best suited for that.

* **Deployment of containerized applications**
Standard Kubernetes API for container running and orchestration.
Components: Kubernetes, Contour, Cilium (CNI), Load Balancer, DNS.

* **User and access management**
Centralized authentication and authorization with integration into corporate systems.
Component: IAM.

* **Application security**
Controlling manifests for security compliance, automatic TLS certificate management.
Components: Policy Manager, Certificate Manager.

* **Storing and delivering secrets to applications**
Secure storage of passwords, keys, and tokens without them ending up in images and environment variables.
Component: Secrets Store.

* **Database launch and management**
Ready-to-use fault-tolerant {{ PG }}, {{ CH }}, and {{ KF }} clusters.
Components: {{ mpg-name }}, {{ mch-name }}, {{ mkf-name }}.

* **Storing application data**
Persistent volumes for pods and an S3-compatible file and backup storage.
Components: Volumes, {{ objstorage-name }}.

* **Monitoring, logging, and alerting**
Collection of metrics from all components and applications, log aggregation, problem alerts.
Components: Monitoring (Prometheus, Grafana, Alertmanager), Logging Stack (Fluent Bit, Loki).

* **Data visualization and analysis**
Dashboards and charts based on data from various sources.
Component: {{ datalens-full-name }}.

* **Working with generative models and AI agents**
Platform for hosting and LLM inference, creation of AI agents and assistants, model fine-tuning, and GPU-based resource-heavy computations.
Components: {{ nvidia }} GPU Support, {{ model-gallery-name }}, {{ agent-atelier-name }}.

* **Isolation of commands in one cluster**
Several commands can securely co-exist in the same cluster with resource separation.
Components: IAM (projects and roles), quota-based limiting of command resources.

## Summary {#summary}

You have learned about the architecture and key features of {{ stackland-name }}. Now you know:

* What {{ stackland-name }} is: a ready-made Kubernetes and Talos Linux-powered solution for automated infrastructure assembly and configuration.

* What {{ stackland-name }} consists of: the platform brings all the components you need right out of the box, including databases, storages, monitoring, logging, and security tools.

* What needs can be addressed: {{ stackland-name }} covers your core business and development needs, including launching and orchestration of applications, access management, security, data storage and management, monitoring and logging, AI, team isolation within a single cluster.

* How {{ stackland-name }} approaches security: high-level data security and Russian software registry listing.
