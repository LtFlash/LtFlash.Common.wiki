_BasicScript_ represents the simplest form of a script. It allows to create scripts which don't need complicated mechanism of initialization (like in _CalloutScriptBase_). This script inherits from _ScriptBase_.

## Members

### Functions

|Name|Description|
|----|------------|
|SetScriptFinished(bool completed)|Sets _HasFinished_ to true, sets _Completed_ property to value of _completed_, calls _End()_ and stops the execution of the script.|

## Example

```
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