By Étienne Aumont  
Automated Segmentation of Hippocampal Subfields (ASHS) is an automatic segmentation tool specialized in identifying low-contrast anatomical regions.  
It is best used in a Linux OS   

## 1. Installation  
To run ASHS, you'll need 3 folders:  
* The ASHS software (ashs-fastashs_beta), found in my data03 directory. It can only be run from the home directory; copy it on your desktop.
* An atlas with the right structure. One is in my data03 directory (ashsT1_atlas_upennpmc_wm_07172023). There is another one found on the ASHS website. Otherwise, it's fairly easy to build an atlas following instructions found [here](https://sites.google.com/view/ashs-dox/local-ashs/building-an-atlas-for-t1-mri?authuser=0)  
* A well-structured directory with the images (in .nii) to be segmented and subdirectories for each image.  
  
Tip: For the third one, I assembled the MRI in a directory and, while in this directory, created subdirectories with a loop like this one:

       For i in *.nii ; do mkdir ${i:0:14} ; done

Install ASHS by entering this line: 

       export ASHS_ROOT=/home/etienne/Desktop/ashs-fastashs_beta

Note: It should be possible to add this line to your `.bashrc`, although it did not work for me. If it doesn't work, you'll need to re-enter the line every time   

## 2. Running ASHS
To run ASHS, I recommend being in your directory where the MRI files are.  

     

