# Creating a VM and an instance group from a {{ coi }} using {{ TF }}

To use {{ TF }} to create configurations and run a [VM](../../compute/concepts/vm.md) or an [instance group](../../compute/concepts/instance-groups/index.md) from a [{{ coi }}](../../cos/concepts/index.md), follow the steps below.

## Getting started {#before-begin}

{% include [terraform-install](../../_includes/terraform-install.md) %}

In this tutorial, we use a configuration file named `example.tf` and located in the `~/cloud-terraform` directory.

## Creating and running a VM with a COI ({{ coi }}) image {#creating-vm}

In this section, you will create:

* [Cloud network](../../vpc/concepts/network.md#network) named `sample-network`.
* [Subnet](../../vpc/concepts/network.md#subnet) named `sample-network-subnet`.
* [Security group](../../vpc/concepts/security-groups.md) named `sample-sg`.
* [Virtual machine](../../compute/concepts/vm.md) named `sample-coi-vm`.

### Create VM configuration files {#create-config-vm}

1. Describe the network resources required for the virtual machine and add these descriptions to the `example.tf` configuration file:

    ```hcl
    terraform {
      required_providers {
        yandex = {
          source = "yandex-cloud/yandex"
        }
      }
      required_version = ">= 0.13"
    }

    provider "yandex" {
      cloud_id    = local.cloud_id
      folder_id   = local.folder_id
    }

    locals {
      cloud_id    = "<cloud_ID>"
      folder_id   = "<folder_ID>"
      zone        = "<availability_zone>"
      cidr        = "<subnet_CIDR>"
    }

    # Creating a network

    resource "yandex_vpc_network" "coi-instance-network" {
      name = "sample-network"
    }

    # Creating a subnet

    resource "yandex_vpc_subnet" "coi-instance-subnet-d" {
      name           = "sample-network-subnet"
      zone           = local.zone
      network_id     = yandex_vpc_network.coi-instance-network.id
      v4_cidr_blocks = [local.cidr]
    }

    # Creating a security group

    resource "yandex_vpc_security_group" "coi-instance-sg" {
      name        = "sample-sg"
      network_id  = yandex_vpc_network.coi-instance-network.id

      ingress {
        protocol       = "TCP"
        description    = "http"
        v4_cidr_blocks = ["0.0.0.0/0"]
        port           = 80
      }

      ingress {
        protocol       = "TCP"
        description    = "https"
        v4_cidr_blocks = ["0.0.0.0/0"]
        port           = 443
      }

      ingress {
        protocol       = "TCP"
        description    = "ssh"
        v4_cidr_blocks = ["0.0.0.0/0"]
        port           = 22
      }

      egress {
        protocol       = "ANY"
        description    = "any"
        v4_cidr_blocks = ["0.0.0.0/0"]
        from_port      = 0
        to_port        = 65535
      }
    }
    ```

    Where `locals` are the local configuration variables you need to set to create the infrastructure:

    * `cloud_id` is the [ID](../../resource-manager/operations/cloud/get-id.md) of the cloud you will create the infrastructure in.
    * `folder_id` is the [ID](../../resource-manager/operations/folder/get-id.md) of the folder you will create the infrastructure in.
    * `zone` is the [availability zone](*availability_zone) you will create the infrastructure in. Here is an example: `{{ region-id }}-a`.
    * `cidr` is the [CIDR of the subnet](../../vpc/concepts/network.md#subnet) you will create the infrastructure in. Here is an example: `192.168.1.0/24`.
1. Use a {{ coi }} from the {{ yandex-cloud }} [image family](../../compute/concepts/image.md#family). Do it by adding these lines to the `example.tf` configuration file:

    ```hcl
    data "yandex_compute_image" "container-optimized-image" {
      family = "container-optimized-image"
    }
    ```
1. Describe the virtual machine by adding these lines to the `example.tf` configuration file:

    ```hcl
    resource "yandex_compute_instance" "instance-based-on-coi" {
      name        = "sample-coi-vm"
      platform_id = "standard-v3"
      zone        = local.zone

      boot_disk {
        initialize_params {
          image_id = data.yandex_compute_image.container-optimized-image.id
        }
      }
      network_interface {
        subnet_id = yandex_vpc_subnet.coi-instance-subnet-d.id
        nat = true
        security_group_ids = [yandex_vpc_security_group.coi-instance-sg.id]
      }
      resources {
        cores = 2
        memory = 2
      }
      metadata = {
        docker-container-declaration = file("${path.module}/declaration.yaml")
        user-data = file("${path.module}/cloud_config.yaml")
      }
    }
    ```

    If using a [Docker Compose specification](../../cos/concepts/coi-specifications.md#compose-spec), the `docker-container-declaration` key in `metadata` should be replaced with `docker-compose`:

    ```hcl
    metadata = {
      docker-compose = file("${path.module}/docker-compose.yaml")
      user-data = file("${path.module}/cloud_config.yaml")
    }
    ```
1. In the `~/cloud-terraform` directory, create a cloud specification file named `cloud_config.yaml`. Describe the specification in it:

    ```yaml
    #cloud-config
    ssh_pwauth: no
    users:
      - name: yc-user
        sudo: ALL=(ALL) NOPASSWD:ALL
        shell: /bin/bash
        ssh_authorized_keys:
          - "<public_SSH_key>"
    ```

    Where `ssh_authorized_keys` is the [public SSH key](../../compute/operations/vm-connect/ssh.md#creating-ssh-keys) value.
1. In the `~/cloud-terraform` directory, create a {{ coi }} specification file named `declaration.yaml`. Describe the specification in it:

    ```yaml
    spec:
      containers:
      - image: {{ registry }}/yc/demo/coi:v1
        securityContext:
          privileged: false
        stdin: false
        tty: false
    ```
1. Create a file named `output.tf` in the `~/cloud-terraform` directory to display the VM [public IP address](../../vpc/concepts/address.md#public-addresses): Add the following code to it:

    ```hcl
    output "external_ip" {
      value = yandex_compute_instance.instance-based-on-coi.network_interface.0.nat_ip_address
    }
    ```
### Create a VM from a {{ coi }} {#create-vm-coi}

Run the {{ coi }} VM using the {{ TF }} configuration.

{% list tabs group=instructions %}

- {{ TF }} {#tf}

  1. Make sure the configuration files are correct.

     1. In the command line, go to the `~/cloud-terraform` directory containing the configuration files:

        ```bash
        cd /Users/<username>/cloud-terraform
        ```
     1. Initialize {{ TF }}:

        ```bash
        terraform init
        ```
     1. Run a check using this command:

        ```bash
        terraform plan
        ```

        Result:

        ```
        data.yandex_compute_image.container-optimized-image: Reading...
        data.yandex_compute_image.container-optimized-image: Read complete after 0s [id=fd83vqe4111j********]

        Terraform used the selected providers to generate the following execution plan.
        Resource actions are indicated with the following symbols:
          + create

        Terraform will perform the following actions:
        ...
        Note: You didn't use the -out option to save this plan, so Terraform 
        can't guarantee to take exactly these actions 
        if you run "terraform apply" now.
        ```
  1. Deploy your resources in {{ yandex-cloud }}.

      1. Run this command:

          ```bash
          terraform apply
          ```

          Result:

          ```text
          data.yandex_compute_image.container-optimized-image: Reading...
          data.yandex_compute_image.container-optimized-image: Read complete after 1s [id=fd83vqe4111j********]

          Terraform used the selected providers to generate the following execution plan. 
          Resource actions are indicated with the following symbols:
            + create

          Terraform will perform the following actions:
          ...
          Do you want to perform these actions?
            Terraform will perform the actions described above.
            Only 'yes' will be accepted to approve.

            Enter a value:
          ```
      1. Confirm creating the resources. To do this, type `yes`:

          ```bash
          Enter a value: yes
          ```

          Result:

          ```text
          yandex_compute_instance.instance-based-on-coi: Creating...
          yandex_compute_instance.instance-based-on-coi: Still creating... [10s elapsed]
          yandex_compute_instance.instance-based-on-coi: Still creating... [20s elapsed]
          ...
          Apply complete! Resources: 1 added, 0 changed, 0 destroyed.

          Outputs:

          external_ip = 51.250.***.***
          ```

          This will create the required resources in the folder. The system assigns an IP address and a [host name](../../vpc/concepts/address.md#fqdn) (FQDN) to the newly created VM.
  1. Check the resources and their settings in the [management console]({{ link-console-main }}).
  1. Connect to the {{ coi }} VM.

      1. Run this command:

          ```bash
          ssh yc-user@<VM_public_IP_address>
          ```

          Result:

          ```
          The authenticity of host '<VM_public_IP_address> (<VM_public_IP_address>)' can't be established.
          ECDSA key fingerprint is SHA256:JPq....
          Are you sure you want to continue connecting (yes/no/[fingerprint])?
          ```
      1. Confirm connecting to the VM. To do this, type `yes`:

          ```bash
          Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
          ```

          Result:

          ```text
          Warning: Permanently added '178.154.***.**' (ED25519) to the list of known hosts.
          Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 5.15.0-194-generic x86_64)

          * Documentation: https://help.ubuntu.com
          ...
          Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
          applicable law.
          ```
      1. Disconnect from the VM:

          ```bash
          exit
          ```
  1. Make an HTTP request to the VM:

      ```html
      curl <VM_public_IP_address>
      ```

      Result:

      ```html
      <!DOCTYPE html>
      <html lang="en">
      <head>
        <meta http-equiv="refresh" content="3">
        <title>Yandex.Scale</title>
      </head>
      <body>
      <h1>Hello v1</h1>
      </body>
      </html>
      ```
  1. Delete the resources you created. Do it by running this command and confirming deletion:

      ```bash
      terraform destroy
      ```

      Result:

      ```text
      ...

      Destroy complete! Resources: 4 destroyed.
      ```

{% endlist %}


## Creating and running a VM with a COI ({{ coi }}) image {#creating-group}

In this section, you will create:

* [Cloud network](../../vpc/concepts/network.md#network) named `sample-network`.
* [Subnets](../../vpc/concepts/network.md#subnet) named `sample-network-subnet1` and `sample-network-subnet2`.
* [Security group](../../vpc/concepts/security-groups.md) named `sample-sg`.
* [Service account](../../iam/concepts/users/service-accounts.md) named `instance-group-sa` with assigned [roles](../../iam/concepts/access-control/roles.md) `compute.admin` and `vpc.publicAdmin`.
* [Instance group](../../compute/concepts/instance-groups/index.md) named `ig-with-coi`.

### Create the instance group configuration files {#create-config-group}

1. Save the `example.tf` configuration file to the `~/cloud-terraform` directory:

    ```hcl
    terraform {
      required_providers {
        yandex = {
          source = "yandex-cloud/yandex"
        }
      }
      required_version = ">= 0.13"
    }

    provider "yandex" {
      cloud_id    = local.cloud_id
      folder_id   = local.folder_id
    }

    locals {
      cloud_id    = "<cloud_ID>"
      folder_id   = "<folder_ID>"
      zone1       = "<availability_zone_1>"
      zone2       = "<availability_zone_2>"
      cidr1       = "<subnet_1_CIDR>"
      cidr2       = "<subnet_2_CIDR>"
    }

    # Creating a network

    resource "yandex_vpc_network" "coi-instance-network" {
      name = "sample-network"
    }

    # Creating subnets

    resource "yandex_vpc_subnet" "coi-instance-subnet1" {
      name           = "sample-network-subnet1"
      zone           = local.zone1
      network_id     = yandex_vpc_network.coi-instance-network.id
      v4_cidr_blocks = [local.cidr1]
    }

    resource "yandex_vpc_subnet" "coi-instance-subnet2" {
      name           = "sample-network-subnet2"
      zone           = local.zone2
      network_id     = yandex_vpc_network.coi-instance-network.id
      v4_cidr_blocks = [local.cidr2]
    }

    # Creating a security group

    resource "yandex_vpc_security_group" "coi-instance-sg" {
      name        = "sample-sg"
      network_id  = yandex_vpc_network.coi-instance-network.id

      ingress {
        protocol       = "TCP"
        description    = "http"
        v4_cidr_blocks = ["0.0.0.0/0"]
        port           = 80
      }

      ingress {
        protocol       = "TCP"
        description    = "https"
        v4_cidr_blocks = ["0.0.0.0/0"]
        port           = 443
      }

      ingress {
        protocol       = "TCP"
        description    = "ssh"
        v4_cidr_blocks = ["0.0.0.0/0"]
        port           = 22
      }

      egress {
        protocol       = "ANY"
        description    = "any"
        v4_cidr_blocks = ["0.0.0.0/0"]
        from_port      = 0
        to_port        = 65535
      }
    }

    # Creating a service account

    resource "yandex_iam_service_account" "ig-sa" {
      name = "instance-group-sa"
    }

    # Assigning the compute.admin and vpc.publicAdmin roles to a service account

    resource "yandex_resourcemanager_folder_iam_member" "compute-admin" {
      folder_id = local.folder_id
      role      = "compute.admin"
      member    = "serviceAccount:${yandex_iam_service_account.ig-sa.id}"
    }

    resource "yandex_resourcemanager_folder_iam_member" "vpc-public-admin" {
      folder_id = local.folder_id
      role      = "vpc.publicAdmin"
      member    = "serviceAccount:${yandex_iam_service_account.ig-sa.id}"
    }

    # Getting information about a {{ coi }} image

    data "yandex_compute_image" "container-optimized-image" {
      family = "container-optimized-image"
    }

    # Creating an instance group

    resource "yandex_compute_instance_group" "ig-with-coi" {

      depends_on = [
        yandex_resourcemanager_folder_iam_member.compute-admin
      ]

      name = "ig-with-coi"
      folder_id = local.folder_id
      service_account_id = yandex_iam_service_account.ig-sa.id
      instance_template {
        platform_id = "standard-v3"
        resources {
          memory = 2
          cores  = 2
        }
        boot_disk {
          mode = "READ_WRITE"
          initialize_params {
            image_id = data.yandex_compute_image.container-optimized-image.id
          }
        }
        network_interface {
          network_id = yandex_vpc_network.coi-instance-network.id
          subnet_ids = [yandex_vpc_subnet.coi-instance-subnet1.id,yandex_vpc_subnet.coi-instance-subnet2.id]
          security_group_ids = [yandex_vpc_security_group.coi-instance-sg.id]
          nat = true
        }
        metadata = {
          docker-container-declaration = file("${path.module}/declaration.yaml")
          user-data = file("${path.module}/cloud_config.yaml")
        }
      }
      scale_policy {
        fixed_scale {
          size = 2
        }
      }
      allocation_policy {
        zones = [local.zone1,local.zone2]
      }
      deploy_policy {
        max_unavailable = 2
        max_creating = 2
        max_expansion = 2
        max_deleting = 2
      }
    }
    ```

    Where `locals` are the local configuration variables you need to set to create the infrastructure:

    * `cloud_id` is the [ID](../../resource-manager/operations/cloud/get-id.md) of the cloud you will create the infrastructure in.
    * `folder_id` is the [ID](../../resource-manager/operations/folder/get-id.md) of the folder you will create the infrastructure in.
    * `zone1`, `zone2` are the [availability zones](*availability_zone) in which you are going to create subnets and distribute the group's VMs, e.g., `{{ region-id }}-a` and `{{ region-id }}-b`.
    * `cidr1`, `cidr2` are [CIDRs of the networks](../../vpc/concepts/network.md#subnet) the group's VMs will be in, e.g., `192.168.1.0/24` and `172.16.1.0/24`.
1. Use the `cloud_config.yaml` and `declaration.yaml` files from [{#T}](#create-config-vm).
1. Create a file named `output.tf` in the `~/cloud-terraform` directory to display the public IPs of each VM in the instance group:

    ```hcl
    output "external_ip" {
      value = [yandex_compute_instance_group.ig-with-coi.instances[*].network_interface[0].nat_ip_address]
    }
    ```

### Create an instance group from a {{ coi }}{#create-group-coi}

Run the {{ coi }} instance group using the {{ TF }} configuration.

{% list tabs group=instructions %}

- {{ TF }} {#tf}

  1. Make sure the configuration files are correct.

      1. In the command line, go to the `~/cloud-terraform` directory containing the configuration files:

          ```bash
          cd /Users/<username>/cloud-terraform
          ```
      1. Run a check using this command:

          ```bash
          terraform plan
          ```

          Result:

          ```
          data.yandex_compute_image.container-optimized-image: Reading...
          data.yandex_compute_image.container-optimized-image: Read complete after 0s [id=fd83vqe4111j********]

          Terraform used the selected providers to generate the following 
          execution plan. Resource actions are indicated with the
          following symbols:
            + create

          Terraform will perform the following actions:
          ...
          Note: You didn't use the -out option to save this plan, so Terraform can't 
          guarantee to take exactly these actions if you run "terraform apply" now.
          ```
  1. Deploy your resources in {{ yandex-cloud }}.

      1. Run this command:

          ```bash
          terraform apply
          ```

          Result:

          ```text
          data.yandex_compute_image.container-optimized-image: Reading...
          data.yandex_compute_image.container-optimized-image: Read complete after 1s [id=fd83vqe4111j********]

          Terraform used the selected providers to generate the following 
          execution plan. Resource actions are indicated with the
          following symbols:
            + create

          Terraform will perform the following actions:
          ...
          Do you want to perform these actions?
            Terraform will perform the actions described above.
            Only 'yes' will be accepted to approve.

            Enter a value:
          ```
      1. Confirm creating the resources. To do this, type `yes`:

          ```bash
          Enter a value: yes
          ```

          Result:

          ```text
          yandex_compute_instance_group.ig-with-coi: Creation complete after 1m4s [id=cl1cb44qg33q********]

          Apply complete! Resources: 8 added, 0 changed, 0 destroyed.

          Outputs:

          external_ip = [
            tolist([
              "51.250.***.***",
              "158.160.***.***",
            ]),
          ]
          ```

          This will create the required resources in the folder. The system assigns a public IP address and a [host name](../../vpc/concepts/address.md#fqdn) (FQDN) to each newly created VM.
  1. Check the resources and their settings in the [management console]({{ link-console-main }}).
  1. Connect to one of the {{ coi }} VMs.

      1. Run this command:

          ```bash
          ssh yc-user@<VM_1_public_IP_address>
          ```

          Result:

          ```
          The authenticity of host '<VM_1_public_IP_address> (<VM_1_public_IP_address>)' can't be established.
          ECDSA key fingerprint is SHA256:JPq....
          Are you sure you want to continue connecting (yes/no/[fingerprint])?
          ```
      1. Confirm connecting to the VM. To do this, type `yes`:

          ```bash
          Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
          ```

          Result:

          ```text
          Warning: Permanently added '<VM_1_public_IP_address>' (ECDSA) to the list of known hosts.
          Welcome to Ubuntu 20.04.1 LTS (GNU/Linux 5.4.0-52-generic x86_64)

          * Documentation: https://help.ubuntu.com
          ...
          Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
          applicable law.
          ```
      1. Disconnect from the VM:

          ```bash
          exit
          ```
  1. Make an HTTP request to one of the VMs in the instance group:

      ```html
      curl <VM_1_public_IP_address>
      ```

      Result:

      ```html
      <!DOCTYPE html>
      <html lang="en">
      <head>
        <meta http-equiv="refresh" content="3">
        <title>Yandex.Scale</title>
      </head>
      <body>
      <h1>Hello v1</h1>
      </body>
      </html>
      ```
  1. Delete the resources you created. Do it by running this command and confirming deletion:

      ```bash
      terraform destroy
      ```

      Result:

      ```text
      ...

      Destroy complete! Resources: 8 destroyed.
      ```

{% endlist %}

[*availability_zone]: {% include [availability-zone](../../_popups/availability-zone.md) %}