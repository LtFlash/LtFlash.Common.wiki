Base class for all script classes. It contains basic properties, declares abstract members and implements functions which are used by derived classes: _BasicScript_, _CalloutScriptBase_ etc.
### Members
* bool HasFinished
* bool Completed
* bool HasFinishedSuccessfully => HasFinished && Completed;
* bool HasFinishedUnsuccessfully => HasFinished && !Completed;
* bool IsRunning
* IScriptStatus Status