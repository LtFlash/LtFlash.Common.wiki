_ScriptBase.Status_ is a property member of _ScriptBase_. It represents a variable of type that implements _IScriptStatus_ which stores parameters used by script managers to determine how to cooperate with said script.

_IScriptStatus_ contains of the following members:
* __string Id__: defines an unique identifier of a script,
* __double TimerIntervalMax__: 
* __double TimerIntervalMin__
* __List<string> NextScripts__
* __List<string>> ScriptsToFinishPriorThis__:
* __EInitModels InitModel__: the way of starting the script by the AdvancedScriptManager.
