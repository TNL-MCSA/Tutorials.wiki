By Étienne Aumont  


MincTools offers two main options for visualization:
1. `register` is ideal to look at several images of different modalities (PET & MRI) and/or different subjects in the same space.  
2. `Display` is ideal to look at one specific image and overlay it with masks. It has more options than `register`.  
If you enter `display` (no capital letter), you'll see a window with a wizard instead of the visualization software.

## Register

Register works like this:  

     register image1.mnc image2.mnc image3.mnc

Each image will be represented by one column in the order that they have been entered. The last image is the average of all the images present. The parameters for each image are independent.    
<img width="916" alt="Register" src="https://github.com/user-attachments/assets/742bc57d-ed05-4aa3-8355-64ee9533c0ce">

In general, we will "Sync" the images. Click on the "Not Synced" button in the top left corner  
* The scale can be adjusted by clicking on the white rectangles containing the numbers. By default, they will be the maximum and minimum values found in the image
* Values that are beyond the scale will take the color defined by the "over" and "under". Click on it to choose a different one.
* You can change the image's contribution to the average image by changing the "opacity"   
* The color coding option allows you to change the colors associated with values across the scale.  
* The purple cross in the images points towards a specific coordinate just below the images. 
  * You can change them by clicking on the images or by entering another number. 
  * The image's value associated with that coordinate is found in the blue box below the coordinates.
  * You can also move around by holding the middle click in an image and moving your mouse up or down.
* You can Zoom with the scroll while hovering the mouse over an image.
* You can move around an image by pressing shift + left click and moving the mouse around.
* The white bars that separate all 3 views can be moved up or down by drag and dropping. (this can be tedious as you need to click on just the right pixel)

## Display

Display is built on the same principles as register, but it is focused on visualizing one single image. It possible to visualize two overlayed images (e.g. PET and MRI) at the same time. To view one image + a mask, you'll typically enter something like:

     Display image.mnc -label mask.mnc

This will open 2 windows: the visualization and the menu.  
You can go through the menu using the keys, but it's always possible to look at the menu to search for the option you're looking for.  
<img width="912" alt="Display" src="https://github.com/user-attachments/assets/e84fbf01-c901-4495-a8a8-88b670dbef35">

### Viewing options

Default visualization is not great. Let's improve things a little bit.  
* Since we're viewing an MRI, let's use the grayscale by pressing D twice. 
  * This will bring us to the colour coding menu (D) and select the grayscale option (D). 
* With H, enter a new range, say 150 to 700 instead of the default (this varies from one image to another)
* With V, we can turn the labels on or off. 
  * Otherwise, we can make them more transparent with C, say with 0.2.
* This is a hippocampal subfields segmentation, so let's focus on the hippocampus by:
  * Enlarging the coronal view by moving the crossing point of the blue lines towards the lower left quadrant.
  * Zooming in with the scroll and centering ourselves on the right hippocampus with Shift + left click just like with `register`  

To launch Display with those settings, we can add options like this:

     Display -gray -range 150 700 image.mnc -label label.mnc

<img width="912" alt="Display2" src="https://github.com/user-attachments/assets/bdd1703d-86d6-4935-86ed-f12e1c9149d1">

### Selecting labels

Now, let's say that I only want to focus on grey matter volumes to take a screenshot. I want to remove all of the white matter segments. 
* First identify the labels you don't want to see. I want to hide the brown, the indigo and the purple ones. 
  * When hovering over one of the labels, I can see the label value in the lower left corner. Brown = 111
* Press the spacebar to leave the colour coding menu and press F to enter the segmenting menu.
* Press 2 and enter one label you want to hide, then press enter.
* Repeat for every labels you want hidden
The labels will stay hidden even when you turn them on or off, but they will reappear if you change the opacity.

<img width="908" alt="Display3" src="https://github.com/user-attachments/assets/2db55676-992e-432b-94c7-1b8554cdd685">

## Drawing a mask using Display

### Preparing the image

Let's say I want to draw a mask of the entorhinal and transentorhinal cortex on the MNI-152 standard image. Images related to this standard template are available [here](https://www.bic.mni.mcgill.ca/ServicesAtlases/ICBM152NLin2009), including brain region labels and many different types of images depending on your preferences. Here, I'm using the symmetrical 09b with high resolution.  

Before getting started, always adjust your image to maximize the contrast between your target and your non-target areas. **It doesn't have to look good.** 
* In my case, the entorhinal cortex has a signal between 50 and 60, so I've adjusted my range between 40 and 70.  

Compare these two images: the first with a range 40-70 and the second, with a range 10-90  
<img width="390" alt="High-contrast" src="https://github.com/user-attachments/assets/d8e5600b-2dd4-4ba7-bdfe-95734757fe9d">
<img width="375" alt="low-contrast" src="https://github.com/user-attachments/assets/54f3bb7d-10bc-4f8d-897e-af0e0a2491a1">  

### Drawing options overview

To draw masks, we use the right-click:
* Right-click alone: paints with the designated label (default = 1)
* Shift + right-click: applies the second paint (default = 0 - it erases)
* You can cancel your last move by using CTRL + Z  

In addition, we will mostly use the F (segmenting) menu with the following options:
* D to change the paint color
* 1 to change the second paint color (if you want to draw 2 masks at the same time)
* F changes the paint brush size  
<img width="556" alt="Paint 1" src="https://github.com/user-attachments/assets/ed45bbae-d78f-4549-9f6f-957279edf217">  

It seems like 1.2mm is the ideal radius to draw the cortex. Let's also set the second paint to 2 so that we can draw the entorhinal and the transentorhinal cortex in parallel.

### Where to start

This is an anatomical segmentation, but we could apply the same principle by basing ourselves on a PET overlay image using different criteria do delineate the region. 
* First, let's find the first slice to draw. For this, I recommend looking at all 3 views.
* The "+" and "-" keys next to the numpad are also particularly useful for segmenting: They will move you up or down one slice. 
* Here, I'm looking for the first slice posterior to the bend in the rhinal sulcus.  

<img width="805" alt="After the bend" src="https://github.com/user-attachments/assets/8b1a1d7e-4333-46ce-882d-4fedd3f224c7">  

And this is right before the bend, the rhinal sulcus has a completely different orientation.  
<img width="373" alt="Before the bend" src="https://github.com/user-attachments/assets/76d1b3ec-55ef-4d65-8ae5-682d0b6895c0">

### Drawing process

You'll first draw the mask on one view - the most informative one. Here, the coronal view is ideal.  
You'll draw the mask slice by slice using the + and - keys until you find the other end of your region.  
Slice example:  
<img width="329" alt="Anterior slice" src="https://github.com/user-attachments/assets/4af26fbb-b02e-497c-8c11-fae52ed1c6e5">  

### Reviewing your mask

When you've gone through all the slices, look for inconsistencies by looking at all 3 views. For example, you can see that, on the sagittal view, I've been inconsistent in delineating the border between entorhinal and transentorhinal regions.  
<img width="770" alt="Middle slice" src="https://github.com/user-attachments/assets/15676114-8e7a-41dc-b36e-4d7243fb65ac">  

The most time-consuming process is to review the slices so that they are consistent with one another. Here, we see how the borders of the entorhinal (Red) cortex vary a little bit in the sagittal view.  
<img width="650" alt="Posterior slice" src="https://github.com/user-attachments/assets/80679bb5-4ac0-48ce-8042-821b3544dcf6">

### Saving your mask

To save an image file, leave the segmenting menu (spacebar) and go into the file menu (T). Save the labels (W) at the desired location.   
<img width="1189" alt="Saving" src="https://github.com/user-attachments/assets/0f667afb-4976-4184-a117-eac2cce0f85b">

### Additional tips and tricks

* For large areas with details contours, you can use a small brush to draw the contours, place the cursor in the center of the contoured area, and press E to fill the contour.
* If your region is similar from slice to slice, press H to bring the segmentation of the previous slice onto the one you've working on.

