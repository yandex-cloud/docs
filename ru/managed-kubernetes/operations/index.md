---
title: Инструкции по работе с {{ managed-k8s-full-name }}
description: 'В разделе собраны пошаговые инструкции по работе с {{ managed-k8s-name }}: подключение к кластеру, работа с постоянными томами, управление группой узлов и кластером {{ k8s }}.'
alternate:
  - href: ru/managed-kubernetes/operations/index.md
    type: text/markdown
    title: Markdown version
---

# Пошаговые инструкции для {{ managed-k8s-name }}

* [{#T}](node-connect-ssh.md)
* [{#T}](node-connect-oslogin.md)
* [{#T}](update-kubernetes.md)
* [{#T}](autoscale.md)
* [{#T}](apply-tf-provider.md)
* [{#T}](apply-helm-provider.md)
* [{#T}](private-registries.md)

## Подключение к кластеру {#cluster-connect}

* [{#T}](connect/index.md)
* [{#T}](connect/security-groups.md)
* [{#T}](connect/create-static-conf.md)

## Установка приложений из {{ marketplace-full-name }} {#marketplace}

* [{#T}](applications/marketplace.md)
* [{#T}](applications/bitrix.md)
* [{#T}](applications/argo-cd.md)
* [{#T}](applications/chaos-mesh.md)
* [{#T}](applications/cert-manager-cloud-dns.md)
* [{#T}](applications/csi-s3.md)
* [{#T}](applications/crossplane.md)
* [{#T}](applications/external-secrets-operator.md)
* [{#T}](applications/externaldns.md)
* [{#T}](applications/filebeat-oss.md)
* [{#T}](applications/fluentbit.md)
* [{#T}](applications/gatekeeper.md)
* [{#T}](applications/gateway-api.md)
* [{#T}](applications/gitlab-agent.md)
* [{#T}](applications/gitlab-runner.md)
* [{#T}](applications/gwin-quickstart.md)
* [{#T}](applications/gwin-upgrade.md)
* [{#T}](applications/hashicorp-vault.md)
* [{#T}](applications/alb-ingress-controller.md)
* [{#T}](applications/upgrade-alb-ingress-controller.md)
* [{#T}](applications/istio.md)
* [{#T}](applications/keda.md)
* [{#T}](applications/kubernetes-node-remediation.md)
* [{#T}](applications/kyverno.md)
* [{#T}](applications/loki.md)
* [{#T}](applications/metrics-provider.md)
* [{#T}](applications/node-local-dns.md)
* [{#T}](applications/node-sitter.md)
* [{#T}](applications/prometheus-operator.md)
* [{#T}](applications/thumbor.md)
* [{#T}](applications/velero-yc-csi.md)

## Сетевые сценарии {#network-scenarios}

* [{#T}](create-load-balancer.md)
* [{#T}](configure-load-balancer-target-groups.md)
* [{#T}](calico.md)
* [{#T}](cilium.md)
* [{#T}](cilium-node-local-dns.md)

## Работа с постоянными томами {#persistent-volumes}

* [{#T}](volumes/dynamic-create-pv.md)
* [{#T}](volumes/filesystem-pv.md)
* [{#T}](volumes/static-create-pv.md)
* [{#T}](volumes/manage-storage-class.md)
* [{#T}](volumes/encrypted-disks.md)
* [{#T}](volumes/volume-expansion.md)
* [{#T}](volumes/mode-block.md)
* [{#T}](volumes/s3-csi-integration.md)

## Управление кластером {{ managed-k8s-name }} {#kubernetes-cluster}

* [{#T}](kubernetes-cluster/kubernetes-cluster-list.md)
* [{#T}](kubernetes-cluster/kubernetes-cluster-operation-logs.md)
* [{#T}](kubernetes-cluster/kubernetes-cluster-create.md)
* [{#T}](kubernetes-cluster/kubernetes-cluster-update.md)
* [{#T}](network/manage-ip-masq-agent.md)
* [{#T}](kubernetes-cluster/kubernetes-cluster-access.md)
* [{#T}](kubernetes-cluster/kubernetes-cluster-wlif-integration.md)
* [{#T}](kubernetes-cluster/kubernetes-cluster-configuration-list.md)
* [{#T}](kubernetes-cluster/kubernetes-cluster-get-stats.md)
* [{#T}](kubernetes-cluster/kubernetes-cluster-delete.md)

## Управление группой узлов {#node-group}

* [{#T}](node-group/node-group-list.md)
* [{#T}](node-group/node-group-create.md)
* [{#T}](node-group/node-group-create-in-instance-pool.md)
* [{#T}](node-group/node-group-gpu-maintenance.md)
* [{#T}](node-connect-ssh.md)
* [{#T}](node-connect-oslogin.md)
* [{#T}](autoscale.md)
* [{#T}](node-group/node-group-update.md)
* [{#T}](node-group/node-label-management.md)
* [{#T}](node-group/node-group-delete.md)


## Работа с внешними узлами {#external-nodes}

* [{#T}](external-nodes-connect.md)
* [{#T}](external-nodes-connect-wireguard.md)
* [{#T}](external-nodes-connect-ipsec.md)
* [{#T}](bms-server-connect.md)

## Работа с группой узлов {{ baremetal-name }} {#baremetal-node-group}

* [{#T}](baremetal-group/create-baremetal.md)
* [{#T}](baremetal-group/update-baremetal.md)
* [{#T}](baremetal-group/delete-baremetal.md)

## Работа с объектами {{ k8s }} из консоли управления {#kubernetes-console}

* [{#T}](kubernetes-console/pod-terminal.md)
* [{#T}](kubernetes-console/nodes.md)
* [{#T}](kubernetes-console/workloads.md)
* [{#T}](kubernetes-console/storage.md)
* [{#T}](kubernetes-console/network.md)
* [{#T}](kubernetes-console/configuration.md)
* [{#T}](kubernetes-console/access.md)
* [{#T}](kubernetes-cluster/kubernetes-cluster-namespace-create.md)