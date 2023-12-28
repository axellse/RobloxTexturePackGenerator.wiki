This guide is going to outline how to create a texture pack for Roblox using RobloxTexturePackGenerator.

## Prerequisites 
* Roblox Studio Installed ([Install Link](https://setup.rbxcdn.com/RobloxStudioInstaller.exe))
* RobloxTexturePackGenerator Installed ([Install Link](https://axell.me/rtpg/download.html))
* .NET Framework 4.8 Runtime ([Install Link](https://dotnet.microsoft.com/en-us/download/dotnet-framework/thank-you/net48-web-installer))
## Step 1: Creating your Material Variant.
1. Open up Roblox Studio by searching for it in Windows Search.
<img src="https://github.com/Axelanse/RobloxTexturePackGenerator/blob/main/images/step1.png?raw=true" height="350">

***
2. When Roblox Studio Starts, Press the "File" Button in the top left corner.
<img src="https://github.com/Axelanse/RobloxTexturePackGenerator/blob/main/images/step2.png?raw=true" height="350">  

***
3. Click "New" in the menu that opens.
<img src="https://github.com/Axelanse/RobloxTexturePackGenerator/blob/main/images/step3.png?raw=true" height="350">  

***
4. When Roblox studio finishes loading, it should look something like this. Click "Material Manager".
<img src="https://github.com/Axelanse/RobloxTexturePackGenerator/blob/main/images/step4.png?raw=true" height="350">  

***
5. A window like this should pop up. Click the ➕ icom in the top left corner.
<img src="https://github.com/Axelanse/RobloxTexturePackGenerator/blob/main/images/step5.png?raw=true" height="350">  

***
6. You should now be taken to this page with different Material Options. Click the one with the blue logo.
<img src="https://github.com/Axelanse/RobloxTexturePackGenerator/blob/main/images/step6.png?raw=true" height="350">  

***
7. A menu should pop up on your right hand side. Under General, Give your Texture pack a name. I called mine "MySuperCoolMaterial".
<img src="https://github.com/Axelanse/RobloxTexturePackGenerator/blob/main/images/step7.png?raw=true" height="350">  

***
8. Scroll down in the menu on your right and. Under "Texture Maps" and "Color", Click the upload button.
<img src="https://github.com/Axelanse/RobloxTexturePackGenerator/blob/main/images/step8.png?raw=true" height="350">  

***
9. Choose your file in the window that pops up and click Open. I chose this rusty texture i found online.
<img src="https://github.com/Axelanse/RobloxTexturePackGenerator/blob/main/images/step9.png?raw=true" height="350">  

***
10. Close the material manager window by clicking the ❌ in the top right corner.
<img src="https://github.com/Axelanse/RobloxTexturePackGenerator/blob/main/images/step10.png?raw=true" height="350">

## Step 2: Upload your model to Roblox

1. After closing the Material Manager. Head over to the "Explorer" Window and click the arrow next to "MaterialService".
<img src="https://github.com/Axelanse/RobloxTexturePackGenerator/blob/main/images/part2step1.png?raw=true" height="350">  

***
2. This will show all Material Variants. Right click the one you just created.
<img src="https://github.com/Axelanse/RobloxTexturePackGenerator/blob/main/images/part2step2.png?raw=true" height="350">  

***
3. In the right-click menu, Choose "Save to Roblox".
<img src="https://github.com/Axelanse/RobloxTexturePackGenerator/blob/main/images/part2step3.png?raw=true" height="350">  

***
4. This window should pop up. Tick the box labeled "Distribute on Marketplace".
<img src="https://github.com/Axelanse/RobloxTexturePackGenerator/blob/main/images/part2step4.png?raw=true" height="350">  

***
5. Click the "Submit" Button and wait for your model to upload.
<img src="https://github.com/Axelanse/RobloxTexturePackGenerator/blob/main/images/part2step5.png?raw=true" height="350">  

***
6. After your model has uploaded, Click the little copy icon next to your assetid. This will copy your id to the clipboard.
<img src="https://github.com/Axelanse/RobloxTexturePackGenerator/blob/main/images/part2step6.png?raw=true" height="350">  

## Step 3: Using the Texture Pack Generator
1. Find the folder you extracted when installing RobloxTexturePackGenerator. The folder should look something like this. Start the program called "Roblox Texture Pack Generator".
<img src="https://github.com/Axelanse/RobloxTexturePackGenerator/blob/main/images/part3step1.png?raw=true" height="350">  

***
2. If you get a popup telling you the program is unknown, Click "More Information" and then "Run anyways".
<img src="https://github.com/Axelanse/RobloxTexturePackGenerator/blob/main/images/part3step2.png?raw=true" height="350">  

***
3. After the software starts, paste (CTRL + V) your id into the box labeled "Enter Model Id".
<img src="https://github.com/Axelanse/RobloxTexturePackGenerator/blob/main/images/part3step3.png?raw=true" height="350">  

***
4. Click the "Generate FFlags" button.
<img src="https://github.com/Axelanse/RobloxTexturePackGenerator/blob/main/images/part3step4.png?raw=true" height="350">  

***
5. Once the program finishes, your done! You can close it and Roblox Studio. If you found it helpful you can star the repository or [follow me](https://axell.me/follow) on github.
<img src="https://github.com/Axelanse/RobloxTexturePackGenerator/blob/main/images/part3step5.png?raw=true" height="350">  

## Issues
If your running into errors make sure that: 
* Roblox is closed and you only have one instance of the Roblox Texture Pack Generator open.
* You havent messed with your "ClientAppSettings.json" File and theres no syntax error in your "ClientAppSettings.json" file. [Clear your fflags and fix this issue here.](https://github.com/Axelanse/RobloxTexturePackGenerator/blob/main/basefiles/FixFFlags.exe)

If you still get an error, open an issue [here](https://github.com/Axelanse/RobloxTexturePackGenerator/issues).