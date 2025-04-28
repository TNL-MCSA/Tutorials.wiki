By Etienne Aumont & Gleb Bezgin  

1. Accessing Qrater  
2. Using Qrater  
3. MRI non-linear segmentation QC  
4. PET native space alignment QC  

## 1. Accessing Qrater  
Vlad has set up Qrater software for web-browser quality control, the software itself is described [here](https://doi.org/10.52294/001c.118616).  

To access the software, you need to run following commands:
ssh USERNAME_ON_LAB_MACHINE@10.75.1.26 -L 8080:127.0.0.1:8080  if you are at the MNI, or on McGill WiFi network (e.g. from home via McGill VPN)
or
ssh USERNAME_ON_LAB_MACHINE@10.75.1.26 -L 8080:127.0.0.1:8080 -J USERNAME_ON_BIC@login.bic.mni.mcgill.ca - to access system from outside (and without the VPN). 

after that you can open http://127.0.0.1:8080/ in your browser, it will show you Qrater login screen. You will have to create an account - just use the same username as on TNL system and choose any password you want.