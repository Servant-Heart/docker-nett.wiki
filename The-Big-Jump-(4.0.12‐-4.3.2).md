Now that we're done with that detour, let's rebuild and restart our Docker containers with the Moodle 4.3.2 directory in the `code` docker volume. Recall that this folder is the one where we have attempted to re-add all of the NETT functionality. Once again, make sure you're using the correct PHP version! That is, for 4.3.2, use 8.2. After starting the containers, accessing NETT at `localhost:8080`, and confirming that I want to begin the upgrade, we find that our detour was well worth it.  
  
![image](https://github.com/user-attachments/assets/e78f5166-3b19-4a3c-acef-6537476396d3)
  
The moral of the story: 4.0.0 < 3.8.11 < 4.0.12. By the way, under "Other Checks" there is this warning: 
  
![image](https://github.com/user-attachments/assets/ae97f72b-d7af-4896-937e-ae599de3d84f)
  
This is just the product of our local development environment. We are good to proceed to the Plugin Check. 
  
![image](https://github.com/user-attachments/assets/7ef516d3-f8cd-4843-be01-0c57fd0cb539)
  
Many of these notifications are `To be upgraded`, `To be installed`, and `To be deleted` -- Moodle will handle these for us. Here is our only real issue. 
  
![image](https://github.com/user-attachments/assets/0d7dea39-ae51-4d40-9bfd-471b4ecf3d92)
  
I did fix this during the detour, but that version of the plugin was for Moodle 4.0-4.1. Moodle 4.3.2 calls for another update, which is fine. Though also means that we'll have to update it again if/when we jump to 4.4. Though I predict that new Moodle features will allow us to uninstall this plugin.  
  
After installing this plugin, at the bottom of the Plugin Check, we are met with this:  
  
![image](https://github.com/user-attachments/assets/c628f915-1820-4f3c-81cf-2ce18ae7da19)
  
The `Upgrade Moodle database now` should handle the rest of the upgrade (sans debugging). And, amazingly, it worked for me without any problems! The only pitfall I came across was this warning: 

![image](https://github.com/user-attachments/assets/a137f868-01d1-4c22-9118-35b9bb4ad0da)
  
I'm not sure if we even use this feature, in honesty. We'll see if we have to fix it. After clicking `Continue` at the bottom of the page, we are met with the NETT login  

![image](https://github.com/user-attachments/assets/7d53a13c-f8ad-4f5b-a4fb-9126d2990cfd)
  
... and already have an error to fix. And there are many more! This is where I will get the rest of the team involved. 