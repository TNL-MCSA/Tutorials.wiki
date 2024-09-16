By Étienne Aumont  
Automated Segmentation of Hippocampal Subfields (ASHS) is an automatic segmentation tool specialized in identifying low-contrast anatomical regions.  
It is best used in a Linux OS   

## 1. Installation  
To run ASHS, you'll need 3 folders:  
* The ASHS software (ashs-fastashs_beta), found in my data03 directory. It can only be run from the home directory; copy it on your desktop.
* An atlas with the right structure. One is in my data03 directory (ashsT1_atlas_upennpmc_wm_07172023). It's designed for T1 1mm images in older adults. There is another one for higher-resolution T2 images found on the ASHS website. Otherwise, it's fairly easy to build an atlas following the instructions found [here](https://sites.google.com/view/ashs-dox/local-ashs/building-an-atlas-for-t1-mri?authuser=0)  
* A well-structured directory with the images (in .nii) to be segmented and subdirectories for each image.  
  
Tip: For the third one, I assembled the MRI in a directory and, while in this directory, created subdirectories with a loop like this one:

       For i in *.nii ; do mkdir ${i:0:14} ; done

Install ASHS by entering this line: 

       export ASHS_ROOT=/home/etienne/Desktop/ashs-fastashs_beta

Note: It should be possible to add this line to your `.bashrc`, although it did not work for me. If it doesn't work, you'll need to re-enter the line every time   

## 2. Running ASHS
To run ASHS, I recommend being in the directory where the MRI files are.  
The command to launch ASHS looks like this:  

       $ASHS_ROOT/bin/ashs_main.sh -P -I subject_ID -a /path/to/atlas/directory -g image_file -f image_file -w subject_directory

The second image, after the -f option, is for when you have a T2-weighted image. It will consider both sequences. When using T1 images, just enter the same image twice (under -f and -g).  
The -P option is to run it with multiple cores using Parallel. It should be already functional on most lab computers. This option cuts the processing time by ~75%.  
I recommend running ASHS on 1 subject to start with, verify if it works. You'll know it does when files are created in the `subject_directory/final/`.  

When it works, you can run ASHS on several subjects with a `for` loop and the `nohup` function like this:  

       nohup bash -c 'for i in NI93*.nii ; 
          #enough images for 1-2 days of work. I split the process between computers, each with its list of images to run
       do $ASHS_ROOT/bin/ashs_main.sh -P -I ${i:0:14} -a ashsT1_atlas_upennpmc_wm_07172023 -g $i -f $i -w ${i:0:14} ;
       done' > outputBroca.log &
          #this will store the log file in the current directory. Use different names for different computers.

## 3. ASHS output
You'll find the output in the subject's directory, containing ~1100 files. Only the files in `final/` are of use to us. The rest of the files (most of all, `bootstrap/` and `coregistration/`, which account for ~80% of the directory's size) can be deleted if disk space is a constraint.   

ASHS gives 2 types of outputs: .txt files containing the volume of each region and .nii.gz files containing the region masks. Left and right hemispheres are separated.  

The ASHS segmentation created using 3 different methods:  
1. _lfseg_heur: less accurate, do not use  
2. _lfseg_corr_usegray: Uses a machine learning algorithm to learn the pattern of local voxel-level errors in the label fusion process. This is the best output if the subject's image contrast is very similar to the one in the atlas (generally true)  
3. _lfseg_corr_usegray: Similar to the previous one, but without taking the intensity into account. This is the best if the contrast is different (values of 100-200 in the atlas vs 500-700 in the subject's image for example)  

### 3.1 Quality control
