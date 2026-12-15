(reference-interconnects)=
# Public cloud high-speed interconnects

<!--
TODO:
[Amazon Web Services](https://aws.amazon.com/), [Elastic Fabric Adapter (EFA)](https://aws.amazon.com/hpc/efa/), [Supported instance types](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/efa.html#efa-instance-types), Provided by cloud, [Setup documentation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/efa-start.html)
-->

:::{csv-table}
:header: >
: Cloud, Interconnect, Instance availability, Subnet management, Deployment notes for Charmed HPC

[Microsoft Azure](https://portal.azure.com), [InfiniBand](https://learn.microsoft.com/en-us/azure/virtual-machines/setup-infiniband), [RDMA-capable instances](https://learn.microsoft.com/en-us/azure/virtual-machines/setup-infiniband#rdma-capable-instances), Provided by cloud, VMs in the same [availability set](https://learn.microsoft.com/en-us/azure/virtual-machines/availability-set-overview) have the same InfiniBand PKEY.<br><br>All units in a Juju application are deployed in the same availability set automatically.
:::