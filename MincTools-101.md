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
