## Description
_AdvancedScriptManager_ offers superior control over your scripts. You might choose different initialization models, start delay, define an execution path of registered scripts. These features allow you to build complicated structure of subsequent scripts which might be a part of an independent story mode or a detective mod.

[Source code](https://github.com/LtFlash/LtFlash.Common/blob/master/LtFlash.Common/ScriptManager/Managers/AdvancedScriptManager.cs)
## Members

### Properties
|Access|Name|Description|
|---|---|---|
|public|_bool_ __IsRunning__|Returns __true__ if the instance is running.|
|public|_double_ __DefaultTimerIntervalMin__|Defines default minimal value of a timer interval for _TimerBased InitModel_.|
|public|_double_ __DefaultTimerIntervalMax__|Defines default maximal value of a timer interval for _TimerBased InitModel_.|
|public|_bool_ __AutoSwapFromSequentialToTimer__|If set to true any script with _InitModel.Sequential_ which finish unsuccessfully will change it's _InitModel_ to _TimerBased_.|
|public|_bool_ __HasFinished__|Returns __true__ if the scripts execution path has reached it's end.|
### Functions
|Access|Name|Description|
|---|---|---|
|public|_void_ __AddScript(Type typeOfIScript, IScriptAttributes attrib)__ + overloads|Adds a new script with it's attributes. Remember that a type of _typeOfIScript_ has to implement _IScript_ interface. Otherwise an exception will be thrown.|
|public|_void_ __Start()__|Starts executing scripts from the first on the list.|
|public|_void_ __StartScript(string id)__|Starts executing scripts from a script with given _id_.|
|public|_bool_ __HasScriptFinished(string id)__|Returns __true__ if a script with given _id_ has finished it's execution.|

## Example
```csharp
var manager = new AdvancedScriptManager();

var attrib1 = new ScriptAttributes("myScript1");
attrib1.InitModel = EInitModels.TimerBased;
attrib1.TimerIntervalMin = 60000;
attrib1.TimerIntervalMax = 180000;
attrib1.NextScripts.Add("myScript2");

manager.AddScript(typeof(MyScript1), attrib1);

var attrib2 = new ScriptAttributes("myScript2");
attrib2.InitModel = EInitModels.TimerBased;
attrib2.TimerIntervalMin = 60000;
attrib2.TimerIntervalMax = 180000;

manager.AddScript(typeof(MyScript), attrib2);

manager.Start();
```
