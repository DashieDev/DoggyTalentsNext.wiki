# How to Contribute to our beloved Doggy Talents Next!
----------- 
**Difficulty:** :bone::bone::bone::bone:
- **Required Software:**
  -  Visual Studio Code (free). https://code.visualstudio.com/download
  -  Github for Desktop (free). https://desktop.github.com/
- **Required Knowledge:**
  - Need to have basic/advanced coding knowledge.
  - Need to know how to push/pull commits, pull requests from your own fork on Github. 
------------
- First Download VSC and Github for Desktop (links provided above).
- If you don't have a Github Account, create one:
  ![image](https://github.com/DashieDev/DoggyTalentsNext/assets/122363761/ea17fb55-0199-4b45-a5b3-faf69b710348)

- After you log in to Github for Desktop, you can start **Cloning repository.**
  ![image](https://github.com/DashieDev/DoggyTalentsNext/assets/122363761/6f8a15f3-4a9d-40d5-8820-de8e23877015)

  or

  ![image](https://github.com/DashieDev/DoggyTalentsNext/assets/122363761/e3e41cf9-9bca-4a36-a1b4-45aee2f52585)
- Go to URL
  ![image](https://github.com/DashieDev/DoggyTalentsNext/assets/122363761/1ca6badb-538b-4b12-a31d-4fa73c7421f5)

    - First box: https://github.com/DashieDev/DoggyTalentsNext
    - Second box: Make an empty folder (make sure the folder is named properly in English). That'll be the location for the project.
- After the cloning, you'll be greeted with this interface.
  ![image](https://github.com/DashieDev/DoggyTalentsNext/assets/122363761/2060a490-bdf4-42e0-9811-06b676fb1a7f)

- Click on Current branch, and head to the version in which you want to contribute to (I'll pick the 1.20-debug branch).

  ![image](https://github.com/DashieDev/DoggyTalentsNext/assets/122363761/dee043e2-aac5-4c3a-b906-f47b5a7647ab)

***Note:*** Make sure you pick a branch that has `-debug` suffix **not `-master`**

- Open in VSC.
  ![image](https://github.com/DashieDev/DoggyTalentsNext/assets/122363761/c0987850-71aa-4e50-a8ad-dd8040345102)

- After you click Yes on the Trust the Authors confirmation. VSC will recommend you to install these extensions as well as JDK (Java Development Kit). The first one is **mandatory**.
![image](https://github.com/DashieDev/DoggyTalentsNext/assets/122363761/64f78bc6-5891-47cc-916c-86b2a5284794)

- Open New Terminal.

![vuftuk](https://github.com/DashieDev/DoggyTalentsNext/assets/122363761/8989d3ef-5075-4d6a-8072-ac035ae940d4)

- Run `./gradlew build` and let it finish.
  - If you encounter this error: 
  
  ![image](https://github.com/DashieDev/DoggyTalentsNext/assets/122363761/e383ef01-1c4f-4ae0-b894-7cbc36f95b8d)

  - Solution: https://stackoverflow.com/questions/64359564/error-java-home-is-not-set-and-no-java-command-could-be-found-in-your-flutter
  
  Otherwise it should look like this.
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

- After this step, you should see Minecraft boots up along with DTN. 

-------
I hope you find this guide helpful, feel free to ask any questions during the process of conversion (or maybe later on, i don't mind xD).

**Good luck!!! がんばってね〜！(⁠｡⁠•̀⁠ᴗ⁠-⁠)⁠✧**

![dt_dev_design](https://github.com/DashieDev/DoggyTalentsNext/blob/1.19.2-master$wiki/images/dt_p_d.png?raw=true)

