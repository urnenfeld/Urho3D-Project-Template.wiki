# LUA Script (mods)
All the functionality can be extended by using additional scripts. All the scripts that will be placed in `Data/Mods` folder and their extension will be `*.lua` will be automatically loaded on game startup. Process will not load scripts which will be placed in subfolders! I have created few example scripts in the `Data/Mods` directory so it's worth checking them out! All the automatically loaded scripts should contain `void Start()` method otherwise it won't be loaded and the error log message will appear. When mod is changed it will be recompiled on runtime, because of this mod should also contain `void Stop()` method. This will be called when the script is about to reload or is removed from the resources dir.

Basic script(mod)

# **!Note!**
Lua scripts cannot contain same function names across multiple files. E.g. `Start()` method cannot be defined in multiple files, only first declaration will be registered. To avoid this limitation `Start` and `Stop` script methods should be prefixed with the script filename. E.g. script `Achievement.lua` will contain `AchievementStart()` and `AchievementStop()` methods.

`Achievement.lua`
```

function AchievementStart()

end

function AchievementStop()
    
end


```

Scripts can subscribe to all the application events, complete list of them will be added in the future so for now you will just have to dig into the C++ code.

