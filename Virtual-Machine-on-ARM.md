**July / August, 2024**

**Developed by:**  
*Egon A. Ozer, MD PhD (<e-ozer@northwestern.edu>)*  
*Ramon Lorenzo Redondo, PhD (<ramon.lorenzo@northwestern.edu>)* 

# Create the workshop VM in UTM <img src="images/utm.png" width="60"> (Mac Silicon) 

Currently VirtualBox is not available for newer Macs running ARM M1, M2, or M3 (Silicon) processors. Instead you will have to use [UTM](https://mac.getutm.app/). 

Another problem is that many of the standard software packages we use here do not have ARM processor versions available or easily found. To follow along with the exercises in this workshop you'll have to emulate an Intel / AMD processor using UTM. The emulation means that software installation and / or exercises will run at least a little bit slower than when run natively on an Intel / AMD processor. 

Follow the steps below to emulate Lubunt AMD using UTM.

---
1. Download and install <a href="https://github.com/utmapp/UTM/releases/latest/download/UTM.dmg"><img src="images/utm.png" width="25"/>**UTM**</a>. 

2. Download the [Lubuntu 22.04 disk image](https://cdimage.ubuntu.com/lubuntu/releases/22.04.4/release/lubuntu-22.04.4-desktop-amd64.iso). 

    <img src="images/warn.png" width="25"/>WARNING: The file size is 3.1 Gb. There is a [BitTorrent link](https://cdimage.ubuntu.com/lubuntu/releases/22.04.4/release/lubuntu-22.04.4-desktop-amd64.iso.torrent) to the software that may be safer and faster to download if you have a slow or unstable internet connection. [Transmission](https://transmissionbt.com/) is a good free BitTorrent client. 
    
3. In UTM, select "Create a New Virtual Machine" 

	<img src="images/utm_emu_1.png" width="600">

4. On the next screen select the **"Emulate"** option. 

    <img src="images/utm_emu_2.png" width="400">
    
5. Click the "Linux" option (next to the penguin) and on the next screen click "Browse..." to find the "ubuntu-22.04.4-live-server-amd64.iso" file you downloaded in step 2 above. Leave "Boot from kernal image" **UN**checked. Click "Continue".

    <img src="images/utm_emu_4.png" width="400">

6. On the "Hardware" screen, leave the *Architecture* and *System* settings as their defaults. Set *Memory* to 4096 MB and *CPU Cores* to 2. Leave *Enable hardware OpenGL acceleration* **UN**checked. 

    <img src="images/utm_emu_5.png" width="400">
    
7. Set the storage drive size to 40 GB. 

	<img src="images/utm_emu_6.png" width="400">
	
8. Click "Continue" on the "Shared Directory" screen (don't set up a shared directory)

9. Change the name to to "Pathogen" and click "Save" on the "Summary" screen. 

    <img src="images/utm_emu_7.png" width="400">

10. In the UTM screen that follows, push the big triangle button to start the VM.

    <img src="images/utm_emu_8.png" width="600">
    
11. When the bootup completes, you will see the Lubuntu desktop. Double-click the "Install Lubuntu 22.04 LTS" icon on the desktop.

    <img src="images/01-Lubuntu_pre_install.png">   
    
12. Click "Next" on the next few screens to select the location and keyboard layout defaults (or change them if you choose). 

13. Select "Erase disk" and click the "Next" button. This will only erase the virtual hard drive in your VM, not your actual hard drive. 

    <img src="images/02-Lubuntu_erase_disk.png">
    
14. Enter your name as "Pathogen", your login name as "pathogen" and your password as "workshop". Check the "Log in automatically without asking for the password box"

    <img src="images/03_Lubuntu_un_pw.png" width="600">
    
15. On the next screen, click the "Install" button. Installation can take 30 minutes or more in UTM's emulation mode.

16. When the installation is completed, click "Done" and the VM will reboot into Lubuntu.

    <img src="images/04-Lubuntu_install_done.png">
    
17. You will be prompted to install updates, which you should do. The password is "workshop" as entered in step 14 above. 

18. After completing the updates, you must either shutdown or reboot the VM. To do so, click the blue bird icon in the bottom left of the screen to bring up the menu, then hover over "Leave", then click either "Reboot" or "Shutdown".

    <img src="images/Lubuntu_reboot.png">   
 

**[Back to table of contents](Home)**

---

<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.
