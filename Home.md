Welcome to the air.OS wiki!

This wiki contains the air.OS framework API for ayStudios written by Nilenhus, as well as multiple guides on how to use this framework for ayStudios project development.

## Set Up
Setting up the air.OS framework is a simple and short process. 

To begin, place the airOS ModuleScript into ServerScriptService and create a LocalScript in ReplicatedStorage. Name the LocalScript **airOS_CLIENT**. Then, create a ServerScript in ServerScriptService and name it **airOS_SERVER**.

> Remember not to include any periods in the names of your scripts, or they will not function properly!

When you're finished, require the airOS ModuleScript from both **airOS_SERVER** and **airOS_CLIENT** like so:
```lua
local airOS = require(game.ServerScriptService.airOS)
```

And with that, you have set up air.OS!

## Basic Objects & Services
air.OS contains already loaded objects and services which can be found below. This means that you do not need to run `:GetService()` as air.OS pre-loads all services below. Just do `airOS.UserInputService`, for example.


***

Workspace

Players

Lighting

ReplicatedStorage

BadgeService

MarketplaceService

PathfindingService

ProximityPromptService

CoreGui

CollectionService

DataStoreService

RunService

PlayerGui

Teams

TweenService

HttpService

UserInputService

VRService

PhysicsService

## Built-In Libraries
air.OS contains multiple built-in libraries. You can retrieve these libraries using the `airOS:GetLibrary(...)` function.

[SpectraAudio](https://github.com/Nilenhus/air.OS/wiki/SpectraAudio)