The hardware for this cluster consists of (1) IBM 2U head node and (4) Dell blades:

| Name | Model  | CPU  | RAM  | Disk  | SN |
|---|---|---|---|---|---|
| pcloud-head  | IBM x3650 M2  | (2)   | 64 GB  | (2) 73, (6) 500  | 06H2087 |
| plcoud1  | Dell M610  | (2) X5650  | 48 GB  | (1) 500  | 65HMQN1 |
| plcoud2  | Dell M610  | (2) X5650  | 48 GB  | (1) 500  | 85HMQN1 |
| plcoud3  | Dell M610  | (2) X5650  | 48 GB  | (1) 500  | C5HMQN1 |
| plcoud4  | Dell M610  | (2) X5650  | 48 GB  | (1) 500  | H5HMQN1 |

pcloud-head 73 GB disks are mirrored and the (6) 500 GB disks are passed through individually to the OS.

The switch gear for this cluster is:

- 1g ports public: Force10 C150
- 1g ports private: Dell M6220
- 1g and 10g ENT ports: Pica 3295
