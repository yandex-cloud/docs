```hcl
# Объявление переменных

variable "folder_id" {
  type = string
}

variable "domain_name" {
  type = string
}

variable "subdomain_name" {
  type = string
}

variable "bucket_name" {
  type = string
}

variable "secure_key" {
  type = string
}

variable "ssh_key_path" {
  type = string
}

variable "index_file_path" {
  type = string
}

variable "content_file_path" {
  type = string
}

locals {
  availability_zone = "{{ region-id }}-e"
  sa_name           = "my-service-account"
  network_name      = "webserver-network"
  subnet_name       = "webserver-subnet-{{ region-id }}-e"
  sg_name           = "webserver-sg"
  vm_name           = "mywebserver"
  domain_zone_name  = "my-domain-zone"
  cert_name         = "mymanagedcert"
  origin_gp_name    = "my-origin-group"
}

# Настройка провайдера

terraform {
  required_providers {
    yandex = {
      source = "yandex-cloud/yandex"
    }
  }
  required_version = ">= 0.13"
}

provider "yandex" {
  folder_id = var.folder_id
}

# Получение образа LAMP

data "yandex_compute_image" "lamp" {
  family    = "lamp"
  folder_id = "standard-images"
}

# Создание сервисного аккаунта

resource "yandex_iam_service_account" "ig-sa" {
  name = local.sa_name
}

# Назначение роли сервисному аккаунту

resource "yandex_resourcemanager_folder_iam_member" "storage-editor" {
  folder_id = var.folder_id
  role      = "storage.editor"
  member    = "serviceAccount:${yandex_iam_service_account.ig-sa.id}"
}

# Создание статического ключа доступа для СА

resource "yandex_iam_service_account_static_access_key" "sa-static-key" {
  service_account_id = yandex_iam_service_account.ig-sa.id
}

# Создание сети

resource "yandex_vpc_network" "webserver-network" {
  name = local.network_name
}

# Создание подсети

resource "yandex_vpc_subnet" "webserver-subnet-e" {
  name           = local.subnet_name
  zone           = local.availability_zone
  network_id     = yandex_vpc_network.webserver-network.id
  v4_cidr_blocks = ["192.168.1.0/24"]
}

# Создание группы безопасности

resource "yandex_vpc_security_group" "webserver-sg" {
  name       = local.sg_name
  network_id = yandex_vpc_network.webserver-network.id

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

# Загрузочный диск ВМ

resource "yandex_compute_disk" "boot-disk" {
  type     = "network-ssd"
  zone     = local.availability_zone
  size     = 20
  image_id = data.yandex_compute_image.lamp.id

  lifecycle {
    ignore_changes = [image_id]
  }
}

# Создание ВМ

resource "yandex_compute_instance" "mywebserver" {
  name        = local.vm_name
  platform_id = "standard-v2"
  zone        = local.availability_zone

  resources {
    cores  = "2"
    memory = "2"
  }

  boot_disk {
    disk_id = yandex_compute_disk.boot-disk.id
  }

  network_interface {
    subnet_id          = yandex_vpc_subnet.webserver-subnet-e.id
    nat                = true
    security_group_ids = ["${yandex_vpc_security_group.webserver-sg.id}"]
  }

  metadata = {
    user-data = "#cloud-config\nusers:\n  - name: yc-user\n    groups: sudo\n    shell: /bin/bash\n    sudo: 'ALL=(ALL) NOPASSWD:ALL'\n    ssh_authorized_keys:\n      - ${file("${var.ssh_key_path}")}"
  }
}

# Создание публичной DNS-зоны

resource "yandex_dns_zone" "my-domain-zone" {
  name   = local.domain_zone_name
  zone   = "${var.domain_name}."
  public = true
}

# Создание ресурсной A-записи для веб-сервера

# Сохраняем адрес из первой версии манифеста. В rsА1 используется кириллическая «А».
resource "yandex_dns_recordset" "rsА1" {
  zone_id = yandex_dns_zone.my-domain-zone.id
  name    = yandex_dns_zone.my-domain-zone.zone
  type    = "A"
  ttl     = 600
  data    = ["${yandex_compute_instance.mywebserver.network_interface.0.nat_ip_address}"]
}

# Добавление сертификата Let's Encrypt

resource "yandex_cm_certificate" "le-certificate" {
  name    = local.cert_name
  domains = [var.domain_name, "${var.subdomain_name}.${var.domain_name}"]

  managed {
    challenge_type  = "DNS_CNAME"
    challenge_count = 2
  }
}

# Создание CNAME-записей для валидации доменов при выпуске сертификата

resource "yandex_dns_recordset" "validation-record" {
  count   = yandex_cm_certificate.le-certificate.managed[0].challenge_count
  zone_id = yandex_dns_zone.my-domain-zone.id
  name    = yandex_cm_certificate.le-certificate.challenges[count.index].dns_name
  type    = yandex_cm_certificate.le-certificate.challenges[count.index].dns_type
  ttl     = 600
  data    = [yandex_cm_certificate.le-certificate.challenges[count.index].dns_value]
}

# Ожидание валидации доменов и выпуска сертификата Let's Encrypt

data "yandex_cm_certificate" "example-com" {
  depends_on      = [yandex_dns_recordset.validation-record]
  certificate_id  = yandex_cm_certificate.le-certificate.id
  wait_validation = true
}

# Создание бакета

resource "yandex_storage_bucket" "cdn-source" {
  depends_on = [yandex_resourcemanager_folder_iam_member.storage-editor]

  access_key = yandex_iam_service_account_static_access_key.sa-static-key.access_key
  secret_key = yandex_iam_service_account_static_access_key.sa-static-key.secret_key
  bucket     = var.bucket_name
  max_size   = 1073741824

  # Хостинг требует обоих разрешений. Файлы загружаются только после применения политики.
  anonymous_access_flags {
    read = true
    list = true
  }

  website {
    index_document = "index.html"
  }
}

# Сервисный аккаунт управляет политикой только этого бакета.

resource "yandex_storage_bucket_iam_binding" "policy-configurer" {
  bucket  = yandex_storage_bucket.cdn-source.bucket
  role    = "storage.configurer"
  members = ["serviceAccount:${yandex_iam_service_account.ig-sa.id}"]
}

# Создание политики доступа для бакета

resource "yandex_storage_bucket_policy" "cdn-access-policy" {
  depends_on = [yandex_storage_bucket_iam_binding.policy-configurer]

  access_key = yandex_iam_service_account_static_access_key.sa-static-key.access_key
  secret_key = yandex_iam_service_account_static_access_key.sa-static-key.secret_key
  bucket     = yandex_storage_bucket.cdn-source.bucket

  policy = jsonencode({
    Version = "2012-10-17"
    Id      = "cdn-access-policy"
    Statement = [
      {
        Sid       = "allow-cdn-shielding"
        Effect    = "Allow"
        Principal = "*"
        Action = [
          "s3:ListBucket",
          "s3:GetObject",
        ]
        Resource = [
          "arn:aws:s3:::${var.bucket_name}/*",
          "arn:aws:s3:::${var.bucket_name}",
        ]
        Condition = {
          IpAddress = {
            "yc:originip" = [
              "188.72.110.0/24",
              "188.72.111.0/24",
            ]
          }
        }
      },
      {
        Sid    = "allow-terraform"
        Effect = "Allow"
        Principal = {
          CanonicalUser = yandex_iam_service_account.ig-sa.id
        }
        # Провайдер читает настройки бакета и метки объектов, а при удалении запрашивает версии.
        # Ограничиваем правило одним аккаунтом, бакетом и двумя ключами объектов.
        Action = "s3:*"
        Resource = [
          "arn:aws:s3:::${var.bucket_name}",
          "arn:aws:s3:::${var.bucket_name}/${var.index_file_path}",
          "arn:aws:s3:::${var.bucket_name}/${var.content_file_path}",
        ]
      },
      {
        Sid       = "allow-console-access"
        Effect    = "Allow"
        Principal = "*"
        Action    = "*"
        Resource = [
          "arn:aws:s3:::${var.bucket_name}/*",
          "arn:aws:s3:::${var.bucket_name}",
        ]
        Condition = {
          Bool = {
            "aws:PrincipalIsAWSService" = "true"
          }
        }
      },
    ]
  })
}

# Загрузка в бакет главной страницы веб-сайта

resource "yandex_storage_object" "index-object" {
  depends_on = [yandex_storage_bucket_policy.cdn-access-policy]

  access_key = yandex_iam_service_account_static_access_key.sa-static-key.access_key
  secret_key = yandex_iam_service_account_static_access_key.sa-static-key.secret_key
  bucket     = yandex_storage_bucket.cdn-source.bucket
  acl        = "private"
  key        = var.index_file_path
  source     = var.index_file_path
}

# Загрузка в бакет файла с тестовым контентом

resource "yandex_storage_object" "content-object" {
  depends_on = [yandex_storage_bucket_policy.cdn-access-policy]

  access_key = yandex_iam_service_account_static_access_key.sa-static-key.access_key
  secret_key = yandex_iam_service_account_static_access_key.sa-static-key.secret_key
  bucket     = yandex_storage_bucket.cdn-source.bucket
  acl        = "private"
  key        = var.content_file_path
  source     = var.content_file_path
}

# Создание группы источников CDN

resource "yandex_cdn_origin_group" "my-origin-group" {
  depends_on = [
    yandex_storage_object.index-object,
    yandex_storage_object.content-object,
  ]

  name = local.origin_gp_name
  origin {
    source = "${var.bucket_name}.{{ s3-web-host }}"
  }
}

# Создание CDN-ресурса

resource "yandex_cdn_resource" "my-resource" {
  cname           = "${var.subdomain_name}.${var.domain_name}"
  active          = true
  origin_protocol = "match"
  origin_group_id = yandex_cdn_origin_group.my-origin-group.id
  shielding       = "1"
  ssl_certificate {
    type                   = "certificate_manager"
    certificate_manager_id = data.yandex_cm_certificate.example-com.id
  }
  options {
    custom_host_header    = "${var.bucket_name}.{{ s3-web-host }}"
    secure_key            = var.secure_key
    enable_ip_url_signing = true
  }
}

# Создание CNAME-записи для CDN-ресурса

resource "yandex_dns_recordset" "cdn-cname" {
  zone_id = yandex_dns_zone.my-domain-zone.id
  name    = "${yandex_cdn_resource.my-resource.cname}."
  type    = "CNAME"
  ttl     = 600
  data    = [yandex_cdn_resource.my-resource.provider_cname]
}

output "cdn_validation_notice" {
  value = <<-EOT
    Cloud CDN validates the resource configuration before applying it.
    If terraform apply fails with FailedPrecondition and the message
    "resource version has not passed config validation", do not retry yet.

    1. Open the CDN resource in the management console. Wait for validation
       to finish. Verify that Cloud CDN applied the configuration without
       errors and that origin shielding is active.
    2. Run terraform plan to see which changes are still needed.
    3. If the CDN resource is configured correctly and Terraform plans to
       replace it only because it is tainted, remove the taint from
       Terraform state and review the plan again.
         terraform untaint yandex_cdn_resource.my-resource
         terraform plan
  EOT
}
```
