**July / August, 2024**

**Developed by:**  
*Egon A. Ozer, MD PhD (<e-ozer@northwestern.edu>)*  
*Ramon Lorenzo Redondo, PhD (<ramon.lorenzo@northwestern.edu>)* 

# Create the workshop VM in VirtualBox <img src="images/vb.png" width="70"> (64-bit x86-based PCs and Macs)

### Enabling Virtualization in Windows:

**Windows 10 or 11 usually have virtualization turned on by default, so this step is usually not necessary**. If you have an older system and/or try to follow the instructions below and receive an error from VirtualBox that says "VT-x is disabled in the BIOS for all CPU modes" or a similar message, you may have to change some BIOS settings to enable virtualization. This is a little different for each processor or computer manufacturer, but some general instructions for enabling this setting can be found [here](https://support.microsoft.com/en-us/windows/enable-virtualization-on-windows-11-pcs-c5578302-6e43-4b4b-a449-8ced115f58e1) for Windows 11 or [here](https://www.simplilearn.com/enable-virtualization-windows-10-article#how_to_enable_virtualization_in_windows_1011) or [here](https://www.minitool.com/news/enable-virtualization-windows-10.html) for Windows 10. 

### Installation instructions:

1. Download and install <a href="https://www.virtualbox.org/"><img src="images/vb.png" width="50"/>**VirtualBox**</a> for your system.

1. Download the [Lubuntu 22.04 disk image](https://cdimage.ubuntu.com/lubuntu/releases/22.04.4/release/lubuntu-22.04.4-desktop-amd64.iso). 

    We are using [Lubuntu](https://lubuntu.me/) for this workshop as it is relatively lightweight and runs more smoothly in a VM than a more fully-featured Linux distribution like Ubuntu, for example. 

    <img src="images/warn.png" width="25"/>WARNING: The file size is 3.1 Gb. There is a [BitTorrent link](https://cdimage.ubuntu.com/lubuntu/releases/22.04.4/release/lubuntu-22.04.4-desktop-amd64.iso.torrent) to the software that may be safer and faster to download if you have a slow or unstable internet connection. [Transmission](https://transmissionbt.com/) is a good free BitTorrent client.
     
2. In VirtualBox, click the "New" button to create a new VM.
    <img src="images/vbox_new_0.png">
 
3. In the "Name" field enter "PathGen-2024" and in "ISO Image" navigate to the "lubuntu-22.04.4-desktop-amd64.iso" file you just downloaded in step 2.

    <img src="images/vbox_new_1.png"> 

4. On the next screen set the Base Memory to "4096" and set the Processors to at least "3".

    <img src="images/vbox_new_2.png">

5. Leave the "Create a Virtual Hard Disk Now" option selected and set the Disk Size to **40** Gb. Leave "Pre-allocate Full Size" **UN**checked. 

    <img src="images/vbox_new_3.png">

6. On the next screen click "Finish". A new window will appear in which the VM will boot up. 

    **If the window is tiny:** In the Virtual VM menu bar, select "View" --> "Virtual Screen 1" --> "Scale to 200% (autoscaled output)". Then you can drag the window to any size. 

7. When the bootup completes, you will see the Lubuntu desktop. Double-click the "Install Lubuntu 22.04 LTS" icon on the desktop.

    <img src="images/01-Lubuntu_pre_install.png">   
    
8. Click "Next" on the next few screens to select the location and keyboard layout defaults (or change them if you choose). 

9. Select "Erase disk" and click the "Next" button. This will only erase the virtual hard drive in your VM, not your actual hard drive. 

    <img src="images/02-Lubuntu_erase_disk.png">
    
10. Enter your name as "Pathogen", your login name as "pathogen" and your password as "workshop". Check the "Log in automatically without asking for the password box"

    <img src="images/03_Lubuntu_un_pw.png" width="600">
    
11. On the next screen, click the "Install" button. Installation can take several minutes, or longer.

12. When the installation is completed, click "Done" and the VM will reboot into Lubuntu.

    <img src="images/04-Lubuntu_install_done.png">
    
13. You will be prompted to install updates, which you should do. The password is "workshop" as entered in step 11 above. 

14. After completing the updates, you must either shutdown or reboot the VM. To do so, click the blue bird icon in the bottom left of the screen to bring up the menu, then hover over "Leave", then click either "Reboot" or "Shutdown".

    <img src="images/lubuntu_reboot.png">   


**[Back to table of contents](Home)**

---

<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.
