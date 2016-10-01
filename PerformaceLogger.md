## Description
_PerformanceLogger_ is a tool class which can be used for profiling your code to determine execution times of blocks of code.

[Source code](https://github.com/LtFlash/LtFlash.Common/blob/master/LtFlash.Common/Logging/PerformanceLogger.cs)

## Members
### Constructors
|Name|Description|
|---|---|
|__PerformanceLogger__(_string_ __pathToSaveTo__, _int_ __bufLen__)||

### Functions
|Access|Name|Description|
|---|---|---|
|public|_void_ __LogPerformanceStart__(_string_ __id__)||
|public|_void_ __LogPerformanceStop__(_string_ __id__, _string_ __description__, _int_ __attempts__)||

## Example
```csharp
class MyScript : BasicScript
{
    PerformanceLogger pf = new PerformanceLogger(".\Plugins\MyPlugin\Performance.log", 300);

    public override void Initialize()
    {
        pf.LogPerformanceStart("init");
        //create entities etc.
        pf.LogPerformanceStop("init", "MyScript.Initialize", 1);
    }

    public override void Process()
    {
        //code
        pf.LogPerformanceStart("proc");
        //performance critical code
        pf.LogPerformanceStop("proc", "MyScript.Process.Critical", 20); //save average time of 20 attempts

        if(missionCompleted) SetScriptFinished(true);
    }

    public override void End()
    {
        //free your resources here
    }
}
```