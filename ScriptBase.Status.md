_ScriptBase.Status_ is a property member of _ScriptBase_. It represents a variable of type that implements _IScriptStatus_ which stores parameters used by script managers to determine how to cooperate with said script.

_IScriptStatus_ contains of the following members:
* __string Id__: defines an unique identifier of a script,
* __double TimerIntervalMax__: maximal interval to calculate random interval by timer-based starters,
* __double TimerIntervalMin__: minimal interval,
* __List<string> NextScripts__: list of id's of scripts that will be started after the current one,
* __List<string>> ScriptsToFinishPriorThis__: defines scripts which are necessary to be successfully finished before starting this script,
* __EInitModels InitModel__: the way of starting the script by the AdvancedScriptManager.
