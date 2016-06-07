# Background

Currently we use VM template (OVA file for ESXi or BOX/vbox for VirtualBox)  to present virtual compute node. This VM template packages one PDK which is one customized Linux, optimized filesystem to decrease footprint, and it also packaged VM's configuration. Anyone who're using infraSIM compute node only has option to choose one hypervisor and then deploy VM template on top of that hypervisor. They don't have flexibility to deploy a virtual compute node inside one of their existing environment, for example, a VM with standard Ubuntu Linux installed. Here's several disadvantages of focusing on delivering and packing virtual compute node only with format of VM template:

* Unnecessary dependencies on underlying base OS and virtual machines
* VM template packaging (OVA on VMWare) tightly-coupled with particular Hypervisor; then it has less portability between different types of Hypervisor
* Tweak almost every components - storage, networking, etc in order to have it work with virtual machines of variety of configurations
* PDK – Non-standard Linux distribution - Less tool sets, utilities to develop and debug; Low efficient to introduce new features, modules


Then proposal here is to package virtual compute node as a application. We should work out a way to decouple base OS and virtual machine configuration. This application should enable users, developers to turn any one of their machines (regardless of physical or virtual one) into a virtual compute node. They could then freely to choose either Redhat or Ubuntu to use without having to get familiar with PDK. They also can configure infraSIM virtual compute node's networking and storage properties in order to mapping these devices or direct data to devices on their physical/virtual machines. For instance, they can specify which NIC of their machine the virtual BMC traffic is flowing through and specify which disk drive or disk image file in filesystem on their machine that virtal disk drives inside QEMU are mapping to. In short, this one layer that is taking care of resource mapping between virtual compute node and the OS/machine that is hosting it.



# Goals

* InfraSIM package for virtual compute node implementation. It can be installed into user existing environment - based on a standard Linux distribution.
* Virtual compute node functionalities can be tested on base OS where infrasim application is running
* Central configuration description file for Virtual compute node: processor/memory/disks/booting device/BMC personality/NIC, etc
* Control-able Standard service like, infrasim-vbmc, infrasim-vhost, infrasim-redfish, etc


# API
* InfraSIM Python package
* deb packages for QEMU and OpenIPMI
* Configuation file 


