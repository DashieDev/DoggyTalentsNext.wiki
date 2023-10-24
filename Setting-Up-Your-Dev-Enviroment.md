> To get started modding or working on the source code, a crucial part is to set up a good dev environment so that you can utilize its features and tools to better assist in the code. 
> 
> **- DashieDev -**


# How to setup your Dev-ing environment!
-----------
- *Disclaimer:* This tutorial is for starting a fresh mod project, if you want to contribute to DTN instead. [Click here!](https://github.com/DashieDev/DoggyTalentsNext/wiki/Contributing-To-The-Base-Project)
----------- 
**Difficulty:** :bone::bone::bone::bone:
- **Required Software:**
  -  Visual Studio Code (free). https://code.visualstudio.com/download
- **Required Knowledge:**
  - Need to have basic coding knowledge.
------------
- First, download Forge (the recommended version): https://files.minecraftforge.net/net/minecraftforge/forge/

  and other nescessary softwares.
- Pick a folder which is your workspace folder (Right click the folder and Open with VSCode later) then place all of the content here.
  *Make sure your folder's name isn't containing special symbols*
- Setting up VSC-Java environment: 
  - Extension Pack for Java.
  - Gitlens (Optional).
  - Gradle for Java (Optional).

  ![image](https://github.com/DashieDev/DoggyTalentsNext/assets/122363761/29d6c5ca-778a-45fb-a770-ad993821c053)

- Download Java Development Kit (JDK): https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html (for Windows, it's recommended to install the MSI Installer)
- Install Git: https://git-scm.com/downloads
- Go to Terminal (Windows Powershell) and type `java --version`.
  
  ![jtr](https://github.com/DashieDev/DoggyTalentsNext/assets/122363761/f4646c78-67c1-4da2-a969-1212069a84d5)
 You should see Java has been installed on your PC.
- Extract all of the content of the Forge MDK (Mod Development Kit) to a folder of your choice.
- Open the folder with VSC.
  
  ![yiguf](https://github.com/DashieDev/DoggyTalentsNext/assets/122363761/880c7d9b-316f-4d1b-a673-88cb19bb02fa)
  You'll see this at the bottom right corner.

- Open New Terminal.

![vuftuk](https://github.com/DashieDev/DoggyTalentsNext/assets/122363761/8989d3ef-5075-4d6a-8072-ac035ae940d4)

- Run `./gradlew build` and let it finish.
  
  ![yfulf](https://github.com/DashieDev/DoggyTalentsNext/assets/122363761/40bbd57d-6f17-486b-a441-b06fb466d4f0)

- Run `./gradlew genVSCodeRuns`.
  ![k gii](https://github.com/DashieDev/DoggyTalentsNext/assets/122363761/d38ff0f1-2307-44fa-89e8-9b9544c6e6cd) 
- If you done it correctly, there should be a `.vscode` folder in your project.
- Go to settings.json (shortcut `Ctrl+P`)
- "java.gradle.buildServer.enabled": "off". Remember to add a comma at the end of the line above.
  
  ![image](https://github.com/DashieDev/DoggyTalentsNext/assets/122363761/01bb6801-ecb8-4352-8e28-aa219bfabc65)

- Reload your project. (there should be a notification board pops up at the bottom right corner.)
- `Ctrl+P` + `> Java: Clean Java Language Server Workspace`.
- Press `f5`.

- After this step, you should see Minecraft boots up. 
------------
I hope you find this guide helpful, feel free to ask any questions during the process (or maybe later on, i don't mind xD).

**Good luck!!! がんばってね〜！(⁠｡⁠•̀⁠ᴗ⁠-⁠)⁠✧**

![dt_dev_design](https://github.com/DashieDev/DoggyTalentsNext/blob/1.19.2-master$wiki/images/dt_p_d.png?raw=true)

------------
See more on Forge stuffs:
https://docs.minecraftforge.net/en/1.20.x/