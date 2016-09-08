## Description
_ProcessHost_ is a tool class which can replace classic methods of controlling
blocks of code inside a loop like swich...case with enum or if with bool
flags. The class stores registered functions and calls active ones inside a
loop within _GameFiber_.

[Source code](https://github.com/LtFlash/LtFlash.Common/blob/master/LtFlash.Common/Processes/ProcessHost.cs)

## Members
### Properties
|Access|Name|Description|
|---|---|---|
|public|_bool_ __IsRunning__|Returns true if an instance is running.|
|public|bool [Action]|Indexer which allows to get and set a state of a process.|

### Functions
|Access|Name|Description|
|---|---|---|
|public|_void_ __Start()__|Start running processes.|
|public|_void_ __Stop()__|Stops running processes.|
|public|_void_ __AddProcess(Action proc)__||
|public|_void_ __AddProcess(Action proc, bool isActive)__||
|public|_void_ __ActivateProcess(Action proc)__||
|public|_void_ __DeactivateProcess(Action proc)__||
|public|_void_ __SwapProcesses(Action toDisable, Action toEnable)__||
|public|_void_ __Process()__|Might be called from outside loop, to run processes. In that case do not use _Start()_|

## Remarks
* _AddProcess(...)_ is optional, in case a function you want to activate as a process does not exist on an internal list it will be added to it automatically.

## Example
```
class MyScript : BasicScript
{
    private ProcessHost procHost = new ProcessHost();

    public override void Initialize()
    {
        procHost.Start();
        procHost.ActivateProcess(Stage1);
    }

    private void Stage1()
    {
        procHost.SwapProcesses(Stage1, Stage2);
    }

    private void Stage2()
    {
        procHost[Stage2] = false;
        procHost[Stage3] = true;
    }

    private void Stage3()
    {
        procHost.DeactivateProcess(Stage3);
    }
    
    public override void Process()
    {
    }

    public override void End()
    {
        procHost.Stop()
    }
}
```
The following is the equivalent using switch...case:
```
class MyClass
{
    private enum Stages
    {
        Stage1,
        Stage2,
        Stage3,
        None, 
    }
    
    private Stages stage = Stages.Stage1;    

    public override void Initialize()
    {
    }

    public override void Process()
    {
        switch(stage)
        {
            case Stage1:
                stage = Stages.Stage2;
                break;
            case Stage2:
                stage = Stages.Stage3
                break;
            case Stage3:
                stage = Stages.None;
                break;
            default:
                break;
        }
    }

    public override void End()
    {
    }
}
```