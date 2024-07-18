MincTools offers two main options for visualization:
1. `register` is ideal to look at several images of different modalities (PET & MRI) and/or different subjects in the same space.  
2. `Display` is ideal to look at one specific image and overlay it with masks. It has more options than `register`.  
If you enter `display` (no capital letter), you'll see a window with a wizard instead of the visualization software.

## Register
Register works by entering every image file path one after another. Each image will be represented by one column in the order that they have been entered. The last image is the average of all the images present. The parameters for each image are independent.    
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