## Description
_BasicScript_ represents the simplest form of a script. It allows to create scripts which don't need complicated mechanism of initialization (like in _CalloutScriptBase_). This script inherits from _ScriptBase_.

[Source code](https://github.com/LtFlash/LtFlash.Common/blob/master/LtFlash.Common/ScriptManager/Scripts/BasicScript.cs)

## Inheritance Hierarchy
* ScriptBase
    + BasicScript

## Members

### Functions

|Access|Name|Description|
|---|----|------------|
|public|_void_ __SetScriptFinished(bool completed)__|Sets _HasFinished_ to true, sets _Completed_ property to value of _completed_, calls _End()_ and stops the execution of the script.|

## Example

```csharp
class MyScript : BasicScript
{
    public override void Initialize()
    {
        //create entities etc.
    }

    public override void Process()
    {
        //code
        if(missionCompleted) SetScriptFinished(true);
    }

    public override void End()
    {
        //free your resources here
    }
}
```

## Remarks
* When you want to finish the script don't call _End()_ directly. Use _SetScriptFinished(bool)_ instead.