The maximum load a resource unit can handle depends on its size. The service counts both inbound and outbound traffic.

#|
|| **Resource unit size** | **Requests per second (RPS)** | **Concurrently active connections** | **New connections per second** | **Traffic, MB/s (Mbit/s)** ||
|| Standard | 1,000 | 4,000 | 300 | 22 (176) ||
|| L (large) | 2,000 | 6,000 | 450 | 44 (352) ||
|| XL (xlarge) | 2,000 | 8,000 | 600 | 44 (352) ||
|| XXL (xxlarge) | 4,000 | 12,000 | 900 | 88 (704) ||
|#

The system automatically scales the resource unit group based on the load balancer node’s external workload. The system calculates the group size to ensure resource unit utilization remains below specified thresholds.
