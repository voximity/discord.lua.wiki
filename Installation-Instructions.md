### Windows

# It's 32-bit only. Now fuck off Louka

First things first, let's get down with our requirements. discord.lua is based off of Luajit, and in this case it uses luapower. Google luapower and download the latest version. Don't do it through luarocks. I will hate you if you do.

Once you've got that downloaded, extract it somewhere handy-- like your `Documents\luapower`. Now you're going to want to create two new directories, one for `%LUA_PATH%` and one for `%LUA_CPATH%`. I personally created them at C:\LUA_PATH and C:\LUA_CPATH. You can put them wherever but I will refer to them in that location in this tutorial.

Next you need to set up some libraries for discord.lua that don't come with luapower, such as lua-websocket and luasec. Fortunately I've built luasec for you off hand, take it [here](http://files.vox.x10.mx/ssl.zip). If you Google a bit, you can easily find lua-websocket. Download the master branch and go into the src folder. To install a new library, place all .lua files and the folder inside C:\LUA_PATH. Place all .dll files inside C:\LUA_CPATH. Do this respectively with both luasec and lua-websocket (lua-websocket is easy because it is all .lua files).

To add a new Environment variable, right click My Computer or This PC (depending on which OS you are on) and click Properties. Then go into Advanced System Settings. Finally, click on Environment Variables.

##### Windows 10
In the User-Set variables section, click New. Set the name to LUA_PATH. Make the value `<your luapath path>\?.lua;<your luapower path>\?.lua`. Example: `C:\LUA_PATH\?.lua;C:\Users\voximity\Documents\luapower\?.lua`. And for the last variable, you will set LUA_CPATH to what you just did, except for C:\LUA_PATH you will do your CPATH directory and the luapower half of it will be set to `<path to luapower>\bin\mingw32\clib\?.dll`. I also highly recommend you add `<path to luapower>\bin\mingw32\luajit.exe` to your path.

##### Windows 7
Pretty sure everything is the same except the UI isn't as friendly and there are no User-Set variables. Just click new and type it in.

Now that you have all of your variables set up, you're onto your last step: actually installing discord.lua. Download the discord.lua master branch and put `discord.lua` into LUA_PATH, the `discord` folder into LUA_PATH, `schedule.lua` also in LUA_PATH and `client_tsched.lua` into the websocket folder in LUA_PATH. Next you can put one of the examples in the LUA_PATH folder and run the following command: `luajit schedule.lua NameOfExampleFileOrToThatPath.lua`. If all goes well, it should work!*

* Don't forget to change the token.