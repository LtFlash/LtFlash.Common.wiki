## Description
_ScriptBase.Attributes_ is a property member of _ScriptBase_. It represents a variable of type that implements _IScriptAttributes_ which stores parameters used by script managers to determine how to cooperate with said script.

## Members
|Access|Name|Description|
|----|----|----|
|public|_string_ __Id__|Defines an unique identifier of a script.|
|public|_double_ __TimerIntervalMax__|Maximal interval to calculate random interval by timer-based starters.|
|public|_double_ __TimerIntervalMin__|Minimal interval.|
|public|_List\<string\>_ __NextScripts__|List of _Ids_ of scripts that will be started after the current one.|
|public|_List\<List\<string\>\>_ __ScriptsToFinishPriorThis__|Defines scripts which are necessary to be successfully finished before starting this script.|
|public|_EInitModels_ __InitModel__|The way of starting the script by the _AdvancedScriptManager_.|

## Remarks
The _Attributes_ property might be used to dynamically change the path of execution within list of scripts registered to _AdvancedScriptManager_. It can be achieved by editing the content of _NextScripts_ list. Make sure entries on the list are not doubled!

## Example:
### Next script to start
```
public override void Process()
{
    if(optionOne) this.Attributes.NextScripts.Add("script1");
    else this.Attributes.NextScripts.Add("script2");
}
```
In this example when `optionOne == true` the next script will be "script1", otherwise "script2" will be started when this script finish it's execution.

### Setting scripts required to be completed
You can define which scripts has to be completed before the parent script will be started. You are allowed to configure multiple different sets which is useful when the parent script is a part of more than one execution sequence.
```
List<List<string>> scripts = new List<List<string>>();
scripts.Add(new List<string>{ "morgue", "ncic" });
scripts.Add(new List<string>{ "relatives" });

myCallout.Attributes.ScriptsToFinishPriorThis = scripts;
```
In the presented example _myCallout_ will be started only when (("morgue" AND "ncic") OR "relatives") scripts are completed.