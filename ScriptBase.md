Base class for all script classes. It contains basic properties, declares abstract members and implements functions which are used by derived classes: _BasicScript_, _CalloutScriptBase_ etc.
### Members
* _bool_ __HasFinished__: 
* _bool_ __Completed__:
* _bool_ __HasFinishedSuccessfully__: HasFinished && Completed;
* _bool_ __HasFinishedUnsuccessfully__: HasFinished && !Completed;
* _bool_ __IsRunning__:
* [IScriptStatus Status](https://github.com/LtFlash/LtFlash.Common/wiki/ScriptBase.Status)