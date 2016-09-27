## Description
_ScriptStartControllers_ are responsible for deciding if a parent script can be started by a script manager. The conditions can be pre-defined by the used. The extensibility is provided by a simple _IStartScriptController_ interface which contains only one member: _bool_ __CanBeStarted()__.

## List of available controllers

|Name|Description|
|---|---|
|UnconditionalStartController|Always allows a script to be started.|
|DelayedStartController|Allows a script to be started after defined amount of time.|
|ProximityStartController|Allows a script to be started when a player is located close enough to a target location.|
|HoursRangeStartController|A parent script can be started only if the current daytime is within the predefined range.|
|AreaBasedStartController|If a player is in one of predefined zones a script can be run.|

## Example
This example shows how to allow _MyScript_ to be started only between 10PM and 6AM:
```csharp
class MyScript : BasicScript
{
    protected override IScriptStartController StartController
        => new HoursRangeStartController(TimeSpan.Parse("22:00"), TimeSpan.Parse("06:00"));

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