### Install UnrealEngine

REF: https://docs.unrealengine.com/latest/INT/Platforms/Linux/BeginnerLinuxDeveloper/SettingUpAnUnrealWorkflow/1/index.html

* Register for unreal engine account
```
https://www.unrealengine.com/register
```
* Link github account to unrealengine account 
```
https://www.unrealengine.com/account/connected
```
* Go to `https://github.com/EpicGames`and accept an invitation then you will able to see an UnrealEngine repository

* Clone Unreal in your favorite folder and build it
```
# go to the folder where you clone GitHub projects
git clone -b 4.18 https://github.com/EpicGames/UnrealEngine.git
cd UnrealEngine
./Setup.sh
./GenerateProjectFiles.sh
make
```