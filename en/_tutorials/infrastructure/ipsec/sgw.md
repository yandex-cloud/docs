Main features of the solution:

* Developed as a {{ TF }} module.
* strongSwan in a Docker container.
* strongSwan [Route-based VPN](https://docs.strongswan.org/docs/5.9/features/routeBasedVpn.html): An `ipsec0` XFRM interface is created in the VM, through which traffic is routed into the IPsec tunnel using the standard `ip route` Linux command.
* Generation of configuration files for [network equipment](https://github.com/yandex-cloud-examples/yc-site-to-site-vpn-with-ipsec-strongswan/tree/main/samples), such as Cisco IOS-XE and Mikrotik CHR.

Deploying the solution in the cloud will result in creating the following:

* A separate subnet for the YC-SGW security gateway VM.
* A routing table with routes to the remote subnets, which is associated with the protected subnets.
* A YC-SGW VM from a pre-prepared image, with a public static IP address and a security group.
* A configuration file for coordinated configuration of the security gateway on the data center side.

Deployment requires {{ TF }} version 0.13 or higher and the {{ yandex-cloud }} provider version 0.89.0 or higher.

Learn more about the SGW solution in [this GitHub repository](https://github.com/yandex-cloud-examples/yc-site-to-site-vpn-with-ipsec-strongswan).