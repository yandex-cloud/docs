---
alternate:
  - href: en/stackland/cookbooks/installation/05-initial-setup.md
    type: text/markdown
    title: Markdown version
---
# Initial setup

With this recipe, you will learn how to perform basic configuration of a {{ stackland-name }} cluster after installation, improving its security and usability.

## Creating an administrator account {#create-admin}

Below is an algorithm that will be useful for further operations with the cluster.

### Step 1. Creating a user {#create-user}

Do not use the `admin@stackland` account for day-to-day work. After your first login to the management console, immediately create a personalized administrator account.

{% note info %}

You can only create a local user via the management console.

{% endnote %}

1. In the management console, navigate to **Users and groups**.

1. On the **Users** tab, click **Create user**.

1. Specify a username.

1. Set a temporary password.

1. Activate the account (by default, a new account is not active).

1. Click **Create**.

On first login, the user will need to change their temporary password.

![Creating a user in the management console](../../_assets/cookbooks/installation/05-01-console-create-user.png)

### Step 2: Assigning permissions {#assign-permissions}

The necessary permissions can be granted in two ways: directly to the user via `AccessBinding` or `RoleBinding`, or through a group that already has the required permissions.

{% note tip %}

Permissions are better granted through groups rather than directly to a user. This makes access easier to scale with a large number of users, reduces the likelihood of errors, and provides greater transparency.

{% endnote %}

The `stackland-cluster-admins` group is suitable for granting administrative rights. It is created automatically during {{ stackland-name }} installation and already has the `admin` role at the cluster level.

{% note info %}

You can only manage group membership via the management console.

{% endnote %}

To add a user to a group:

1. In the management console, navigate to **Users and groups**.

1. On the **Groups** tab, select `stackland-cluster-admins`.

1. Click **Add member**.

1. Select the users you want to add to the group.

1. Click **Add**.

![Assigning permissions in the management console](../../_assets/cookbooks/installation/05-02-console-assign-permissions.png)

After these steps, the user will receive administrative permissions at the cluster level: they are inherited through the group.

## Setting up Policy Manager {#configure-policy-manager}

* **Policy Manager** consolidates the tools used to inspect Kubernetes resources for policy compliance and generates reports in OpenReports format. It includes policy presets that check resources for compliance with the Pod Security Standards (PSSs).

    For more details about the component, see [Policy Manager](../../concepts/components/policy-manager.md).

* The **PSS** is a Kubernetes standard that defines three pod security levels: Privileged, Baseline, and Restricted. In {{ stackland-name }}, you can select two of them: Baseline and Restricted.

    For more details about the PSS, see the [Kubernetes website](https://kubernetes.io/docs/concepts/security/pod-security-standards/).

By default, the Baseline preset is enabled after installing {{ stackland-name }}. This preset ensures basic protection against known privilege escalations that suits most applications. To improve security, we recommend to additionally activate the Restricted preset, which follows the principle of least privilege.

### Activating the Restricted preset {#enable-restricted}

The Restricted preset can be enabled in two ways: in the management console or using the CLI.

{% list tabs group=instructions %}

- Management console {#console}

  1. In the left-hand menu, select **Security policies**.

  1. Go to the **Settings** tab.

  1. In the **Kyverno** section, check both presets: **Baseline** and **Restricted**. The changes will be applied automatically.

  ![Enabling the Baseline and Restricted presets in the management console](../../_assets/cookbooks/installation/05-03-console-policy-presets.png)

- CLI {#cli}

  1. Create a file named `clusterpolicyset.yaml`:

      ```yaml
      apiVersion: policy.stackland.yandex.cloud/v1alpha1
      kind: ClusterPolicySet
      metadata:
        name: stackland-policies
      spec:
        engines:
          kyverno:
            presets:
              - baseline
              - restricted
      ```

  1. Apply the manifest:

      ```bash
      kubectl apply -f clusterpolicyset.yaml
      ```

{% endlist %}

## Enabling and configuring Secrets Store {#secrets-store}

**Secrets Store** is a component for securely storing and delivering secrets to applications, including passwords, tokens, and API keys.

{% note info %}

By default, the Secrets Store component is disabled after installing {{ stackland-name }}: it must be enabled manually.

{% endnote %}

### Enabling Secrets Store {#enable-secrets-store}

Secrets Store can be enabled in two ways.

{% list tabs group=instructions %}

- Management console {#console}

  1. In the left-hand menu, select **Components**.

  1. Activate the **Secrets Store** component.

  1. Confirm the activation.

- CLI {#cli}

  1. Open the `SecretsStoreConfig` resource to edit it. It manages all the component's settings.

      ```bash
      kubectl edit secretsstoreconfigs main
      ```

  1. Set the `enabled` parameter to `true`.

{% endlist %}

To verify that the component has been enabled, make sure the `stackland-secrets-store` namespace and the resources in it have appeared.

### Getting access to Secrets Store {#access-secrets-store}

{% note info %}

The Secrets Store interface and API access are disabled by default.

{% endnote %}

Open the `SecretsStoreConfig` resource to edit it.

* To open access to the Secrets Store **API** from outside the cluster, set `server.ingress.enabled = true`.

* To open access to the Secrets Store **interface** from outside the cluster, set `server.ingress.enabled = true` and `ui.enabled = true`.

The interface and API will be available at `https://secrets.sys.<cluster domain>`. If `ui.enabled` is set to `true`, and `server.ingress.enabled`, to `false`, accessing the interface will only be available within the cluster.

The root token for accessing the API or logging in to the interface can be taken from the `openbao-root-token` secret in the `stackland-secrets-store` namespace:

```bash
kubectl get secret openbao-root-token -n stackland-secrets-store -o jsonpath='{.data.token}' | base64 -d
```

## Issuing a certificate for public services {#issue-certificate}

If you plan to publish web services on the internet, trusted TLS certificates are needed for them to work correctly in browsers.

{% note warning %}

Self-signed certificates, which {{ stackland-name }} uses by default, will trigger a browser security warning.

{% endnote %}

A trusted certificate can be issued using the {{ certificate-manager-name }} component via the Let's Encrypt issuer. Proceed as follows:

1. Enable the Let's Encrypt issuer. By default, the Let's Encrypt HTTP01 issuer is disabled and requires configuration. Edit the global `CertificateManagerConfig` resource. The `clusterIssuers` block should look like this:

    ```yaml
    clusterIssuers:
      letsencryptHttp01:
        enabled: true                              # Enabling Let's Encrypt HTTP01 support
        email: your-email@example.com              # Valid email address to which you expect the Let's Encrypt notifications to be delivered.
    ```

1. Create the `Certificate` resource:

    ```yaml
    apiVersion: cert-manager.io/v1
    kind: Certificate
    metadata:
      name: my-app-tls
      namespace: <application_namespace>
    spec:
      secretName: my-app-tls-secret
      issuerRef:
        name: stackland-letsencrypt
        kind: ClusterIssuer
      dnsNames:
        - app.example.com
    ```

    * `secretName`: The name of the secret in which the issued certificate and private key will be stored.

    * `issuerRef.name`: `stackland-letsencrypt` issuer being used.

    * `dnsNames`: The list of domains for which the certificate is being issued.

1. After the `Certificate` resource is created, the {{ certificate-manager-name }} component automatically creates an Ingress in the specified namespace to pass the challenge and places the `http://app.example.com/.well-known/acme-challenge/<token>` through it.

    {% note warning %}

    Let's Encrypt verifies that the token is available at this URL. Therefore, make sure the domain for which the certificate is being issued resolves from the internet. Traffic must reach the IP address of the {{ stackland-name }} Ingress controller selected for the issuer.

    {% endnote %}

    ```bash
    kubectl get ingress -n default
    NAME                        CLASS               HOSTS                     ADDRESS        PORTS   AGE
    cm-acme-http-solver-8h9b5   stackland-default   app.example.com   172.19.11.72   80      35m
    ```

1. After the challenge is passed, the certificate will be issued and placed in the previously specified `my-app-tls-secret` secret.

## Configuring monitoring {#configure-monitoring}

In {{ stackland-name }}, a variety of alerts are configured by default. To receive them, configure a notification channel.

### Configuring SMTP for Alertmanager {#configure-smtp}

Alertmanager in {{ stackland-name }} is configured via the `AlertmanagerConfig` resource in the `stackland-monitoring` namespace. This resource describes the recipients, grouping rules, and alert routing.

1. To securely store the SMTP password, create a Kubernetes secret:

    ```yaml
    apiVersion: v1
    kind: Secret
    metadata:
      name: smtp-secret
      namespace: stackland-monitoring
    type: Opaque
    stringData:
      password: "<your-smtp-password>"
    ```

1. Create the `AlertmanagerConfig` resource.

    For more details on configuring Alertmanager, see the [Prometheus guide](https://prometheus.io/docs/alerting/latest/configuration/).

    ```yaml
    apiVersion: monitoring.coreos.com/v1alpha1
    kind: AlertmanagerConfig
    metadata:
      name: stackland-email-config
      namespace: stackland-monitoring
    spec:
      route:
        groupBy: ['namespace', 'alertname']
        groupWait: 30s
        groupInterval: 5m
        repeatInterval: 4h
        receiver: email-receiver
        routes:
        - matchers:
          - name: severity
            value: critical
            matchType: "="
          receiver: email-receiver
          groupWait: 10s
          repeatInterval: 1h
      receivers:
      - name: email-receiver
        emailConfigs:
        - to: "admin@example.com"
          from: "infra@example.com"
          smarthost: "email-smtp.example.com:587"
          authUsername: "<smtp-username>"
          authPassword:
            name: smtp-secret
            key: password
          authIdentity: "<smtp-username>"
          requireTLS: true
          sendResolved: true
          headers:
          - key: Subject
            value: '[{{ .Status | toUpper }}] {{ .GroupLabels.alertname }}'
    ```

    After that, alerts will start arriving, but only from the `stackland-monitoring` namespace. To receive alerts from all namespaces, add the `alertmanagerConfigMatcherStrategy` parameter to the `Alertmanager` resource:

    ```bash
    kubectl patch alertmanager kube-monitoring -n stackland-monitoring --type='merge' -p '{"spec":{"alertmanagerConfigMatcherStrategy":{"type":"None"}}}'
    ```

### Configuring the Prometheus metrics retention period {#configure-retention}

By default, Prometheus retains metrics for ten days. During active operation, this may not be enough for incident analysis.

1. Edit the monitoring configuration:

    ```bash
    kubectl edit monitoringconfigs main
    ```

1. Edit the parameters in the `prometheus` section:

    ```yaml
    spec:
      settings:
        prometheus:
          retention: 30d
          resources:
            limits:
              cpu: "2"
              memory: 4Gi
            requests:
              cpu: 200m
              memory: 800Mi
    ```

{% note warning %}

When increasing the retention period, make sure the nodes have enough free space.

{% endnote %}

## Summary {#summary}

You have performed the initial setup of the {{ stackland-name }} cluster after installation. Here are the key takeaways to remember:

* Do not use the default `admin@stackland` account; create a personalized one.

* Configuring Policy Manager with the Restricted preset strengthens pod security control according to the Pod Security Standards.

* Enabling and configuring Secrets Store allows you to use a unified secrets store.

* Issuing trusted certificates via {{ certificate-manager-name }} and Let's Encrypt provides web services with valid TLS certificates for secure publication on the internet.

* For reliable operation, you can enable monitoring notifications about critical events and, if required, increase the Prometheus metrics retention period.
