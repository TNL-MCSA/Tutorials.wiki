By Etienne Aumont  

MincTools works on Bash, which is used by MacOS and the Linux OS. For Windows users, we need to run another OS to use MincTools. This can get complex very quickly. Fortunately, fellow McGill researchers have published a pre-built virtual machine (VM) with MincTools and many other useful associated programs installed. There is a [short installation guide](https://github.com/CoBrALab/MINC-VM?tab=readme-ov-file), but I'll try and give more detailed information here.  

## Installation

**Step 1: Installing VirtualBox**  
A VM works by emulating another computer inside your Windows session. For this, you need a VM manager. Our specific VM works with VirtualBox.  
* This VM was last updated in July 2020, so there might come a time when it won't work anymore. 
* In my experience, the VM works using **VirtualBox 7.0.14**. I recommend first installing this specific version. 
* If the VM crashes or malfunctions, you might need to uninstall VirtualBox and install a newer version. You won't have to start over setting up your VM.  

To install VirtualBox, download the appropriate version on [their website](https://www.virtualbox.org/wiki/Download_Old_Builds_7_0) and launch the file.  
Default setup is perfectly okay.  

**Step 2: Mount the VM**  
To mount the VM, download the most recent file [here](https://packages.bic.mni.mcgill.ca/virtual-machines/)  
<img width="664" alt="Download" src="https://github.com/user-attachments/assets/f54e5cc1-b37e-4d9a-ab72-5889417214a6">

Double-click on the file you've just downloaded, this should open a VirtualBox VM setup window.   

Here, you should allocate more resources to your VM such as 4 CPUs instead of 1, and at least 3072 Mb of RAM instead of the default 2048 Mb.  
* If you have at least 12 Gb, I recommend increasing RAM to at least 4 Gb.  
* If you plan on running non-linear registrations, increase that up to 6-7 Gb.
* You may want to edit the path to where the VM will be stored  
Continue with the default for the rest of the options.  

This will create a new VM on your VirtualBox  
<img width="949" alt="VM" src="https://github.com/user-attachments/assets/056c996b-e2e6-483d-9ba0-ee98403883cb">

**Step 3: 
**If you experience graphical issues 
   Deactivate 3D acceleration
Increasing disk size
VM Shortcut
Never update!!!
Display size
Clipboard
Shared folder (no spaces!!)
Password
Terminal on Desktop
Things included

