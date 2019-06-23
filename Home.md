# Introduction
**AnimationAPI** is a comprehensive collection of Lua functions that allows one to easily manipulate camera and character controls in order to assist with machinema making; it could effectively turn any game's workspace into a filming backdrop, whilst utilising a familiar Lua environment to automate each action of the scene.  Animation API is designed to be utilised in multiple ways:
1. As a plugin from the [Rōblox catalogue](https://www.roblox.com/catalog/2723483316/redirect).
2. Placed into either the game's `Workspace` or `ServerScriptService`, so that server scripts may interact with it.
3. Injected into the Rōblox game client using a [script executor](https://www.bing.com/search?q=script+executor+roblox&PC=U316&FORM=CHROMN).
4. Added into `StarterPlayerScripts`, so that each client would run their instance of AnimationAPI independently.

All the public functions that this API uses are stored in ``_G.AnimationAPI``; note that the library isn't loaded immediately, so make sure to execute the following code before a script accesses the API:
```lua
while not _G.AnimationAPI do wait() end
```
It is recommended that you assign a script-local variable to the library once it has finished loading, preferably one that is distinctive from other variables in code.
```lua
local AnimAPI = _G.AnimationAPI
```

To run this module on a script executor *(i.e. JJSploit, Synapse, RC7)*, insert the following code into the Lua console:
```lua
spawn(function()
	--Loads the published plugin object.
	scr=game:GetObjects('rbxassetid://2723483316')[1]
	
	--Replaces the require function, yet avoids overriding the executor's environment.
	function newReq(o)
		local s='r=function()\n'..o.Source..'\nend'
		loadstring(s)
		local re=r()
		return re
	end
	src=scr.Source
		:gsub('script','scr')
		:match'%-%-{B}%-%-(.+)%-%-{F}%-%-'
		:gsub('require%(','newReq(')
	
	--Encapsulates the main module into a function.
	loadstring('f=function()\n'..src..'\nend f()')
	
	--Connects the local aspects of the code.
	lclSrc=scr.AnimLocal.Source
		:match'%-%-{B}%-%-(.+)%-%-{F}%-%-'
		:gsub('r%equire','newReq')
	loadstring(lclSrc..'\nfireClients=connect')
end)

--Loads the great API in.
while not f do wait(1) end
repeat f()until _G.AnimationAPI
```
***

# Methods
All functions are asynchronous and throw unhandled exceptions when either an action is not possible or when any of the arguments to a given method are either invalid or missing for its signatures.  Likewise, every API function is accessed through a dot rather than through a colon: `AnimAPI.PlayCharAnimation()` is valid, as `AnimAPI:PlayCharAnimation()` isn't.

Most methods receive named arguments encapsulated into a table, so that the order in which the argument are typed is flexible.  Many functions allow different combinations of arguments to be configured (varying method signatures).  For instance, these two snippets are both valid calls to the same method:
```lua
AnimAPI.GenerateCharacter{ UserID = 1630228 }
```
```lua
AnimAPI.GenerateCharacter{ Appearance = game.workspace.CharacterAppearance }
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

## PlayCharAnimation
Name|Type
:-:|:-
`Character`|Character
`AnimName`|String

*Plays a named character animation (such as 'run' and 'climb') on said 
character.*

Name|Type
:-:|:-
`Character`|Character
`AnimSequence`|KeyframeSequence

*Plays a KeyframeSequence on said character.  **This option is only available in Studio.***

Name|Type
:-:|:-
`Character`|Character
`AnimID`|Long Integer ≥ 1

*Plays an animation from an ID on said character.*

## StopCharAnimation
*Single argument with type* `Character`.

*Halts `Character`'s animation, as triggered from ``PlayCharAnimation``.*

## GenerateCharacter
Name|Type|Default 
:-:|:-|-
`CFrame`|CFrame|*CFrame.new()*
`Parent`|Instance|*game.workspace*
`Rig`|HumanoidRigType
`UserID`|Long Integer ≥ 1

*Generates a character with a given rig type `Rig` from a specified Rōblox user's appearance.  If `Rig` is not passed in, the method will throw an error.*

Name|Type|Default 
:-:|:-|-
`CFrame`|CFrame|*CFrame.new()*
`Parent`|Instance|*game.workspace*
`Rig`|HumanoidRigType
`Appearance`|Model

*Generates a character with a given rig type `Rig` from a model that contains appearance information  (preferably generated from ``AnimAPI.GetAppearance()``).  If `Rig` is not passed in, the method will throw an error.*

## DressUpRig
Name|Type
:-:|:-
`Character`|Character
`UserID`|Long Integer ≥ 1

*'Dresses up' an empty rig with a specified Rōblox user's appearance.*

Name|Type
:-:|:-
`Character`|Character
`Appearance`|Model

*'Dresses up' an empty rig from a model that contains appearance information (preferably generated from ``AnimAPI.GetAppearance()``).*

## GetAppearance
*Single argument with type* `Long Integer ≥ 1`.

*Retrieves model containing the assets which the player is wearing, that can be used as an ``Appearance`` parameter in some methods.*

## SetHumanoidState
Name|Type
:-:|:-
`Character`|Character
`State`|HumanoidStateType

*Utilises Rōblox's ChangeState API to force-set the Humanoid's state.  Setting the `State` to `None` will however disable all states.*

## UnsetHumanoidState
*Single argument with type* `Character`.

*Re-enables all states in the Humanoid; this function does essentially the inverse of `SetHumanoidState`.*

## Tween
Name|Type
:-:|:-
`Object`|Instance
`ToValue`|Whatever
`Property`|String
`TweenInfo`|TweenInfo

*Gradually adjusts the value of the `Object`'s property whose index is `Property` to `ToValue`, using settings from `TweenInfo`.*

Name|Type|Default 
:-:|:-|-
`Object`|Instance
`ToValue`|Variant
`Property`|String
`Time`|Decimal ≥ 0|*1*
`EasingStyle`|EasingStyle|*Linear*
`EasingDirection`|EasingDirection|*InOut*
`RepeatCount`|Integer ≥ 0|*0*
`Reverses`|Boolean|*false*
`DelayTime`|Decimal ≥ 0|*0*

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

This method is compatible with the camera object, so running the following code will move the `CurrentCamera` object on each client to the origin:
```lua
AnimAPI.Tween{
	Object = 'Camera',
	Property = 'CFrame',
	ToValue = Vector3.new(),
}
```

## MoveCamera
Name|Type
:-:|:-
`CFrame`|Vector3
`LookAt`|Vector3

*Instantaneously positions all the active clients' current cameras to `CFrame`, looking towards `LookAt`.  This method automatically sets `CameraType` to `Scriptable`.  This method is not a substitute for `Tween`.*

Name|Type
:-:|:-
`CFrame`|CFrame

*Moves the camera's position to `CFrame`, facing towards its relative Z axis (LookVector).*

## SetCameraProperty
Name|Type|Default 
:-:|:-|-
`ToValue`|Variant
`Property`|String

*Sets a value to a property on all the active clients' current cameras.  When `Property` is set to `CFrame`, this method is similar to `MoveCamera`, but it doesn't automatically set `CameraType` to `Scriptable`.*

## ShowGui
Single argument: either `"All"` *(default)*, `"Core"`, or `"User"`.

*Enables the screen GUI elements if they're not already shown.  Setting the argument to 'Core' will affect elements in the `CoreGui` service, whilst doing so to 'User' will affect elements in the `PlayerGui`.  Setting the argument to 'All' will affect GUI elements in both places.*

## HideGui
Single argument: either `"All"` *(default)*, `"Core"`, or `"User"`.

*Disables the screen GUI elements if they're not already shown.  Setting the argument to 'Core' will affect elements in the `CoreGui` service, whilst doing so to 'User' will affect elements in the `PlayerGui`.  Setting the the argument to 'All' will affect GUI elements in both places.*

## ShowPlayers
Single argument: either `"All"` *(default)*, `"Self"`, or `"Others"`.

*Makes characters previously hidden, and are controlled by players, visible.  *Note that this method is only intended for online games, where multiple players occupy the same server.*  Setting the the argument to 'Self' will affect the local player's character, whilst setting it to 'Others' will affect every character **except** for the local player's.  Setting the the argument to 'All' will affect all characters in the game.*

## HidePlayers
Single argument: either `"All"` *(default)*, `"Self"`, or `"Others"`.

*Hides characters that are controlled by players from the workspace.  *Note that this method is only intended for online games, where multiple players occupy the same server.*  Setting the the argument to 'Self' will affect the local player's character, whilst setting it to 'Others' will affect every character **except** for the local player's.  Setting the the argument to 'All' will affect all characters in the game.*

## InterpolateCamera
Name|Type|Default 
:-:|:-|-
`Time`|Decimal ≥ 0
`Stops`|Table of CFrame
`Continuous`|Boolean|true

*Interpolates the camera through steps as specified in `Stops`.  `Time` is a positive number in seconds which specifies how long the camera takes by default to move on to the next spot.  If `Continuous` is true, the interpolation will not pause at each `Stop`.  `Stops` is a table containing **at least three** of any the following:*
* Sub-tables that contain the CFrame or Vector3 and duration data for each step
* A CFrame value to which the camera will tween to with a default duration of `Time`.

Name|Type|Default 
:-:|:-|-
`Speed`|Decimal > 0
`Stops`|Table of CFrame
`Continuous`|Boolean|true

*Interpolates the camera through steps as specified in `Stops`.  `Time` is a positive number in seconds which specifies how long the camera takes by default to move on to the next spot.  If `Continuous` is true, the interpolation will not pause at each `Stop`.  Since the interpolation follows a Bézier-esque path, the actual speed may vary heavily.*  `Stops` is a table containing **at least three** of any the following:*
* Sub-tables that contain the CFrame or Vector3 and duration data for each step
* A CFrame value to which the camera will tween to with a default duration of `Time`.

Therefore, `InterpolateCamera` supports the following parameter structure:
```lua
AnimAPI.InterpolateCamera{ Time = 2.7,
	Stops = {
		{ CFrame = CFrame.new(6, 1, 4), Time = 4.2 },
		{ CFrame = CFrame.new(2, 1, 5.3), Speed = 2 }, -- It could refer to the speed too!
		CFrame.new(2, 0, 7), -- Automatically sets the duration to 2.7 seconds.
	}
}
```

## WalkTo

Name|Type|Default 
:-:|:-|-
`Character`|Character
`Target`|Vector3
`Start`|Vector3|*current location*
`TeleportToStart`|Boolean|true
`Pathfind`|Boolean|true

*Makes `Character` walk from `Start` to `Target`.  If `Pathfind` is set to `true`, then the character will follow a computed path to `Target`.  Otherwise, it will follow a straight course.  If `TeleportToStart` is set to `true`, the character will automatically teleport to `Start` then follow its course.*

Name|Type|Default 
:-:|:-|-
`Character`|Character
`Locations`|Table of PathWaypoint
`Start`|Vector3|*current location*
`TeleportToStart`|Boolean|true

*Makes `Character` follow a trail originating from `Start`, walking to each element of `Locations` in order.  If `TeleportToStart` is set to `true`, the character will automatically teleport to `Start` then follow its course.*

***

# Miscellaneous Methods
The following methods do not affect the scene in any way; most of them are solely meant for debugging purposes:

### IsID
Single argument of whatever type.

*Returns ``true`` if the object passed in is a valid integer greater than or equal to 1.*

### IsAppearance
Single argument of whatever type.

*Returns ``true`` if the object passed in contains character-appearance information usable by the API.*

### IsCharacter
Single argument of whatever type.

*Returns ``true`` if the object passed in is a character model.*

### GetCharacterMetaobject
Single argument with type *Model*.

*Generates a metatable-based pseudo-object that allows for easier interfacing between the character's poperties.  The following snippets of code produce the same result:*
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
*Single argument with whatever type.*

*Returns ``true`` if the object passed in has been generated by `GetCharacterMetaobject`.*

### GetTweenInfo

Name|Type|Default 
:-:|:-|-
`Time`|Decimal ≥ 0|*1*
`EasingStyle`|EasingStyle|*Linear*
`EasingDirection`|EasingDirection|*InOut*
`RepeatCount`|Integer ≥ 0|*0*
`Reverses`|Boolean|*false*
`DelayTime`|Decimal ≥ 0|*0*

*Generates a [TweenInfo](http://wiki.roblox.com/index.php?title=TweenInfo) object from the provided arguments.*

### ExtractTweenInfo
*Single argument with type* `TweenInfo`.

*Converts the [TweenInfo](http://wiki.roblox.com/index.php?title=TweenInfo) to a table, so that it may be reprocessed in `GetTweenInfo`.*

### GetInterpolationDuration
Name|Type
:-:|:-
`Time`|Decimal ≥ 0
`Stops`|Table of CFrame

*Determines the number of seconds it will take for `InterpolateCamera` to complete its actions given the same arguments.  The returned value is directly proportional to the total distance between the CFrame values as specified in `Stops`.  `Time` is a positive number in seconds which specifies how long the camera should take by default to move on to the next spot.*

Name|Type
:-:|:-
`Speed`|Decimal > 0
`Stops`|Table of CFrame

*Determines the number of seconds it will take for `InterpolateCamera` to complete its actions given the same arguments.  The returned value is proportional to the total distance between the CFrame values as specified in `Stops`.  `Speed` is a positive number which specifies how many studs per second *on average* the camera should take by default to move on to the next spot.*

Hence, the following code will print a statement once the camera is finished moving:
```lua
local t = {
	Time = 2.7,
	Stops = {
		CFrame.new(2, 0, 7),
		CFrame.new(2, 1, 5.3),
		CFrame.new(6, 1, 4),
	},
}
local d = AnimAPI.GetInterpolationDuration(t)
AnimAPI.InterpolateCamera(t)
wait(d)
print("Interpolation Complete.")
```