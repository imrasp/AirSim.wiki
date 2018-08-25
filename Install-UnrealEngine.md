### Install UnrealEngine
 
1. Register for an Unreal Engine account using the same email as Github account
```
https://www.unrealengine.com/register
```
2. Link Github account to Unreal Engine account  
```
https://www.unrealengine.com/account/connected
```
3. Go to `https://github.com/EpicGames`and accept an invitation then you will able to see an UnrealEngine repository
![](https://user-images.githubusercontent.com/23768684/44615359-da728600-a862-11e8-8da1-4c393523dc91.png)
4. Clone Unreal in your favorite folder and build it
```
# go to the folder where you clone GitHub projects
git clone -b 4.18 https://github.com/EpicGames/UnrealEngine.git
cd UnrealEngine
./Setup.sh
./GenerateProjectFiles.sh
make
```

***

### ERRORs
```
fatal: repository 'https://github.com/EpicGames/UnrealEngine.git/' not found
```
Solution: Check step 3
***

REF:
- https://www.unrealengine.com/en-US/ue4-on-github
- https://docs.unrealengine.com/latest/INT/Platforms/Linux/BeginnerLinuxDeveloper/SettingUpAnUnrealWorkflow/1/index.html