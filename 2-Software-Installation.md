**July / August 2024**

**Developed by:**  
*Egon A. Ozer, MD PhD (<e-ozer@northwestern.edu>)*  
*Ramon Lorenzo Redondo, PhD (<ramon.lorenzo@northwestern.edu>)* 

---

# Introduction

There are many ways to install software applications on computer systems. 

One option is to download an application as a pre-built executable, if available, that is specific for your operating system or by getting the source code from a code repository like [GitHub](https://github.com) and compiling it on your system. 

Another simple option for installing software is to use a package manager. A package manager is a bit like the App Store on your phone where apps can be downloaded and installed from a single source. Package managers will often also determine whether the software you want to install requires on any other software to function and will download and install those dependencies, too.

Lubuntu and similar Linux distributions have a built-in package manager called the **Advance Package Tool (APT)** to search, manage, and query information about software packages. The package manager is called with the `apt` command in the terminal. 

Although the software that can be installed with `apt` is extensive, it is not comprehensive so we will have to take several approaches to install all of the software we need. This will also include the use of **Conda / Mamba**, another package manager we will use together during the workshop.

### For these steps, you will need to use both the Terminal and Firefox Web Browser.

Both terminal application ("QTerminal") and firefox can be found in the menu on the bottom left of the screen:

<img src="images/lubuntu_terminal.png" width="49%"> &nbsp; <img src="images/Lubuntu-firefox.png" width="47.6%">

### If you open this page in the Firefox browser in your VM, you'll be able to easily copy and paste the commands below into the terminal and click on installation links.

# [bit.ly/SL-preworkshop](https://bit.ly/SL-preworkshop)

---

# Software to Install

## 1. Tablet  <a href="https://ics.hutton.ac.uk/tablet/"><img src="images/tablet.png" width="60"/></a>

[Tablet](https://ics.hutton.ac.uk/tablet/) is a program that can be used to visualize and analyze read-based alignments against a reference sequence. 

* You will first need to install the Canberra GTK modules in terminal using apt:

    ```Shell
    sudo apt -y install libcanberra-gtk-module
    ```

* Use Firefox to download the **Linux 64-bit** version of Tablet from [https://ics.hutton.ac.uk/tablet/download-tablet/](https://ics.hutton.ac.uk/tablet/download-tablet/)

* In the terminal, use the following command to start the installation:

   ```Shell
   bash ~/Downloads/tablet_linux_x64_1_21_02_08.sh
   ```
   
* In the installer screens that pop up, accept the License Agreement and keep pressing "Next >" to accept all the defaults. 

    <img src="images/tablet_install_2.png">
 

## 2. FigTree  <a href="http://tree.bio.ed.ac.uk/software/figtree/"><img src="images/FigTree.png" width="60"/></a>

[FigTree](http://tree.bio.ed.ac.uk/software/figtree/) is a program to visualize phylogenetic trees. Files that can be viewed in FigTree generally end with the suffix `.tre` or `.nwk`.  

* In terminal:
     
     ```Shell
     sudo apt -y install figtree
     ```


## 3. SeaView  &nbsp;<a href="http://doua.prabi.fr/software/seaview"><img src="images/seaview.png" width="50"/></a>

[SeaView](http://doua.prabi.fr/software/seaview) is a program that can view and generate multiple sequence alignments of DNA and protein sequence as well as multiple other functions.

* In terminal:

    ```Shell
    sudo apt -y install seaview
    ```

## 4. R <a href="https://www.r-project.org/"><img src="images/Rlogo.svg" width="50"/></a> &nbsp; and RStudio <a href="https://posit.co/download/rstudio-desktop/"><img src="images/rstudio-icon.png" width="50"/></a> 

[R](https://www.r-project.org/) is statistical and graphics programming and analysis software with several other packages to aid in the analysis of genomics data. </br>
[RStudio](https://posit.co/download/rstudio-desktop/) is an application for programming and running R code and visualizing output. 

Follow the steps below to install R and R Studio. You can just enter the commands below in the terminal, but if you want more detail on the installation process you can [follow this link](https://computingforgeeks.com/how-to-install-r-and-rstudio-on-ubuntu-debian-mint/).

In this process we are using the program `wget` to download a file from a web address. In this case, it is the debian repository for the correct version of RStudio.

* In terminal, to install R:

    ```Shell
    wget -qO- https://cloud.r-project.org/bin/linux/ubuntu/marutter_pubkey.asc | \
        sudo gpg --dearmor -o /usr/share/keyrings/r-project.gpg
        
    echo "deb [signed-by=/usr/share/keyrings/r-project.gpg] \
        https://cloud.r-project.org/bin/linux/ubuntu jammy-cran40/" | \
        sudo tee -a /etc/apt/sources.list.d/r-project.list
        
    sudo apt update 
    
    sudo apt -y install r-base r-base-dev libcurl4-openssl-dev \
        libfontconfig1-dev libharfbuzz-dev libfribidi-dev \
        libfreetype6-dev libtiff5-dev libxml2-dev cmake 
    ```
    
* In terminal, to install Rstudio:
    
    ```Shell        
    wget https://download1.rstudio.org/electron/jammy/amd64/rstudio-2023.12.1-402-amd64.deb
      
    sudo apt -y install -f ./rstudio-2023.12.1-402-amd64.deb  
    
    rm rstudio-2023.12.1-402-amd64.deb  
    ```
    
    You may see an error message at the end of this installation:  
    
    `Download is performed unsandboxed as root as file 'home/pathogen/rstudio-2023.12.1-402-amd64.deb' couldn't be accessed by user '_apt'. - pkgAcquire::Run (13: Permission denied)`   
    
    It's OK to ignore as long as you see that "RStudio" is in your menu under the "Programming" section and that you can open it.
    
    <img src="images/lubuntu_rstudio.png" width="40%">
    
    Click "Ignore Update" when opening RStudio and quit the program.
    
<a name="rpackages"></a>These next commands install the R packages that are required for the **R Basics** exercises later in the workshop.  
<img src="images/warn.png" width="25"> **WARNING:** This installation is fairly long, up to an hour or more.

* In terminal (*not* Rstudio):   

    ```Shell
    sudo Rscript -e 'install.packages(c("tidyverse", "ggsci", "ape", "RColorBrewer", 
    "lubridate", "ggpubr", "rlang", "TreeTools", "BiocManager"));
    library(BiocManager);
    BiocManager::install(c("ggtree", "ggtreeExtra", "treeio"))'
    ```
##In case of a weak internet connection, you may try the following codes in the order provided.
    ```Shell
    sudo Rscript -e 'install.packages("tidyverse")'
    ```

    ```Shell
    sudo Rscript -e 'install.packages("ggsci")'
    ```

    ```Shell
    sudo Rscript -e 'install.packages("ape")'
    ```

    ```Shell
    sudo Rscript -e 'install.packages("RColorBrewer")'
    ```

    ```Shell
    sudo Rscript -e 'install.packages("lubridate")'
    ```

    ```Shell
    sudo Rscript -e 'install.packages("ggpubr")'
    ```

    ```Shell
    sudo Rscript -e 'install.packages("rlang")'
    ```

    ```Shell
    sudo Rscript -e 'install.packages("TreeTools")'
    ```

    ```Shell
    sudo Rscript -e 'install.packages("BiocManager")'
    ```

    ```Shell
    sudo Rscript -e 'library(BiocManager); BiocManager::install("ggtree")'
    ```


    ```Shell
    sudo Rscript -e 'library(BiocManager); BiocManager::install("ggtreeExtra")'
    ```

    ```Shell
    sudo Rscript -e 'library(BiocManager); BiocManager::install("treeio")'
    ```
###*13-If the above code did not work copy and paste below to install treeio 

    ```Shell
    sudo Rscript -e 'library(BiocManager); BiocManager::install("treeio", force = TRUE);BiocManager::install(ask = FALSE)'
    ```


---

# [Back to table of contents](Home)

---

<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.