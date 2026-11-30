---
alternate:
  - href: en/overview/concepts/geo-scope.md
    type: text/markdown
    title: Markdown version
---
# Availability zones

An _availability zone_ is an infrastructure within a data center that hosts {{ yandex-cloud }}. {{ yandex-cloud }} resources are either _zonal_ (linked to an availability zone) or _global_ (not linked to any zone). For instance, [VMs](../../compute/concepts/vm.md) and [disks](../../compute/concepts/disk.md) are zonal resources. Examples of global resources: [cloud networks](../../vpc/concepts/network.md) and [buckets](../../storage/concepts/bucket.md).


Each zone is isolated from hardware and software failures that may occur in other availability zones. By deploying your applications to multiple zones at the same time, you ensure their [fault tolerance](../../architecture/fault-tolerance.md) and significantly reduce the risk of data loss.

{{ yandex-cloud }} has several availability zones located in Yandex data centers.



{% note info %}

When new availability zones appear or existing ones change location, {{ yandex-cloud }} notifies all its customers.

{% endnote %}
