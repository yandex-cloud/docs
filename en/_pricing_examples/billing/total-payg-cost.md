



> Total: {% calc [currency=USD] 20 × (4 × {{ sku|USD|compute.vm.cpu.c100.v3|number }} + 16 × {{ sku|USD|compute.vm.ram.v3|number }}) + 720 × 100 × {{ sku|USD|compute.filesystem.ssd.v1|number }} %}, cost of using a VM with 4 × 100% vCPUs and 16 GB of RAM for 20 hours, including disk usage.

