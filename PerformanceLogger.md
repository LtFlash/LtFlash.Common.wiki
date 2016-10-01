## Description
_PerformanceLogger_ is a tool class which can be used for profiling execution times of blocks of code.

[Source code](https://github.com/LtFlash/LtFlash.Common/blob/master/LtFlash.Common/Logging/PerformanceLogger.cs)

## Members
### Constructors
|Name|Description|
|---|---|
|__PerformanceLogger__(_string_ __pathToSaveTo__, _int_ __bufLen__)|Initializes a new instance of the class. _pathToSaveTo_ defines the log file location, _bufLen_ is lenght of a buffer that contains lines of text that are supposed to be saved to the log file.|

### Functions
|Access|Name|Description|
|---|---|---|
|public|_void_ __LogPerformanceStart__(_string_ __id__)|Marks the beginning of a tested block. _id_ is a unique text identifier of that block, it is NOT saved to a log file.|
|public|_void_ __LogPerformanceStop__(_string_ __id__, _string_ __description__, _int_ __attempts__)|Marks the end of a tested block. _description_ will be saved to file to distinguish between different blocks. _attempts_ is a number of attempts before an execution time is added to a buffer and saved to file. When _attempts_ > 1 an average time of attempts is saved.|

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

## Remarks
* An example of a log entry:
`[2016-10-1 | 21:14:22.4083467] FPS: 31 | CSI.Process | x20 | 00:00:00.0001600 |`