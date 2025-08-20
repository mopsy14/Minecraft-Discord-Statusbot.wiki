To add your discord bot to a discord server is quite simple.
1. Go to [https://discord.com/developers/applications](https://discord.com/developers/applications).
2. Login to a discord account that contains the bot.
3. Click the application that has the bot you want to add to the server.
4. Search for the the _APPLICATION ID_.
5. If you don't have permission to manage the server you want to add the bot to, logout and login with an account that does. 
6. Replace **applicationid** by the application id you just found, and open this URL in your browser:  
https://discord.com/oauth2/authorize?client_id=applicationid&permissions=3072&scope=bot+applications.commands
7. You will now get a screen in which you can select the server you want to add the bot to.
8. Click authorize.

You should see the discord bot in the server you added it to.  
Now you have created a bot and added it to a discord server, next [install the plugin on your Minecraft server](https://github.com/mopsy14/Minecraft-Discord-Statusbot/wiki/Installing-the-plugin).