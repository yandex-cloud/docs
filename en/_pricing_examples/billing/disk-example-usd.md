Disk usage cost calculation:

> 720 × 100 × {{ sku|USD|compute.filesystem.ssd.v1|string }} = {% calc [currency=USD] 720 × 100 × {{ sku|USD|compute.filesystem.ssd.v1|number }} %}

Where:
* 720: Number of hours in 30 days.
* 100: Disk size in GB.
* {{ sku|USD|compute.filesystem.ssd.v1|string }}: Cost of using 1 GB of disk per hour.