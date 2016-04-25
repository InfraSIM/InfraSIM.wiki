# Background
  Currently, for every single virtual compute node, there're one vBMC instance and one QEMU VM. For redfish support recently added, simply we placed one flask framework and related logic to simulate redfish service.

Disadvantages:
* One server node fully consumes one wrapping VM which makes multiple-node-chassis design is not straightforward; many details are hard to simulate because of this. Examples are shared power/cooling/static catalog data.
* Not able to simulate newer platform - HP moonshot where there're multiple nodes being managed through 1 redfish instance

# Goals
* One wrapping VM is able to contains multiple BMC instances and multiple QEMU VMs
* Sort out network - between wrapping VMs and beween individual QEMU VM and individual BMC instance
* Docker container is possible way to host a pair of vBMC and QEMU VM


# API


# Discussions
Questions:
* For platforms, for instance HP moonshot, are BMC and redfish existing altogether? is there one BMC instance (manager in redfish terminology) for one single node and through redfish, all nodes can be managed?
* Does PDK support Docker?
* IP namespace technology need to investigated to re-organize network inside wrapping VM
* Will RackHD manage virtual machines as well as physical machine