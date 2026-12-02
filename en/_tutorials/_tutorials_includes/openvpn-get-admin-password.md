The `openvpn` user with administrator privileges was created on the `OpenVPN` server in advance. The password is generated automatically when you create a [VM](../../compute/concepts/vm.md).

Get the password in [the serial port output](../../compute/operations/vm-info/get-serial-port-output.md). The password will be displayed in the following strings:

```text
Admin URL: https://<IP_address>:943/admin/
Username: openvpn
Password: <password>
```

The `Password` string specifies the password for the `openvpn` user.

For the first login to the administrative panel, use the `openvpn` username and the password you received.

{% note info %}

In the image from {{ marketplace-full-name }}, a redirect from port 443 to port 943 is configured, so the panels are accessible at addresses without a port.

{% endnote %}

If you do not get the password after [launching the VPN server](#create-vpn-server) for the first time, you need to re-create the VM running [OpenVPN Access Server](/marketplace/products/yc/openvpn-access-server). The password will not display when reboot.