# Interacting with Minecraft

Once you set up your first mod, it's time to add some functionality! Here are some examples of interacting with Minecraft.

```properties
name=LaunchMod
api_version=1
main=index.out
version=1.0
```

First way is through entities. For this example, let's the player's Y-velocity to 10 when the mod loads. We'll call this mod "LaunchMod."

Anything in the API is accessed in `System` table. 

## Step 1. Getting the local  player

To get the local entity / player, you run this: `System.Game.GetLocalPlayer()`. The local player is not always loaded, maybe the user is in the main menu so you should check if they're loaded by using `Actor#IsLoaded` function.

`index.lua`:
```lua
print("[LaunchMod] LaunchMod loaded!");

Game = System.Game;

local localPlayer = Game.GetLocalPlayer();
if (localPlayer:IsLoaded()) then
    localPlayer:SetVelocity(nil, 10, nil);
end
```

(more api documentation in other Wiki pages)

This code will check if the player is loaded, then it will set only the Y velocity of the player to 10, so they go flying!