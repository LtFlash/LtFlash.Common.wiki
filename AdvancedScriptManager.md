## Description
_AdvancedScriptManager_ offers superior control over how your scripts are managed. You might choose different initialization models, start delay, define an execution path of registered scripts.

[Source code](https://github.com/LtFlash/LtFlash.Common/blob/master/LtFlash.Common/ScriptManager/Managers/AdvancedScriptManager.cs)
## Members

### Properties
|Access|Name|Description|
|---|---|---|
|public|_bool_ __IsRunning__||
|public|_double_ __DefaultTimerIntervalMin__||
|public|_double_ __DefaultTimerIntervalMax__||
|public|_bool_ __AutoSwapFromSequentialToTimer__||
|public|_bool_ __HasFinished__||
### Functions
|Access|Name|Description|
|---|---|---|
|public|_void_ __AddScript(Type typeOfIScript, IScriptAttributes attrib)__ + overloads||
|public|_void_ __Start()__||
|public|_void_ __StartScript(string id)__||
|public|_bool_ __HasScriptFinished(string id)__||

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
```
