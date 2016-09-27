## Description
A script that is very similar to _Callout_ class known from LCPD:FR and LSPD:FR. Refinements and extended functionality makes it easier to create independent callouts.

[Source code](https://github.com/LtFlash/LtFlash.Common/blob/master/LtFlash.Common/ScriptManager/Scripts/CalloutScript.cs)

## Members
### Properties
|Access|Name|Description|
|---|---|---|
|public|_bool_ __PlaySoundPlayerClosingIn__|Determines if _SoundPlayerClosingIn_ will be played when a player will be closer than _DistanceSoundPlayerClosingIn_ to the callout position.|
|public|_float_ __DistanceSoundPlayerClosingIn__||
|public|_SoundPlayer_ __SoundPlayerClosingIn__||
|protected|_Keys_ __KeyAcceptCallout__||
|protected|_double_ __Timeout__|Defines how long the script will wait for a player to accept it.|
### Functions
|Access|Name|Description|
|---|---|---|
|public|_void_ __SetScriptFinished(bool completed)__||
|protected|_void_ __ShowAreaBlip(Vector3 position, float radius, bool zoomOutMinimap = true, bool flashMinimap = true)__||
|protected|_void_ __ShowAreaWithRoute(Vector3 position, float radius, Color color)__||
|protected|_void_ __RemoveAreaBlipWithRoute()__||
|protected|_void_ __DisplayCalloutInfo(string text)__||
|protected|_void_ __DisplayCalloutInfo(string textureDictionaryName, string textureName, string title, string subtitle, string text)__||

## Example
```

```