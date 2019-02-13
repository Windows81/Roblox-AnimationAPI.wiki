# Introduction
**Animation API** is a comprehensive collection of Lua functions that allows one to easily manipulate camera and character controls in order to assist with machinema making.  This library has been designed to facilitate programmers to control everything in a scene without having to consult other APIs.  It can be installed as a plugin from the [Rōblox catalogue](https://www.roblox.com/catalog/2723483316/redirect) or inserted as a `Script` into either the game's `Workspace` or `ServerScriptService` services (server-side).  All the public functions that this API uses are stored in ``_G.AnimationAPI``; note that the library isn't loaded immediately, so make sure to execute the following code before a script accesses the API:
```lua
while not _G.AnimationAPI do wait() end
```
It is recommended that you assign a script-local variable to the library once it has finished loading, preferably one that is distinctive from other variables in code.
```lua
local AnimAPI = _G.AnimationAPI
```
***

# Methods
All functions are asynchronous and throw unhandled exceptions when either an action is not possible or when any of the arguments to a given method are either invalid or missing for its signatures.  Likewise, every API function is accessed through a dot rather than through a colon: `AnimAPI.PlayCharacterAnimation()` is valid, as `AnimAPI:PlayCharacterAnimation()` isn't.

Most methods receive named arguments encapsulated into a table, so that the order in which the argument are typed is flexible.  Many functions allow different combinations of arguments to be configured (varying method signatures).  For instance, these two snippets are both valid calls to the same method:
```lua
AnimAPI.GenerateCharacter{ UserID = 1630228 }
```
```lua
AnimAPI.GenerateCharacter{ Appearance = game.workspace.CharacteAppearance }
```

Also consider that Animation API automatically converts between similar types of objects (i.e. Vector3 and CFrame), so these two snippets will perform the same task:
```lua
AnimAPI.Tween{
	ToValue = CFrame.new(1, 2, 7),
	Object = game.workspace.Part,
	Property = 'CFrame'
}
```
```lua
AnimAPI.Tween{
	ToValue = Vector3.new(1, 2, 7),
	Object = game.workspace.Part,
	Property = 'CFrame'
}
```

***

## PlayCharacterAnimation
**``Character [Character], AnimName [String]``** » *Plays a named character animation (such as 'run' and 'climb') on said 
character.*

**``Character [Character], AnimSequence [KeyframeSequence]``** » *Plays a KeyframeSequence on said character.  **This option is only available in Studio.***

**``Character [Character], AnimID [Long Integer ≥ 1]``** » *Plays an animation from an ID on said character.*

## StopCharacterAnimation
**``{SINGLE ARGUMENT [Model]}``** » *Stops current action from ``PlayCharacterAnimation``.*

## GenerateCharacter
**``CFrame [CFrame] = CFrame.new(), Parent [Instance] = game.workspace, Rig [HumanoidRigType or nil], UserID [Long Integer ≥ 1]``** » *Generates a character with a given rig type from a specified Rōblox user's appearance.*

**``CFrame [CFrame] = CFrame.new(), Parent [Instance] = game.workspace, Rig [HumanoidRigType or nil], Appearance [Model]``** » *Generates a character with a given rig type from a model that contains appearance information  (preferably generated from ``AnimAPI.GetAppearance()``).*

## DressUpRig
**``Character [Character], UserID [Long Integer ≥ 1]``** » *'Dresses up' an empty rig with a specified Rōblox user's appearance.*

**``Character [Character], Appearance [Model]``** » *'Dresses up' an empty rig from a model that contains appearance information (preferably generated from ``AnimAPI.GetAppearance()``).*

## GetAppearance
**``UserID [Long Integer ≥ 1]``** » *Retrieves model containing the assets which the player is wearing, that can be used as an ``Appearance`` parameter in some methods.*

## SetPremadeState
**``Character [Character], State [HumanoidStateType or nil]``** » *Utilises Rōblox's ChangeState API to force-set the Humanoid's state.  If `State` is set to `nil`, all states will be re-enabled.  Setting the `State` to `None` will however disable all states.*

## Tween
**``Object [Instance or "Camera"], ToValue [Variant], Property [String], TweenInfo [TweenInfo]``** » *Gradually adjusts the value of the `Object`'s property whose index is `Property` to `ToValue`, using settings from `TweenInfo`.*

**``Object [Instance or "Camera"], ToValue [Variant], Property [String], Time [Float ≥ 0] = 1, EasingStyle [EasingStyle] = Linear, EasingDirection [EasingDirection] = InOut, RepeatCount [Integer ≥ 0] = 0, Reverses [Boolean] = false, DelayTime [Float ≥ 0] = 0``**

*Gradually adjusts the value of the `Object`'s property whose index is `Property` to `ToValue`, utilising properties from [TweenInfo](http://wiki.roblox.com/index.php?title=TweenInfo).*

If you intend on modifying multiple properties at once, you could call the function twice using different argument-groups like so.  Notice that some of the arguments were written differently (i.e. `EasingDirection`) between both calls.
```lua
AnimAPI.Tween{
	Object = game.workspace.Part,
	Property = 'CFrame', ToValue = CFrame.new(0, 10, 0),
	Time = 1, EasingDirection = 'InOut',
}
AnimAPI.Tween{
	Object = game.workspace.Part,
	Property = 'Orientation', ToValue = Vector3.new(10, 0, 0),
	Time = 1, EasingDirection = Enum.EasingDirection.InOut,
}
```

## MoveCamera
**``CFrame [Vector3], LookAt [Vector3]``** » *Moves the camera's position to `CFrame`, looking towards `LookAt`.*

**``CFrame [CFrame]``** » *Moves the camera's position to `CFrame`, facing towards its LookVector.*

## ShowGui
**``{SINGLE ARGUMENT ["All", "Core", or "User"] = "All"}``** » *Enables the screen GUI elements if they're not already shown.  Setting `Mode` to 'Core' will affect elements in the `CoreGui` service, whilst doing so to 'User' will affect elements in the `PlayerGui`.  Setting the `Mode` to 'All' will affect GUI elements in both places.

## HideGui
**``{SINGLE ARGUMENT ["All", "Core", or "User"] = "All"}``** » *Disables the screen GUI elements if they're not already shown.  Setting `Mode` to 'Core' will affect elements in the `CoreGui` service, whilst doing so to 'User' will affect elements in the `PlayerGui`.  Setting the `Mode` to 'All' will affect GUI elements in both places.

# Miscellaneous Methods
The following methods do not affect the scene in any way; most of them are solely meant for debugging purposes:

### IsID
**``{SINGLE ARGUMENT} [object]``** » *Returns ``true`` if the object passed in is a valid integer greater than or equal to 1.*

### IsAppearance
**``{SINGLE ARGUMENT} [object]``** » *Returns ``true`` if the object passed in contains character-appearance information usable by the API.*

### IsCharacter
**``{SINGLE ARGUMENT} [object]``** » *Returns ``true`` if the object passed in is a character model.*

### GetCharacterMetaobject
**``{SINGLE ARGUMENT [Character]}``** » *Generates a metatable-based pseudo-object that allows for easier interfacing between the character's poperties.  The following snippets of code produce the same result:*
```lua
AnimAPI.GetCharacterMetaobject(char).WalkSpeed = 127
```
```lua
AnimAPI.GetCharacterMetaobject(char).Humanoid.WalkSpeed = 127
```
```lua
char.Humanoid.WalkSpeed = 127
```

### IsCharacterMetaobject
**``{SINGLE ARGUMENT} [object]``** » *Returns ``true`` if the object passed in has been generated by `GetCharacterMetaobject`.*

### GetTweenInfo
**``Time [Float ≥ 0] = 1, EasingStyle [EasingStyle] = Linear, EasingDirection [EasingDirection] = InOut, RepeatCount [Integer ≥ 0] = 0, Reverses [Boolean] = false, DelayTime [Float ≥ 0] = 0``**

*Generates a [TweenInfo](http://wiki.roblox.com/index.php?title=TweenInfo) object from the provided arguments.*

### ExtractTweenInfo
**``{SINGLE ARGUMENT} [TweenInfo]``** » *Converts the [TweenInfo](http://wiki.roblox.com/index.php?title=TweenInfo) to a table, so that it may be reprocessed in `GetTweenInfo`.*