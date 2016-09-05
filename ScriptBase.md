## Description
Base class for all script classes. It contains basic properties, declares abstract members and implements functions which are used by derived classes: _BasicScript_, _CalloutScriptBase_ etc.

[Source code](https://github.com/LtFlash/LtFlash.Common/blob/master/LtFlash.Common/ScriptManager/Scripts/ScriptBase.cs)

## Members

### Properties
|Access|Name|Description|
|----|----|-----------|
|public|_bool_ __HasFinished__||
|public|_bool_ __Completed__||
|public|_bool_ __HasFinishedSuccessfully__|Returns _HasFinished_ && _Completed_|
|public|_bool_ __HasFinishedUnsuccessfully__|Returns _HasFinished && !Completed_|
|public|_bool_ __IsRunning__|Equals true if the script is being executed.|
|public|[_IScriptStatus_ __Attributes__](https://github.com/LtFlash/LtFlash.Common/wiki/ScriptBase.Attributes)||
|protected virtual|_IScriptStartController_ __StartController__|Holds instance of a start contoller.|
|protected|_Vector3_ __PlayerPos__|Returns current position of a player.|

### Functions

|Access|Name|Description|
|----|----|----|
|public|_bool_ __CanBeStarted()__|Returns bool value which shows if the _StartController_ allows the script to be started|
|public|_void_ __Start()__|It starts executing the script without checking if _CanBeStarted()_|
|public|_void_ __Stop()__|Stops the script.|
|protected|_void_ __AddStage(Action stage)__||
|protected|_void_ __ActivateStage(Action stage)__||
|protected|_void_ __DeactivateStage(Action stage)__||
|protected|_void_ __SwapStages(Action toDisable, Action toEnable)__||
|protected abstract|_void_ __Initialize()__||
|protected abstract|_void_ __Process()__||
|protected abstract|_void_ __End()__||