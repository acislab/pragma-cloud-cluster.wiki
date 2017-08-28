Networking is set up on the Campus Research Network (CRN) and on PRAGMA-ENT.

All DNS entries are at acis.ufl.edu.

## Headnode

| Hardware | Device | MAC | VLAN | IP | DNS |
| --- | --- | --- | --- | ---- | --- |
| Broadcom BCM5709 | eth0 | e4:1f:13:2e:18:c4 | 1408, 1801-1808 | 10.13.42.20 | pcloud-head-int |
| Broadcom BCM5709 | eth1 | e4:1f:13:2e:18:c6 | 1407 | 128.227.246.20 | pcloud-head |
| Myricom 10g | eth2 |  |  |  | to be ENT |

## Compute nodes

| Hardware | Device | MAC | VLAN | IP | DNS |
| --- | --- | --- | --- | ---- | --- |
| Broadcom | eth0 | | | | shut |
| Broadcom | eth1 | | | | shut |
| Broadcom | eth2 | | 1408, 1801-1808 | 10.13.42.[21-24] | pcloud[1-4] |
| Broadcom | eth3 | | | | to be ENT |
