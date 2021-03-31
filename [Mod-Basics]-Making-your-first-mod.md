# Making Your First mod

Once you located the `com.mojang/mods` folder, you can make a new mod.

# Prerequisites 

- A solid text editor, such as [Visual Studio Code](https://code.visualstudio.com/)
- (Optional) Lua extension for VS code
- (Recommended) [Lua download](https://www.lua.org/download.html)ed, `luac` so you can compile your mods. However, you can use the raw source in your mod.

# Mod Structure

An example mod's structure:

```
MyMod
  └ index.out
  └ mod_manifest
```

`index.out` is the compiled Lua code of the mod. However, you can still use raw source code for your mod to work, this is best for testing.

`mod_manifest` Example:
```properties
# This is the name of your mod. Name can have spaces.
name=Hello Mod
# The API Version is the api version of bedrock.lua that you're working with.
api_version=1
# Entry point of your mod. This script will be run as soon as the mod loads. Can be compiled (`.out`) or source (`.lua`)
main=index.out
# Can be any string (V1, 1.0, 1, etc) but not empty or "null"
version=1.0
```

`index.lua` source:
```lua
print("[Hello Mod] Hello, world!"); -- (Semicolons are optional)
```

To compile the mod with `luac` do:

`luac -o "fileName.lua" "fileName.out"`

Change `fileName.out` to whatever you put in `main` in `mod_manifest`

Change `fileName.lua` to whatever name of the source you have