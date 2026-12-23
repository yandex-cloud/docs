
The `cloud-router.editor` role enables managing routing instances, routing policies, IP prefix sets, and BGP community sets, as well as viewing info on {{ cr-name }} resources.

Users with this role can:
* View info on [routing instances](../../cloud-router/concepts/routing-instance.md), as well as create, modify, and delete them.
* Add, modify, and remove [cloud subnet](../../vpc/concepts/network.md#subnet) [IP prefixes](../../cloud-router/concepts/announces.md) in routing instances.
* View, create, update, and delete routing policies, IP prefix sets, and BGP community sets, and move these resources between folders.
* View info on {{ cr-name }} quotas.
* View info on the relevant [cloud](../../resource-manager/concepts/resources-hierarchy.md#cloud).
* View information on the relevant [folder](../../resource-manager/concepts/resources-hierarchy.md#folder).

This role includes the permissions of the `cloud-router.prefixEditor` and `cloud-router.policyEditor` roles.