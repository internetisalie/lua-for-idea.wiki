This code is based on a clone of the [lua-for-idea](https://bitbucket.org/sylvanaar2/lua-for-idea/wiki/Home) project on BitBucket.

Several features have been implemented / bugs fixed:
* Don't fold the trailing ')' on the parameter list of a function
* Actually use the Debug Configuration info when running the debugger
  * Interpreter options
  * Working directory
  * Script arguments
* Respect Darcula theme background in LuaJ window
* Replace remdebug with mobdebug
  * Added variables tree

![Variables View](https://bitbucket.org/repo/jga8o/images/1510150305-Lua-for-IDEA-MobDebug.png)