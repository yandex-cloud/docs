
The `baremetal.user` role allows you to use [virtual routing and forwarding (VRF) segments](../../baremetal/concepts/private-network.md#vrf-segment) and view information about {{ baremetal-full-name }} resources.

For example, you can use a VRF segment when creating a peering. Creating the peering itself requires permissions in {{ cr-name }}.

Users with this role can view information about:

* [Servers](../../baremetal/concepts/servers.md) and their [configurations](../../baremetal/concepts/server-configurations.md).
* [Private subnets](../../baremetal/concepts/private-network.md#private-subnet) and VRF segments.
* Uploaded server OS images.
* {{ baremetal-name }} [quotas](../../baremetal/concepts/limits.md#baremetal-quotas).
* The relevant [folder](../../resource-manager/concepts/resources-hierarchy.md#folder).

This role includes the `baremetal.viewer` permissions.
