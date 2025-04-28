By Etienne Aumont with input from Gleb Bezgin & Vladimir Fonov  

1. Accessing Qrater  
2. Using Qrater  
3. MRI non-linear segmentation QC  
4. PET native space alignment QC  

## 1. Accessing Qrater  
Vlad has set up Qrater software for web-browser quality control, the software itself is described [here](https://doi.org/10.52294/001c.118616).  
If you 

We have 3 options to access Qrater: 
### 1. Using the lab's computer 
 
In the terminal, simply enter (using the information from Vlad's email) :  

     ssh IP.sent.by.email -L number:IP.2.from.email:number 

### 2. On your own computer using the McGill network (or [VPN](https://github.com/TNL-MCSA/Tutorials/wiki/Connecting-to-the-lab's-computers-(MobaXTerm-&-X2Go)))  

First, connect to the McGill WPA WIFI OR connect to the McGill VPN like for X2Go.  
Second, open a terminal (search "cmd" in the Windows search bar)  
Third, enter (using the information from Vlad's email):  

     ssh username@IP.sent.by.email -L number:IP.2.from.email:number 

**Make sure you use the lab's username**  

### 3. Connecting to the BIC server (requires to request an account)  

First, open a terminal (search "cmd" in the Windows search bar)  
Second, enter (using the information from Vlad's email):  

     ssh username@IP.sent.by.email -L number:IP.2.from.email:number -J bicusername@login.bic.mni.mcgill.ca

No matter the method to connect, you can next go to your web browser and go to Qrater with this information: 

     http://IP.2.from.email:number/

## 2. Using Qrater  

Once on Qrater, things should look like this:   

![Capture d’écran 2025-04-28 131152](https://github.com/user-attachments/assets/86499f6d-b573-4128-8f81-54851bc22b2c)

A bunch of image blocks with a couple of links. Before doing anything, you'll need to create an account (top right corner)  
This account is independent from the BIC or the lab account.  
When connected, Qrater automatically shows you only what you've done. Click on "All Raters" to see what the whole team did so far.  
  
![Capture d’écran 2025-04-28 131344](https://github.com/user-attachments/assets/623be82e-bdf7-4f01-9a1b-6b0bad33416c)

Regarding the different buttons for a given block: 
* Images shows you the files list of all images  
* Ratings shows you the files list of all images already QCed  
* To see all of the images themselves, click on "rate". "pass" or "Pending" will only show the images that need to be QCed or have been already.  

Images look like this: 
![MRI_good](https://github.com/user-attachments/assets/ba087c5a-c3a4-490f-9959-cfb1365489a7)
  
The red line represents the target image (MRI template if it's an MRI, or subject's MRI if it's a PET). The image should roughly match the red outline. Note that the outline isn't perfect, and meningeal tissue might be segmented. We'll see examples of that further down.   

I recommend using the keybound options to QC:  
* "1" for pass, "2" for unsure, and "3" for fail  
* Left and right arrows to go to the previous or the next image  

## 3. MRI non-linear segmentation QC  




## 4. PET native space alignment QC  



