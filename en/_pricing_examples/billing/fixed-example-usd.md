VM cost calculation for fixed-rate billing:

> 720 × (4 × {{ sku|USD|compute.vm.cpu.c100.v3|string }} + 16 × {{ sku|USD|compute.vm.ram.v3|string }}) = {% calc [currency=USD] 720 × (4 × {{ sku|USD|compute.vm.cpu.c100.v3|number }} + 16 × {{ sku|USD|compute.vm.ram.v3|number }}) %}

Where:
* 720: Number of hours in 30 days.
* 4: Number of 100% vCPUs.
* {{ sku|USD|compute.vm.cpu.c100.v3|string }}: Cost of using 100% vCPU per hour.
* 16: Amount of RAM (GB).
* {{ sku|USD|compute.vm.ram.v3|string }}: Cost of using 1 GB of RAM per hour.

{% include [disk-example-usd](../../_pricing_examples/billing/disk-example-usd.md) %}

> Total: {% calc [currency=USD] 720 × (4 × {{ sku|USD|compute.vm.cpu.c100.v3|number }} + 16 × {{ sku|USD|compute.vm.ram.v3|number }}) + 720 × 100 × {{ sku|USD|compute.filesystem.ssd.v1|number }} %}, cost of using a VM with 4 × 100% vCPU and 16 GB of RAM for 30 days, including disk usage.