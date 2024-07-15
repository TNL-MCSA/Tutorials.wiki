## Navigating through files

In the command prompt, you are by default working from the home directory on your drive.  
First, you may list files in the current directory using `ls`  
This will display everything, so the list may be long. If it's too long, you can always press `CTRL + C` to interrupt the current command.  

To move throughout the directories, use `cd`. For example:  
`cd /home/minc/Desktop/FEOBV/analyses/`  
This will bring me from the home directory to my FEOBV analyses directory.

Now, if I use `ls`, it will display everything in my analyses directory.  
It's also possible to display the content of another file with `ls path/to/your/folder/`  
To go back, use `..`, for example:  
`cd ../../MK6240/analyses/`  
This will bring me 2 directories out from the current directory - the Desktop - then into a different analyses folder.