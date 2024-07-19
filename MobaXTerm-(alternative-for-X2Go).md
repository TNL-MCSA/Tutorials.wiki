By Brandon J. Hall  
Uploaded & edited by Etienne Aumont

## Rationale

What it is:  
* A replacement for X2Go that allows for remote access to server environments, such as the TNL server or Compute Canada.  
* Rather than replicate a desktop environment, it has terminal and a handy file GUI that allows you to open, edit, download, and upload files between the server and your local machine.  
* Forwards the display from your server to your local machine (crucial for visualizing data).  

## Download and installation

* Available for Windows only. Mac users can use their native terminal, or software like [Tabby](https://tabby.sh/) (subject of a future tutorial)
* Download the Home Edition from the MobaXTerm website: https://mobaxterm.mobatek.net/download.html
* Install it in the default location in Programs with the default settings

## Connecting to a host

**Step 1: setting up a new host connection **  
If you are on the McGill WPA wifi, you do not need a VPN. If you are not on that wifi, you will need to use the [Cisco Secure Client VPN] (https://www.cisco.com/site/us/en/products/security/secure-client/index.html) to connect to securevpn.mcgill.ca  
After opening MobaXTerm, open the “Sessions” menu on the top left. Click “New Session”  
* Select “SSH” to determine your session type  
* Under “Basic SSH Settings”, you will need to fill out the “Remote Host” and “Specify username” fields.  
  * The Remote Host is the IP address of the computer you would like to connect to in order to access the server.  
  * An IP address list will be available in a private GitHub TNL repository  
  * If connecting to a TNL computer, use your own TNL username  
* Press OK to save this configuration. You will now have a new shortcut for this connection on the left side whenever you open MobaXTerm  

![Connecting](https://github.com/user-attachments/assets/7141598c-ca9a-4bf6-913d-28ccb767cdf5)

**Step 2: connecting to the host**  

Click on your new shortcut to open a new tab in MobaXTerm, where you will be prompted to enter your password. Enter it and voila! You are connected!  
Once you have connected, find the check-box in the lower left of your screen labeled “Follow terminal folder”. Click that. It will allow the file GUI to match the contents of your location on the terminal.   

![Setting up](https://github.com/user-attachments/assets/ab19a07d-21b6-4c32-90fb-fcb801c44c51)

Now, when you navigate to a location on a server, you’ll be able to see the directories and files constantly in the left-side GUI.  
There are download and upload buttons in the file viewer GUI to exchange data from your local machine and the server with ease. There is even drag-and-drop functionality. To open files without downloading them locally, you can double-click files to open and edit them, and then save them to the server.  

![Navigating](https://github.com/user-attachments/assets/4ed7a157-7c18-46b6-9b22-67871035e0e9)

