# Debugging Hints

This page contains the basic setup instructions for connecting the `mobdebug` debugger to this fork of "lua-for-idea".

## Lua, LuaJIT

Only minimal setup is required, since these interpreters accept the `-e` and `-l` command line options.

1. Set the script path to the **absolute path** of your script (eg `/home/i12e/myproject/main.lua`)

## Love2D, Tarantool

1. Set the script path to the **absolute path** of your script (eg `/home/i12e/myproject/main.lua`)
2. Set the `MOBDEBUG_PATH` environment variable to the directory containing `mobdebug.lua`
3. Set the interpreter path to the location of your binary (eg `/usr/bin/tarantool`)
4. Add the following code snippet at the entry point to your program:
```lua
(function ()
    local os = require("os")
    local oldPackagePath = package.path
    package.path = os.getenv("MOBDEBUG_PATH") .. "/?.lua;" .. oldPackagePath
    require("mobdebug").start()
    package.path = oldPackagePath
end)()
```

