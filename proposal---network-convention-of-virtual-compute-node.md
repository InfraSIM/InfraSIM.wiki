# Background
  Currently implementation has so many assumptions and lack of flexibility for people to use:
* Most node assumes that BMC/Node are sharing one NIC - BMC traffic, DHCP, TFTP/PXE are flowing through one shared NIC
* Only vRinjin has 2 separate NICs - one for BMC (RMM port) and the other for NIC attaching to control network for purpose of DHCP, TFTP/PXE, etc.


One challenge recently met is in scenario of using vagrant/virtualbox to deploy virtual node, vagrant requires first NIC of vBMC has to be set as NAT because vagrantssh is leveraging this NIC to do configuration stuff.

What we ultimate wanted is to come out one network/NIC convention for all virtual compute nodes.

# Goal
  Below is network/NIC convention we proposed for virtual compute node:

 * 1st NIC is used for virtual node administration (Vagrant NAT, intentions of infraSIM to dial into vBMC console, etc)
 * 2nd NIC is used for BMC access - OBM of RackHD, IPMI traffic - attached to vBMC/LanServ
 * 3rd NIC is used for Node control/provision - DHCP, TFTP/PXE - attached to QEMU VM; it is first NIC of QEMU VM
 * 4th and all other NICs are used for attaching to data network and are all part of QEMU VM

NIC names in vBMC perspective:
* 1st NIC and 2nd NIC are exclusively used by vBMC and only 2nd NIC is for BMC/IPMI traffic;
* 3rd and 4th are attached to QEMU VM;

NIC names in QEMU VM perspective:
* Bind to 3rd and 4th and above NICs for its purpose; it can boot/PXE from 3rd (vBMC view) NIC;

NIC naming convention - proposal
Update udev rule in vBMC VM so that start script of QEMU can easily bind to them.
1. eth_admin
2. eth0
3. eth1
4. eth2

# API


# Discussions