### The GERDA network in the INFN computing cloud AreaPadovana
**`gerda-master`** is the master node virtual machine (vm) that has life/death power on the slave instances (via the [elastiq](https://github.com/dberzano/elastiq) daemon) (`i-<vm_id>`) and distributes the jobs over the network (via [HTCondor](https://research.cs.wisc.edu/htcondor/)).

**`nfs+docker-server`** a vm which acts as a nfs-server and docker-hub for the network

**`i-<vm_id>`** slave vms controlled by the master node