---
alternate:
  - href: en/marketplace/concepts/kubernetes-product.md
    type: text/markdown
    title: Markdown version
---
# Creating a product for {{ managed-k8s-name }}

To add a software product for {{ managed-k8s-name }} in {{ marketplace-short-name }}, upload its packages to the {{ yandex-cloud }} [registry](../../container-registry/concepts/registry.md). This section will help you prepare your {{ marketplace-short-name }} product for {{ managed-k8s-full-name }}.

For more information about setting up [subscription-based](../operations/license-manager-integration.md#managed-k8s) product access, see [Integration with the {{ license-manager }} API](subscription.md).

You can also create products for {{ compute-full-name }} to run on [Linux](compute-product.md) by following the relevant guidelines.

## Hosting and naming Docker images {#registry}

* The product’s [Helm chart](https://helm.sh/docs/topics/charts/) and all Docker images it includes must reside in the publisher [registry](../../container-registry/concepts/registry.md) created in {{ container-registry-full-name }}. For instructions on [creating a registry](../../container-registry/operations/registry/registry-create.md) and [uploading a Docker image](../../container-registry/operations/docker-image/docker-image-push.md), see the relevant guide sections.

* The product’s Helm chart name must follow this format:

   ```
   {{ registry }}/<registry-id>/<vendor-name>/<product-name>/<chart>
   ```

   Where:

   * `<registry-id>`: Publisher's registry ID.
   * `<vendor-name>`: Names of the product publisher.
   * `<product-name>`: Product names.
   * `<chart>`: Helm chart name.

* The product’s Docker image names must follow this format:

   ```
   {{ registry }}/<registry-id>/<vendor-name>/<product-name>/<component-name>:<tag>
   ```

   Where:

   * `<registry-id>`: Publisher's registry ID.
   * `<vendor-name>`: Names of the product publisher.
   * `<product-name>`: Product names.
   * `<component-name>`: Name of the product component provided as a Docker image.
   * `<tag>`: Docker image tag. Do not use the `latest` tag.

By default, during publication, all the Docker images that come with the product are moved from the publisher's registry to the public `yc-marketplace` registry. The whole product hierarchy defined by the publisher is maintained in the process. To avoid moving Docker images to the `yc-marketplace` registry, use the `private_artifacts` parameter in the [product specification](#manifest).

> For example, the `{{ registry }}/{{ tf-cloud-id }}/yandex-cloud/prometheus/pushgateway:1.0` Docker image will be published as `{{ registry }}/yc-marketplace/yandex-cloud/prometheus/pushgateway:1.0`.

For more information on using the registry, see [{#T}](../../container-registry/operations/helm-chart/helm-chart-push.md) and [{#T}](../../container-registry/operations/docker-image/docker-image-push.md).


## Helm chart build features {#special-requirements}

A Helm chart must contain a file named `values.yaml` listing all Docker images as parameters. The names of Docker images in `values.yaml` must start with the `.Values` prefix and refer to Docker images in the publisher’s registry to ensure error-free publication and subsequent installation of the product in the user’s cluster.

{% note info %}

{{ marketplace-short-name }} installs products for {{ managed-k8s-name }} into clusters using the `atomic` option in Helm.

{% endnote %}

All Docker images must be specified as `values` and listed in the product specification. This is important, as images will be moved during publication. Docker images omitted from the product specification or described only in templates may be unavailable to users if installing the product, e.g., in a cluster with non-standard configuration or no internet access.

You can dynamically construct a Docker image reference in a template, e.g., by changing the tag based on a variable. To implement this, explicitly describe all potential Docker images in `values` and the product specification; then use references to those `values` in your template.

{% note warning %}

The `default` namespace is subject to more stringent security policies that may impact your product's availability. If availability in `default` is not guaranteed, your deployment instructions must direct users to install the product in a different namespace.

{% endnote %}


### Pod specification {#pod-spec}

Generic pod specification without parameters:

```yaml
# pod spec
spec:
  containers:
  - image: {{ registry }}/<registry-id>/<vendor-name>/<product-name>/<component-name>:<tag>
```

Pod specification with Docker image name replaced with the YAML path variable described in `values.yaml`:

```yaml
# pod spec
spec:
  containers:
  - image: {{ .Values.images.pushgateway }}
```

```yaml
# values.yaml
images:
  pushgateway: {{ registry }}/<registry-id>/<vendor-name>/<product-name>/<component-name>:<tag>
```


### Dependent Helm charts {#dependent-charts}

To include dependent Helm charts in a parent chart, use paths relative to the parent Helm chart root, for example:

```yaml
# in Chart.yaml
dependencies:
  - name: redis
    version: 23.1.3
    repository: "file://charts/redis"  ## "oci://..." not allowed.
  - name: common
    version: 2.0.0
    repository: "file://charts/common"
```

Docker images used by dependent Helm charts must be parameterized in the parent Helm chart's `values.yaml` and described in the product specification. For more information, see [Scope, Dependencies, and Values](https://helm.sh/docs/topics/charts/#scope-dependencies-and-values).

For convenience, you can store Docker images in a non-flat registry structure. Because `<chart>` and `<component-name>` may contain `/`, i.e., have nested directories, the following conditions must be met:

* Helm chart location:`{{ registry }}/<registry-id>/<vendor-name>/<product-name>/<chart>`.
* Location of Docker images: `{{ registry }}/<registry-id>/<vendor-name>/<product-name>/<component-name>:<tag>`.


### Empty key value {#empty-key}

When describing Helm charts in YAML format, you can use empty values for keys in `values` and also allow setting values for the same keys in the product specification.

By default, an empty value is interpreted as an empty string. If you need an object instead of a string, specify an empty value as follows:

```yaml
key: {}
```


## Updating a Helm chart {#update-helm-chart}

Helm charts are cached on the backend side. To apply changes to a Helm chart, you need to re-upload it with a new tag and update the tag in the product specification.

Unlike Docker, Helm correctly supports SemVer, so: `1.2.3-alpha` < `1.2.3` < `1.2.3+yandex`.


## Runtime environment {#runtime-features}

All {{ managed-k8s-name }} clusters, except for deprecated ones, use containerd as the container runtime. The socket is available at `/var/run/containerd/containerd.sock`.


## Product specification {#manifest}

To publish a product, you need a specification describing the product’s deployment parameters. Create your product’s specification and [upload](../../storage/operations/objects/upload.md) it to {{ objstorage-full-name }}.

The product specification uses YAML format and contains the following data:

1. `name`: Default name of the app when deployed to the user’s cluster.

   ```yaml
   name: "our-app"
   ```

1. `helm_charts`: Required field. It contains a list of the product’s Helm chart names and tags. You can specify only one Helm chart.

   ```yaml
   helm_charts:
     - name: {{ registry }}/{{ tf-cloud-id }}/Vendor/Product/chart
       tag: 1.0-0
       images:
         - registry: app1.image.registry
           name_without_registry: app1.image.name
           tag: app1.image.tag
         - name_with_registry: app2.config.image.name
           tag: app2.config.image.tag
         - full: another-whatever-key.subkey.name
       # This indicates that all specified values apply to this Helm chart.
       reuse_values: true
   ```

   The Helm chart must have the `images` field specified. It contains a list of metadata of the Docker images included in the product. The values of Docker image metadata variables are YAML Path format references to variables from `values.yaml`. Entries can be in one of the following formats:
   
   * Docker image name, registry address, and tag are described in separate fields:

      ```yaml
      images:
      - registry: images.app.image.registry
        name_without_registry: images.app.image.name
        tag: images.app.image.tag
      ```

      ```yaml
      # values.yaml
      images:
        app:
          image:
            registry: "{{ registry }}"
            name: "<registry-id>/<vendor-name>/<product-name>/<component-name>"
            tag: "<tag>"
      ```

   * Docker image name and registry address are described in one field, the tag, in a different field:

      ```yaml
      images:
        - name_with_registry: images.app.config.image.name
          tag: images.app.config.image.tag
      ```

      ```yaml
      # values.yaml
      images:
        app:
          config:
            image:
              name: "{{ registry }}/<registry-id>/<vendor-name>/<product-name>/<component-name>"
              tag: "<tag>"
      ```

   * The full path to the Docker image is provided:

      ```yaml
      images:
        - full: images.app.image.name
      ```

      ```yaml
      # values.yaml
      images:
        app:
          image:
            name: "{{ registry }}/<registry-id>/<vendor-name>/<product-name>/<component-name>:<tag>"
      ```

1. `requirements`: Required field. Required parameters of the cluster where the product will be deployed. This section must include the `min_k8s_version` parameter that defines the range of supported {{ k8s }} versions.

   ```yaml
   requirements:
     min_k8s_version: ">=1.18"
   ```

1. `user_values`: Optional setting. It stands for a list of product variables the user can override while installing or modifying an already installed product via the {{ yandex-cloud }} management console.

   {% note tip %}

   When declaring values with user input in the product specification, we recommend using the correct types. For example, while you can technically use `string` instead of `networkid`, in the latter case, a selection window will be displayed and user input automatically validated. It is also strongly recommended to set `secret: true` for sensitive values, e.g., to prevent their exposure in logs.

   {% endnote %}

   Each variable is described by the required fields below:

   * `name`: YAML Path of the variable from `values.yaml`.
   * `title`: Short name of the variable, either in Russian or English. The value must start with a capital letter.

     ```yaml
     user_values:
     - name: app.port
       title:
         en: <english_title>
         ru: <russian_title>
     ```
   * `description`: Variable description, either in Russian or English. The value must start with a capital letter.

      ```yaml
      user_values:
        - name: app.port
          title: <Title>
          description:
            en: <English_description>
            ru: <Russian_description>
      ```

   * `required` (optional): *Required* flag. The flag can be set for any variable type except `boolean_value`. The available values are `true` and `false`.

   * Variable type. Legal values:
      * `simple_disabled`. May contain a default value and the enable flag.

        ```yaml
        user_values:
          - name: <name>
            disabled: true
            title: <Title>
            simple_disabled:
              required: true
              default_value: "simple_string_value"
        ```

      * `integer_value`. May contain a default value and a range of valid values.

        ```yaml
        user_values:
          - name: <name>
            title: <Title>
            description: <Description>
            integer_value:
              default_value: <default_integer>
              required: true
              restrictions:
                min: <integer_1>
                max: <integer_2>
        ```

      * `boolean_value`. May contain a default value.

        ```yaml
        user_values:
          - name: <name>
            title: <Title>
            description: <Description>
            boolean_value:
              default_value: true
        ```

      * `string_selector_value`: String from a pre-defined list. May contain a default value and a list of valid values.

        ```yaml
        user_values:
          - name: <name>
            title: <Title>
            description: <Description>
            string_selector_value:
              default_value: <value_1>
              required: true
              values:
                - <value_1>
                - <value_2>
                - <value_3>
        ```

      * `integer_selector_value`: Integer value from a pre-defined list. May contain a default value and a list of valid values.

        ```yaml
        user_values:
          - name: <name>
            title: <Title>
            description: <Description>
            integer_selector_value:
              default_value: <integer_1>
              required: true
              values:
                - <integer_1>
                - <integer_2>
                - <integer_3>
        ```

      * `string_value`: May contain a flag and a *secret field*, as well as a value length limit.

        ```yaml
        user_values:
          - name: <name>
            title: <Title>
            description: <Description>
            string_value:
              required: true
              secret: true
              length_restrictions:
                min: <minimum_string_length>
                max: <maximum_string_length>
        ```

      * `list_value`: It may contain fields available for the specified list item type. List items can be of any type supported in `user_values`; however, the list can only contain items of the same type.

        ```yaml
        user_values:
          - name: <name>
            title: <Title>
            description: <Description>
            list_value:
              item:
               <list_item_type>: 
                 required: true
              min_items: <minimum_number_of_list_items>
              max_items: <maximum_number_of_list_items>
        ```

      * `cloudiddisabled`: [Cloud ID](../../resource-manager/concepts/resources-hierarchy.md#cloud) in {{ yandex-cloud }}. If you provide a parameter, the appropriate product field in the management console will not be available for editing and will be automatically pre-filled.

        ```yaml
        user_values:
          - name: <name>
            title: <Title>
            cloud_id_value:
              required: true
        ```

      * `cloudid`: Cloud ID in {{ yandex-cloud }} which you can select from the management console.

        ```yaml
        user_values:
          - name: <name>
            title: <Title>
            cloud_id_value:
              required: true
        ```

      * `folderid`: [Folder](../../resource-manager/concepts/resources-hierarchy.md#folder) ID.

        ```yaml
        user_values:
          - name: <name>
            title: <Title>
            folder_id_value:
              required: true
        ```

      * `clusterid`: [{{ k8s }} cluster](../../managed-kubernetes/concepts/index.md#kubernetes-cluster) ID.

        ```yaml
        user_values:
          - name: <name>
            title: <Title>
            cluster_id_value:
              required: true
        ```

      * `networkid`: {{ vpc-full-name }} [network](../../vpc/concepts/network.md#network) ID.

        ```yaml
        user_values:
          - name: <name>
            title: <Title>
            network_id_value:
              required: true
        ```

      * `subnetid`: {{ vpc-name }} [subnet](../../vpc/concepts/network.md#subnet) ID.

        ```yaml
        user_values:
          - name: <name>
            title: <Title>
            subnet_id_value:
              required: true
        ```

      * `serviceaccountid`: [Service account](../../iam/concepts/users/service-accounts.md) ID.

        ```yaml
        user_values:
          - name: <name>
            title: <Title>
            service_account_id_value:
              required: true
        ```

      * `serviceaccountkey`: Service account's [authorized key](../../iam/concepts/authorization/key.md).

        ```yaml
        user_values:
          - name: <name>
            title: <Title>
            service_account_key_value:
              required: true
        ```

      * `service_account_aws_key_value`: Service account's [static key](../../iam/concepts/authorization/access-key.md) for access to {{ objstorage-name }}. It is delivered in JSON format.

        ```yaml
        user_values:
          - name: <name>
            title: <Title>
            description: <Description>
            service_account_aws_key_value:
              required: true
        ```

        To use the value of this field in a Helm chart or provide it in a file during manual installation, add the following code at the end of the `templates/_helpers.tpl` template:

        {% note warning %}

        Make sure to put `_generated` after the `name` field value from the specification.

        {% endnote %}

        ```
        {{- define "<Helm_chart_name>.access_key_id" -}}
        not_var{{- if .Values.saAccessKeyFile -}}
        {{- $key := .Values.saAccessKeyFile | fromJson -}}
        {{- $key.access_key.key_id -}}
        not_var{{- else }}
        {{- .Values.<name_field_value_from_specification>_generated.accessKeyID -}}
        not_var{{- end }}
        not_var{{- end }}

        {{- define "<Helm_chart_name>.access_key_secret" -}}
        not_var{{- if .Values.saAccessKeyFile -}}
        {{- $key := .Values.saAccessKeyFile | fromJson -}}
        {{- $key.secret -}}
        not_var{{- else }}
        {{- .Values.<name_field_value_from_specification>_generated.secretAccessKey -}}
        not_var{{- end }}
        not_var{{- end }}
        ```

        Example of using values in the `Secret` object template:

        ```
        apiVersion: v1
        kind: Secret
        metadata:
          name: {{ include "mychart.fullname" . }}
          labels:
            {{- include "mychart.labels" . | nindent 4 }}
        type: Opaque
        data:
          ACCESS_KEY_ID: {{ include "mychart.access_key_id" . | b64enc | quote }}
          SECRET_ACCESS_KEY: {{ include "mychart.access_key_secret" . | b64enc | quote }}
        ```

      * `ciliumvaluedisabled`: Use of the Cilium network policy provider. If you provide a parameter, the appropriate product field in the management console will not be available for editing and will be automatically pre-filled.

        ```yaml
        user_values:
          - name: <name>
            title: <Title>
            cilium_value: {}
        ```

      * `ciliumvalue`: Use of the Cilium network policy provider.

        ```yaml
        user_values:
          - name: <name>
            title: <Title>
            cilium_value: {}
        ```

      * `kubednsclusteripvaluedisabled`: IP address of the {{ k8s }} cluster. If you provide a parameter, the appropriate product field in the management console will not be available for editing and will be automatically pre-filled.

        ```yaml
        user_values:
          - name: <name>
            title: <Title>
            kube_dns_cluster_ip_value:
              required: true
        ```

      * `kubednsclusteripvalue`: IP address of the {{ k8s }} cluster.

        ```yaml
        user_values:
          - name: <name>
            title: <Title>
            kube_dns_cluster_ip_value:
              required: true
        ```

      * `loggroupidvalue`: {{ cloud-logging-full-name }} [log group](../../logging/migration-to-monium.md) ID.

        ```yaml
        user_values:
          - name: <name>
            title: <Title>
            log_group_id_value:
              required: true
        ```

      * `kmskeyidvalue`: [{{ kms-full-name }} key](../../kms/concepts/key.md) content.

        ```yaml
        user_values:
          - name: <name>
            title: <Title>
            kms_key_id_value:
              required: true
        ```

      * `domainvalue`: Domain to host the {{ k8s }} cluster.

        ```yaml
        user_values:
          - name: <name>
            title: <Title>
            domain_value:
              required: true
        ```

      * `iamapikeyvalue`: Service account's [API key](../../iam/concepts/authorization/api-key.md) value. It is delivered in JSON format.

        ```yaml
        user_values:
          - name: <name>
            title: <Title>
            iam_api_key_value:
              required: true
        ```

      * `storagebucketvalue`: {{ objstorage-name }} [bucket](../../storage/concepts/bucket.md).

        ```yaml
        user_values:
          - name: <name>
            title: <Title>
            storage_bucket_value:
              required: true
        ```

      * `prometheusworkspaceidvalue`: {{ prometheus-name }} workspace name.

        ```yaml
        user_values:
          - name: <name>
            title: <Title>
            prometheus_workspace_id_value:
              required: false
        ```

      * `licenseidvalue`: [Subscription](../operations/license-manager-integration.md) ID from the {{ license-manager }} API.

        ```yaml
        user_values:
          - name: <name>
            title: <Title>
            license_id_value:
              required: false
        ```

1. `private_artifacts`: Optional setting. Use it to avoid moving all the Docker images that come with the product from the publisher's registry to the public `yc-marketplace` registry. The possible values are `true` and `false`; the default one is `false`.

   This parameter is set for a product version. To install a version with `private_artifacts = true`, the user will need to utilize {{ yandex-cloud }} [interfaces](../../overview/concepts/interfaces.md). Installation with the `helm install` command will not be available.

   Access to download components published in the product card's **Product contents** section will be granted only to the service account under which the user is installing the product. If the user deletes the product, {{ marketplace-short-name }} will revoke access from the service account.

The variable values specified by the user when installing the product in a {{ k8s }} cluster will override the values from the `values.yaml` file.

## Example of a product specification and its respective variable file {#examples}

### Product specification {#manifest}

```yaml
name: "our-app" 

helm_charts:
  - name: {{ registry }}/{{ tf-cloud-id }}/Vendor/Product/chart
    tag: 1.0-0
    images:
      - registry: app1.image.registry
        name_without_registry: app1.image.name
        tag: app1.image.tag
      - name_with_registry: app2.config.image.name
        tag: app2.config.image.tag
      - full: another-whatever-key.subkey.name    
    reuse_values: true

requirements:
  min_k8s_version: ">=1.18"

# Configurable parameters that might be changed by end user during installation of product. Should be presented in values.yaml
# Supported types: integer, boolean, string, string selector, integer selector.
user_values:
  - name: app.port
    title:
      en: Application port
      ru: Application port
    description:
      en: Port that application will listen to
      ru: Port on which the application accepts incoming requests
    integer_value:
      default_value: 8080
      required: true
      restrictions:
        min: 8000
        max: 9000
  - name: app.tls.use
    title:
      en: TLS
      ru: TLS
    description:
      en: Use TLS
      ru: Use TLS
    boolean_value:
      default_value: true
  - name: app.admin.password
    title:
      en: Admin password
      ru: Admin password
    description:
      en: Password of administrator, should be at least 8 symbols
      ru: Password of administrator, should be at least 8 symbols
    string_value:
      required: true
      secret: true
      length_restrictions:
        min: 8
        max: 20
  - name: app.selector.string
    title:
      en: Custom string selector
      ru: String option
    description:
      en: One value string selector
      ru: Selecting a single string value
    string_selector_value:
      default_value: opt1
      required: true
      values:
        - opt1
        - opt2
        - opt3
  - name: app.selector.integer
    title:
      en: Custom integer selector
      ru: Number option
    description:
      en: One value integer selector
      ru: Selecting a single integer value
    integer_selector_value:
      default_value: 1
      required: true
      values:
        - 1
        - 2
        - 3

# Optional: if set to `true`, the Helm chart and Docker images will not be placed in a public repo.
# This will make the product only installable via Marketplace (and not with `helm install ...`).
private_artifacts: false
```

{% cut "Previous version of the product specification" %}

```yaml
# Link to helm chart in publisher registry.
helm_chart:
  name: {{ registry }}/{{ tf-cloud-id }}/Vendor/Product/chart
  tag: 1.0-0

# Required parameters.
requirements:
  k8s_version: ">=1.18"

images:
  - registry: app1.image.registry
    name_without_registry: app1.image.name
    tag: app1.image.tag
  - name_with_registry: app2.config.image.name
    tag: app2.config.image.tag
  - full: another-whatever-key.subkey.name

# Configurable parameters that might be changed by end user during installation of product. Should be presented in values.yaml
# Supported types: integer, boolean, string, string selector, integer selector.
user_values:
  - name: app.port
    title:
      en: Application port
      ru: Порт приложения
    description:
      en: Port that application will listen to
      ru: Порт, на котором приложение принимает входящие запросы
    integer_value:
      default_value: 8080
      required: true
      restrictions:
        min: 8000
        max: 9000
  - name: app.tls.use
    title:
      en: TLS
      ru: TLS
    description:
      en: Use TLS
      ru: Использовать TLS
    boolean_value:
      default_value: true
  - name: app.admin.password
    title:
      en: Admin password
      ru: Пароль администратора
    description:
      en: Password of administrator, should be at least 8 symbols
      ru: Пароль администратора, должен быть длиной не менее 8 символов
    string_value:
      required: true
      secret: true
      length_restrictions:
        min: 8
        max: 20
  - name: app.selector.string
    title:
      en: Custom string selector
      ru: Строковая опция
    description:
      en: One value string selector
      ru: Выбор одного строкового значения
    string_selector_value:
      default_value: opt1
      required: true
      values:
        - opt1
        - opt2
        - opt3
  - name: app.selector.integer
    title:
      en: Custom integer selector
      ru: Числовая опция
    description:
      en: One value integer selector
      ru: Выбор одного integer значения
    integer_selector_value:
      default_value: 1
      required: true
      values:
        - 1
        - 2
        - 3

# Optional: if set to `true`, the Helm chart and Docker images will not be placed in a public repo.
# This will make the product only installable via Marketplace (and not with `helm install ...`).
private_artifacts: false
```

{% endcut %}

### values.yaml variable file {#values}

```yaml
# An example of values.yaml related to publisher manifest above.
replicaCount: 1
podAnnotations: {}
podSecurityContext: {}
...
app1:
  image:
    registry: {{ registry }}/{{ tf-cloud-id }}/
    name: service-images/application-1
    tag: 1.0
app2:
  name: application-name
  config:
    # image can be declared on any level
    image:
      name: {{ registry }}/{{ tf-cloud-id }}/service-images/application-2
      tag: 2.0
    pullPolicy: IfNotPresent
another-whatever-key: # key name is not fixed
  subkey:
    name: {{ registry }}/{{ tf-cloud-id }}/service-images/application-3:3.0
...

# values
app:
  port: 80
  tls:
    use: true
  admin:
    password: ""
  selector:
    string: "opt1"
    integer: 1
```
