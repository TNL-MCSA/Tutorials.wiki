By Etienne Aumont with input from Gleb Bezgin & Vladimir Fonov  

1. Accessing Qrater  
2. Using Qrater  
3. MRI non-linear segmentation QC  
4. PET native space alignment QC  

## 1. Accessing Qrater  
Vlad has set up Qrater software for web-browser quality control (QC). The software itself is described [here](https://doi.org/10.52294/001c.118616).  

We have 3 options to access Qrater: 
### 1.1 Using the lab's computer 
 
In the terminal, simply enter (using the information from Vlad's email) :  

     ssh IP.sent.by.email -L number:IP.2.from.email:number 

### 1.2 On your own computer using the McGill network (or [VPN](https://github.com/TNL-MCSA/Tutorials/wiki/Connecting-to-the-lab's-computers-(MobaXTerm-&-X2Go)))  

First, connect to the McGill WPA WIFI OR connect to the McGill VPN like for X2Go.  
Second, open a terminal (search "cmd" in the Windows search bar)  
Third, enter (using the information from Vlad's email):  

     ssh username@IP.sent.by.email -L number:IP.2.from.email:number 

**Make sure you use the lab's username**  

### 1.3 Connecting to the BIC server (requires to request an account)  

First, open a terminal (search "cmd" in the Windows search bar)  
Second, enter (using the information from Vlad's email):  

     ssh username@IP.sent.by.email -L number:IP.2.from.email:number -J bicusername@login.bic.mni.mcgill.ca

No matter the method to connect, you can next go to your web browser and go to Qrater with this information: 

     http://IP.2.from.email:number/

## 2. Using Qrater  

Once on Qrater, things should look like this:   

![Capture d’écran 2025-04-28 131152](https://github.com/user-attachments/assets/84981aba-6dff-43d8-8faa-07cb12d53251)

A bunch of image blocks with a couple of links. **Image blocks will be allocated to you - your name will be at the end of their titles. **
Before doing anything, you'll need to create an account (top right corner)  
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

In this type of QC, we look at subjects' MRIs that have been warped to the standard template. They are generally not perfect, but they should match the contours of the template brain (in red).
 
### Good examples:   
![MRI_good](https://github.com/user-attachments/assets/198c3e96-3086-4dff-afc7-8156113880cd)
![MRI_atrophy_good](https://github.com/user-attachments/assets/b9d9d2dd-8477-479e-b6ad-0d9f8dd7252c)

### Bad examples:  
![MRI_Bad_2](https://github.com/user-attachments/assets/fcb37ce4-73fd-432d-9e31-d649f9e4042b)
Here, the dorsal brain apex is too low compared to the template, which means that cortical signal in standard space might actually be from this subject's meninges! 

![MRI_atrophy_warning](https://github.com/user-attachments/assets/0f141c27-0415-41c3-9395-a75359155795)
This one is ambiguous because of the orbital bone going inside the red line second image from second row. The extreme left hippocampal atrophy is not great either.  

## 4. PET native space alignment QC  

In this type of QC, PET images have been aligned with the corresponding MRI (red outline). This means that the PET hasn't been deformed.
There is a large degree of heterogeneity between PET image types and subjects. Sometimes, the red line will be confusing since it will show the outline of the meninges instead of just the brain (the next image shows it well). 

### Amyloid-PET
**Good**
![Capture d’écran 2025-04-28 131415](https://github.com/user-attachments/assets/d1c10838-10db-4b9d-bb32-0526f263d21d)
Amyloid-PET positive images are very easy to verify thanks to good contrasts between grey matter and CSF. However, beware of the meninges' contour circled in the screenshot. The inner red line follows the cortex, but the outer one is meningeal.  

![good AB_neg](https://github.com/user-attachments/assets/95a4393a-a0b3-4c1a-b369-3a88a5d6eba9)
Amyloid-PET negative images don't have a good signal in grey matter, so they are harder to judge. 

**Bad**
![Bad_AB](https://github.com/user-attachments/assets/95108435-974b-489b-b2dd-528311b8d0c9)
Ventricules don't match, nor does the occipital cortex. Maybe the wrong MRI was used.

### Tau-PET

![MK_good_neg](https://github.com/user-attachments/assets/674e1b77-ea3d-4d55-a915-920ff9362a43)
MK negative images usually have strong meningeal binding, making it easier to align with the outside of the brain. 

![MK_good_neg_nomeninges](https://github.com/user-attachments/assets/4d9bc1b8-453f-40ab-bd9d-9cc527273a1c)
Sometimes, MK has lower meningeal binding, and the assessment is more difficult due to low contrast. There is more guesswork, but this one looks good.  

![good MK_pos](https://github.com/user-attachments/assets/d7847e7d-659e-4e1a-9a81-5d859ef7763e)
Tau-PET positive images are easier to judge, although the signal will be more localized than amyloid-PET.  

![MK_not_bad](https://github.com/user-attachments/assets/a2da1d3a-a1ce-48b0-aec2-0640e1f3e036)
This one can be thought as bad because of the supraorbital binding that might be interpreted as cortical, but that's actually bone binding. It's a good registration.