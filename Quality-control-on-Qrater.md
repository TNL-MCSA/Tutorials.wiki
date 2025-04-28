By Etienne Aumont & Gleb Bezgin  

1. Accessing Qrater  
2. Using Qrater  
3. MRI non-linear segmentation QC  
4. PET native space alignment QC  

## 1. Accessing Qrater  
Vlad has set up Qrater software for web-browser quality control, the software itself is described [here](https://doi.org/10.52294/001c.118616).  
If you 

We have 3 options to access Qrater: 
**1. Using the lab's computer  **
 
In the terminal, simply enter (using the information from Vlad's email) :  

     ssh IP.sent.by.email -L number:IP.2.from.email:number 

**2. On your own computer using the McGill network (or [VPN](https://github.com/TNL-MCSA/Tutorials/wiki/Connecting-to-the-lab's-computers-(MobaXTerm-&-X2Go)))  **

First, connect to the McGill WPA WIFI OR connect to the McGill VPN like for X2Go.  
Second, open a terminal (search "cmd" in the Windows search bar)  
Third, enter (using the information from Vlad's email):  

     ssh username@IP.sent.by.email -L number:IP.2.from.email:number 

**Make sure you use the lab's username**  

**3. Connecting to the BIC server (requires to request an account)  **

First, open a terminal (search "cmd" in the Windows search bar)  
Second, enter (using the information from Vlad's email):  

     ssh username@IP.sent.by.email -L number:IP.2.from.email:number -J bicusername@login.bic.mni.mcgill.ca

