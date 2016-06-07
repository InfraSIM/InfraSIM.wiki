# Important note:
* Enabling VHV (Virtual Hardware-Assisted Virtualization)
Login to the ESXi server through SSH and echo by issuing the “vhv.enable = “TRUE”” command to the /etc/vmware/config file. This command enables nested ESXi and other hypervisors in vSphere 5.1 or higher version. This step only needs to be done once by using the command: echo ‘vhv.enable = “TRUE”’ >> /etc/vmware/config.

* Promiscuous Mode
Set Promiscuous Mode to Accept and tick Override. To do this, open the Configuration tab and select Networking. Then click Properties of the vSwitch, choose port group, edit, security, tick the checkbox to override setting and select Accept.

Reference to for everything else: https://infrasim.readthedocs.io/en/latest/userguide.html#setup-infrasim-on-esxi 