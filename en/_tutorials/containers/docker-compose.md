# Creating a VM from a {{ coi }} with multiple Docker containers

In this tutorial, you will create a VM from a [{{ coi }}](../../cos/concepts/index.md) with multiple Docker containers inside. You will use a [Docker Compose specification](../../cos/concepts/coi-specifications.md#compose-spec) to create your VM.

## Getting started {#before-you-begin}

If the Docker image you need is stored in {{ container-registry-full-name }}, create a [service account](../../iam/operations/sa/create.md) with the [container-registry.images.puller](../../container-registry/security/index.md#choosing-roles) role for the registry in question. Your {{ coi }} VM will use this account to pull the Docker image from the registry.

## Create a VM with multiple Docker containers {#docker-compose}

{% list tabs group=instructions %}

- CLI {#cli}

  {% include [cli-install](../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../_includes/default-catalogue.md) %}

  To create a VM from a {{ coi }} with multiple Docker containers:
  1. See the description of the CLI command for creating a {{ coi }} VM:

     ```bash
     yc compute instance create-with-container --help
     ```

  1. Set up a Docker container specification. Save the following data to the `docker-compose.yaml` file:

     ```yaml
     version: '3.7'
     services:
       app1:
         container_name: nginx
         image: "nginx"
         ports:
           - "80:80"
         restart: always
       app2:
         container_name: redis
         image: "redis"
         restart: always
     ```

  1. Create a VM with multiple Docker containers:

     ```bash
     yc compute instance create-with-container \
       --name my-vm \
       --zone {{ region-id }}-a \
       --ssh-key ssh-key.pub \
       --create-boot-disk size=30 \
       --network-interface subnet-name=<subnet_name>,nat-ip-version=ipv4 \
       --service-account-name <service_account_name> \
       --docker-compose-file docker-compose.yaml
     ```

     Where:
     * `--name`: VM name.
     * `--zone`: Availability zone.
     * `--ssh-key`: Path to the [public key](../../compute/operations/vm-connect/ssh.md#creating-ssh-keys) file and file name.
     * `--create-boot-disk size`: Boot disk size.

        {% include [min-disk-size](../../_includes/cos/min-disk-size.md) %}

     * `--network-interface`: VM network settings.
     * `--service-account-name`: Name of the service account you created [earlier](#before-you-begin).
     * `--docker-compose-file`: YAML file with the container specification.

     Once created, the VM will appear in the VM list under **{{ ui-key.yacloud.iam.folder.dashboard.label_compute }}** in the [management console]({{ link-console-main }}).
  1. Check the result.
     1. [Connect to the VM over SSH](../../compute/operations/vm-connect/ssh.md).
     1. View the list of running Docker containers:

        ```bash
        sudo docker ps -a
        ```

        Result:

        ```text
        CONTAINER ID  IMAGE  COMMAND                 CREATED         STATUS         PORTS               NAMES
        c79b********  nginx  "nginx -g 'daemon of…"  16 seconds ago  Up 14 seconds  0.0.0.0:80->80/tcp  nginx
        3ac5********  redis  "docker-entrypoint.s…"  2 minutes ago   Up 2 minutes   6379/tcp            redis
        ```

{% endlist %}