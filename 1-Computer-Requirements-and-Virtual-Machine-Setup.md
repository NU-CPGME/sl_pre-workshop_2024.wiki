**July / August, 2024**

**Developed by:**  
*Egon A. Ozer, MD PhD (<e-ozer@northwestern.edu>)*  
*Ramon Lorenzo Redondo, PhD (<ramon.lorenzo@northwestern.edu>)*  

---

# Introduction to Virtual Machines

While the software and analyses used in this workshop can be installed and performed on nearly any modern operating system (PC, Mac, Linux), in practice the differences between computer architectures, operating system versions, and the computing environment including other pre-installed software and settings can make installing and running even limited software difficult in a workshop setting. 

To try to minimize an otherwise frustrating and time-consuming process, we will instead be using a [virtual machine (VM)](https://www.vmware.com/topics/glossary/content/virtual-machine.html). Basically this is a "computer within a computer" with its own operating system, software, and functions completely independent of the "host" operating system of your laptop or desktop computer.

As a result, everyone in the workshp will be using essentially the same computer. The workshop excercises should run the same for everyone without software conflicts or errors that would reqiuire a lot of time to troubleshoot. 

To maintain universality, we will be limiting the memory and storage of the virtual machine (4 Gb RAM, max of 30 Gb of hard disk storage). This limits the usefulness of the virtual machine we create here beyond the workshop exercises.  

Also, VMs tend to run a little to a lot less efficiently than an operating system installed directly onto a computer. But for the short excericses in this workshop, this shouldn't make too much of a difference. 

When you're ready to apply the lessons of this workshop to your own data, you'll probably want to use a dedicated server or workstation or take the time to install the software directly onto your own computer in its native system.  

## Computer requirements

**Operating System**: Windows 10 or 11, Mac, or Linux

**Processor**:  
At least 2 CPUs  

* **Preferred:** 64-bt Intel or AMD x86 processor, at least 2 GHz recommended


* **Alternative:** ARM M1, M3, or M3 "Silicon" processor (i.e. 2021 or newer Macs)

    <img src="images/warn.png" width="20">WARNING: To most directly follow along with the examples in this workshop on an M1+ Mac, we are asking you to use UTM to emulate an x86 processor (see below). Virtual machine and software installation as well as the exercises will go slower than on a computer with a native x86 processor architecture. Much of the software we use can be installed directly onto Silicon Macs, but the steps to do so are outside the scope of this workshop. 

**Memory**: Minimum of 4 Gb (8 Gb or more preferred)

**Hard disk space**: Minimum of 40 Gb of free space

**Connectivity**: Ethernet or fast WiFi will be required throughout the workshop for software installation, data download, and to access online materials.  

## Virtual machine setup

You will need a software application to create and run the VM. Follow *just one of the links below* according to what computer you are using.  

[**x86-based CPUs (PCs and older Macs)**](Virtual-Machine-on-x86)

[**ARM-based CPUs (Silicon chip M1/M2/M3 Macs)**](Virtual-Machine-on-ARM) 
 
---

**[Back to table of contents](Home)**

---

<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.
