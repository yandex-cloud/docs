VM cost calculation:

> 20 × (4 × {{ sku|USD|compute.vm.cpu.c100.v3|string }} + 16 × {{ sku|USD|compute.vm.ram.v3|string }}) = {% calc [currency=USD] 20 × (4 × {{ sku|USD|compute.vm.cpu.c100.v3|number }} + 16 × {{ sku|USD|compute.vm.ram.v3|number }}) %}

Where:
* 20: Data processing time, in hours.
* 4: Number of 100% vCPUs.
* {{ sku|USD|compute.vm.cpu.c100.v3|string }}: Cost of using 100% vCPU per hour.
* 16: Amount of RAM (GB).
* {{ sku|USD|compute.vm.ram.v3|string }}: Cost of using 1 GB of RAM per hour.
