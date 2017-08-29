The hardware for this cluster consists of (1) IBM 2U head node and (4) Dell blades:

| Name | Model  | CPU  | RAM  | Disk  | SN |
|---|---|---|---|---|---|
| pcloud-head  | IBM x3650 M2  | (2)   | 64 GB  | (6) 500  | 06H2087 |
| plcoud1  | Dell M610  | (2) X5650  | 48 GB  | (1) 500  | 65HMQN1 |
| plcoud2  | Dell M610  | (2) X5650  | 48 GB  | (1) 500  | 85HMQN1 |
| plcoud3  | Dell M610  | (2) X5650  | 48 GB  | (1) 500  | C5HMQN1 |
| plcoud4  | Dell M610  | (2) X5650  | 48 GB  | (1) 500  | H5HMQN1 |

pcloud-head disks are configured in a raid-10 array on the LSI controller with ~1.4 TB of space available.

The switch gear for this cluster is:

- 1g ports public: Force10 C150
- 1g ports private: Dell Switch
- 1g and 10g ENT ports: Pica 3295
