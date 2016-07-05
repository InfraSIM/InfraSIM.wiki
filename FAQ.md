### Why did EMC develop InfraSIM? 

  InfraSIM is developed to solve the challenges of cost, time to market, lacking of flexibility and low automation level when working with bare-metal infrastructure. InfraSIM allows you to deploy virtualized infrastructures consisting of simulated servers, storage devices, switches and smart PDUs (Power Distribution Units). You can use it to create development and test environments that simulate the physical environment where your product will eventually be deployed.

### Did EMC organically develop it or was the technology acquired through acquisition? 

       EMC leveraged QEMU, OpenIPMI among others open source projects to develop the InfraSIM and it is the open source project hosted at Github.com. 

### Why did EMC open source InfraSIM?

     The Free Software Foundation said it best when they said, - “To use free software is to make a political and ethical choice asserting the right to learn, and share what we learn with others. Free software has become the foundation of a learning society where we share our knowledge in a way that others can build upon and enjoy.” - www.fsf.org 
        
### What license will InfraSIM be under?
       InfraSIM is open source under the Apache License, v2.0.

### How will the open source project be governed? 

     InfraSIM has a governance committee in place to approve the roadmap and the priority of the issues and requirements.

### How often will EMC contribute to InfraSIM? 

       EMC has a dedicated team of developers who will make regular contribution to the InfraSIM open source project. This core team is also responsible for managing the pull requests from the community and fostering community level support.   

### Are there similar tools available in the industry? 

     Existing virtualization technologies or tools are not sufficient. There’s no similar solution like InfraSIM that can support datacenter scale simulation. 
 
### Is this new technology that is solving a problem in the industry

      InfraSIM is the combination of simulation and virtualization technology. It leverages QEMU, KVM, VirtualBox etc to solve the datacenter level challenge for test.

### What are some of the Use Cases it solves today? 

     InfraSIM is being used in open source project of RackHD™ for scale testing by simulating a virtual infrastructure with many nodes. It is also used to validate RackHD™ functionalities. 
       Please refer to use cases at:  http://infrasim.readthedocs.io/en/latest/overview.html#infrasim-use-cases 

### Do you have a publicly available roadmap? 

       InfraSIM Wiki in Github.com contains roadmap items. Please refer to https://github.com/InfraSIM/InfraSIM/wiki  
         
### Will InfraSIM provide a continuous integration environment?

         InfraSIM will make its continuous integration test environment public. It is currently using a Jenkins CI and smoke test environment behind the EMC firewall.

### What are the minimum hardware requirements to support InfraSIM? 

          Normal laptop or desktop in market is good to run InfraSIM. For engineer who wants to demo the InfraSIM, we recommend the hardware technical minimum requirements: Memory 4G, CPU single socket with two cores, Storage 8GB drive. To deploy the InfraSIM virtual node on laptop or desktop, please refer to  https://infrasim.readthedocs.io/en/latest/gettingstart.html#deploy-one-virtual-compute-node 
          If you are to run InfraSIM with EXSi, pls refer to the EXSi hardware requirement https://www.vmware.com/products/vsphere-hypervisor/gettingstarted.html  
  
 
### What are the communication channels for the InfraSIM community? 

InfraSIM has multiple communication channels like google group, slack, etc. Please refer to
http://infrasim.readthedocs.io/en/latest/contributing.html#communicating-with-other-users 

### What hardware is simulated? 

  So far InfraSIM simulated servers like:
* Intel s2600KP
* Dell R630, C6320
* Quanta T41S, D51B
** PDU
* ServerTech – Sentry
* PANDUIT

### What is the development environment and in what language is InfraSIM written in?

          Virtual node is using Linux as development environment and programming languages are mainly BASH, Python, C and Javascripts.


### What kinds of hypervisor and public cloud can host InfraSIM?

         InfraSIM used VMWare ESXi, VMWare Workstation, VirtualBox, KVM hypervisor and virtualization technology. Public cloud hosting InfraSIM is still in plan.

### How can user access the virtual node including monitor and control?

        Please refer to the details listed here: http://infrasim.readthedocs.io/en/latest/gettingstart.html#play-with-infrasim 
         
### Can InfraSIM be used in production environment?

       InfraSIM is open source under Apache License v2.0 and it leverages some GPL2.0 libraries. To use InfraSIM open source in the production environment, you need to evaluate to align with open source license.

### Will InfraSIM be offered as a purchased software product and commercial distributions?

        There are no plans today to offer InfraSIM as commercial distributions. It’s open source available at Github.com https://github.com/InfraSIM 

### What kind of support is available with InfraSIM?
         Community support through communication channels listed above.

### Is there a risk of malicious code becoming embedded into InfraSIM?

       InfraSIM is open source project. Everyone has access to all repositories and can review source code. InfraSIM has code review process to review every pull request. 

### Can I use InfraSIM logo in my project?    
      
        InfraSIM is the EMC trademark. Please contact EMC Legacl for EMC trade mark license.

### How can I get involved with this project?

        Contributions are welcomed and encouraged, in the form of issues and pull requests, but please read the guidelines in this section before you get involved. Please refer to http://infrasim.readthedocs.io/en/latest/contributing.html 

### How do I add make an infrasim instance that emulates a new (or old) piece of hardware?

        There is one generic virtual node type (vnode) and several other server nodes (Dell, Quanta servers) simulation provided for end-user under idic/vcompute/vnode. InfraSIM also provided many utilities, interfaces for developers to build one simulation solution for a physical node that has not been supported by infraSIM.  Please refer to http://infrasim.readthedocs.org/en/latest/how_tos.html#simulating-another-server 
    
