# Introduction
**Animation API** is a collection of Lua functions that allows one to easily manipulate camera and character controls in order to assist with machinema making.  All the public functions that this API uses are stored in _G.AnimationAPI.  They are accessed through a dot rather than a colon: `api.SetCharAnimation()` is valid, as `api:SetCharAnimation()` isn't.

# Methods
Arguments are named and encapsulated within a table so that their order may be more flexible.  Many functions allow different combinations of arguments to be configured (varying method signatures): `api.SetCharAnimation()` for instance, can receive either an `AnimName [String]`, a `AnimSequence [KeyframeSequence]`, or a `AnimID [Long Integer]` bundled together with `Character [Model]`.

***

## SetCharAnimation
**``Character [Model], AnimName [String]``** » *Plays a named character animation (such as 'run' and 'climb') on said 
character.*

**``Character [Model], AnimSequence [KeyframeSequence]``** » *Plays a KeyframeSequence on said character.  *Only available in Studio.**

**``Character [Model], AnimID [Long Integer]``** » *Plays an animation from an ID on said character.*

## E