{% note warning %}

We do not recommend creating a [{{ network-load-balancer-short-name }}](../../network-load-balancer/quickstart.md) (NLB) manually for cluster access. The load balancer that is automatically created during cluster deployment has a critically important proxy configuration. Without this configuration, the NLB will block traffic to the handler ports, resulting in loss of access to the cluster.

{% endnote %}

For {{ websql-name }}, connecting through an internal load balancer is not supported in the management console. Use a direct connection to the database via the [host FQDN]({{ balancer.fqdn-ref }}): it remains available when the load balancer is enabled.

A separate proxy service based on [{{ balancer.proxy.name }}]({{ balancer.proxy.ref }}) is used to analyze the state and load of hosts. The proxy service is deployed on each host the following functions:

* Monitoring host availability.
* Checking replica lag.
* Verifying host role.

The load balancer provides several special ports for target connections:

#|
|| **Port** | **Target connection** ||
|| {{ balancer.port.master }} | Master host ||
|| {{ balancer.port.replicas }} | All replicas ||
|| {{ balancer.port.non-delayed-replicas }} | Replicas lagging less than the predefined value ||
|| {{ balancer.port.cascade-replicas }} | Cascade replicas ||
|#

Traffic from each open port of the load balancer is directed to the proxy service and then distributed to target connections depending on the port number.

For example, to distribute read requests only among replicas with a lag of no more than 30 seconds:
  
1. Create a cluster with the load balancer enabled and specify a replica lag value of 30 seconds in the `{{ balancer.port.non-delayed-replicas }}` port settings.
1. Specify the database connection string with the load balancer FQDN and port `{{ balancer.port.non-delayed-replicas }}` in your application settings.
