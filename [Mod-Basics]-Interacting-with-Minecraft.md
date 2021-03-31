# Interacting with Minecraft

Once you set up your first mod, it's time to add some functionality! Here are some examples of interacting with Minecraft.

```properties
name=LaunchMod
api_version=1
main=index.out
version=1.0
```

For this example, let's the player's Y-velocity to 10 when the mod loads. We'll call this mod "LaunchMod."

Anything in the API is accessed in `System` table. 

## Getting the Local Player

To get the local entity / player, you run this: `System.Game.GetLocalPlayer()`. The local player is not always loaded, maybe the user is in the main menu so you should check if they're loaded by using `Actor#IsLoaded` function.

## Interacting with Entities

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

## Interacting with the Addon Engine

There are currently only a few ways to interact with the addon engine. One way is to get the open [JSON ui](https://wiki.bedrock.dev/concepts/json-ui) like `inventory_screen`, `crafting_screen`, `chat_screen`, `in_game_play_screen`, etc.

```lua
Game = System.Game;
AddonEngine = Game.AddonEngine;
Keyboard = System.Keyboard;

System.Update = function() -- This function will run ~50 - 60 times a second.
    local jsonUI = AddonEngine.GetForegroundUI();
    if (jsonUI == "inventory_screen") then -- Check if they're looking at their inventory.
        Keyboard.SendKey(0x1B); -- Send ESC key into the game.
    end
end
```

## Interacting with the in-game keyboard

You can set key states, see if a key is held, send keys, and run a function when a key is held, and more with the API.

Here's an example, expanding on the above code:

```lua
Game = System.Game;
AddonEngine = Game.AddonEngine;
Keyboard = System.Keyboard;

System.Update = function() -- This function will run ~50 - 60 times a second.
    local jsonUI = AddonEngine.GetForegroundUI();
    if (jsonUI == "inventory_screen") then -- Check if they're looking at their inventory.
        if (Keyboard.KeyIsHeld('F')) -- Check if F is held. needs to be upper case.
            localPlayer = Game.GetLocalPlayer();
            if (localPlayer:IsLoaded()) then
                print("Closing inventory!");
                Keyboard.SendKey(0x1B); -- Send ESC key into the game.
            end
        end
    end
end
```
Open your inventory and press `F` to close it (just sends the ESC key).