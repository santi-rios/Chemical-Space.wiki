In September 2012, the first phase of the new Intel-based IBM iDataPlex supercomputer was installed at the RZG.
This first phase consists of an Intel Sandy Bridge-EP based cluster with 610 nodes and a fast InfiniBand FDR14
interconnect. The main system (a PFlop/s class system) will be installed by mid 2013.

Each Sandy Bridge compute node has 16 cores (32 logical cpus in SMT/Hyperthreading mode) and 64 GB of
main memory. 20 nodes have a main memory of 128 GB. Thus, in total there are 9792 cores with a main memory
of 40 TB and a peak performance of about 200 TFlop/s.

Additionally, there are 26 I/O nodes to serve the 5 PetaByte of disk storage.
The name of the IBM iDataPlex HPC system is Hydra.

Remote access
For security reasons, direct login to the IBM iDataPlex HPC cluster Hydra is allowed only from within the MPG
networks. Users from other locations have to login to gate.rzg.mpg.de first. Use ssh to connect to Hydra:
ssh hydra.rzg.mpg.de
You always have to provide your (Kerberos) password on the Hydra login nodes, SSH keys are not allowed.
Secure copy (scp) can be used to transfer data to or from hydra.rzg.mpg.de

