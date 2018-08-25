### Install UnrealEngine
 
* Register for unreal engine account using same email as github account
```
https://www.unrealengine.com/register
```
* Link github account to unrealengine account  
```
https://www.unrealengine.com/account/connected
```
* Go to `https://github.com/EpicGames`and accept an invitation then you will able to see an UnrealEngine repository
![](https://user-images.githubusercontent.com/23768684/44615359-da728600-a862-11e8-8da1-4c393523dc91.png)
* Clone Unreal in your favorite folder and build it
```
# go to the folder where you clone GitHub projects
git clone -b 4.18 https://github.com/EpicGames/UnrealEngine.git
cd UnrealEngine
./Setup.sh
./GenerateProjectFiles.sh
make
```

***

REF:
- https://www.unrealengine.com/en-US/ue4-on-github
- https://docs.unrealengine.com/latest/INT/Platforms/Linux/BeginnerLinuxDeveloper/SettingUpAnUnrealWorkflow/1/index.html