By Etienne Aumont  
Based on material provided over the years by Camille Legault-Denis and Arthur C. Macedo  

To better use this guide, I recommend you first get acquainted with the [BASH commands](https://github.com/TNL-MCSA/Tutorials/wiki/BASH-tutorial-(Linux-and-MacOS-command-prompt)) first  
**For further MincTools documentation (syntax, options, etc), I highly recommend visiting the [Minc Github](http://bic-mni.github.io/man-pages/)**

## Table of content

1. File format
2. Image processing
3. Extracting image statistics
4. Editing images
5. Viewing images
6. Drawing masks

## 1. File formats

Before we do anything, if you're working on one of TNL's computers, you will probably need to activate Minc every time you open a session.

     source /opt/minc/1.9.18/minc-toolkit-config.sh

MincTools is a bioimaging processing software that works with 3D and 4D images in a Minc (.mnc) format. It's designed to be convenient and easy to edit. However, there are many other image formats out there.    
* The Nifti (.nii) format is the most widely used in research and it has similar properties to the Minc format. 
* The Dicom (.dcm) format is the international standard in radiology, it is mostly used for viewing. A 3D .dcm image is often made out of many files, each representing one slice.  

**Converting files between formats**  

`nii2mnc file.nii new_file.mnc`: to create a copy of nii files into mnc. If the scaling of the new image is off, just add the `-float` option  
If you don't have an output file, it will keep the same file name with the new extension. If there is no input or the input is a repository, it will convert all of the images in the current/target repository.  
`mnc2nii file.nii new_file.mnc`: to create a copy of nii files into mnc.  
`dcm2mnc new_file.mnc`: to transform dicom slices into an mnc image.  

## Image processing 

**Convert a 4D image into 3D**  
Raw PET images are typically 4D images, with one 3D image per time window (e.g. six 5-minutes frames). To average the frames:

     mincaverage 4D_image.mnc 3D_avg_image.mnc –avgdim time

**Image registration**  

To register an image, Minc offers a basic tool with the function `minctracc` [see documentation here](http://bic-mni.github.io/man-pages/man/minctracc)  
This tool is useful to perform basic image registration such as: 

     minctracc –nmi –lsq6 PETfile.mnc T1_MRI.mnc ouput_autoreg.xfm transformed_PET.mnc

-nmi is for normalized mutual information, the optimization method to find the best fit between 2 images  
-lsq6 is for a rigid-body registrations. It stands for 6 parameters: 3 translations and 3 rotations (x, y and z axes), useful when you want to align 2 images from one participant.  
* lsq7 adds a scaling factor if one image is smaller than another.  
* lsq9 has different scaling factors for each axies. We call this an affine linear transformation.  
* lsq12 adds shearing parameters for a more complex linear transformation. The added dimensions make the process more computer intensive and add some margin for errors.  
* Nonlinear transformations are best performed on a dedicated computer, as it takes several hours to calculate as opposed to 1 to 10 mins for lsq6 to lsq 12.  

The .xfm file is a transformation matrix: you can use it to transform, in this case, any other image from the subject's PET space to the MRI space.






