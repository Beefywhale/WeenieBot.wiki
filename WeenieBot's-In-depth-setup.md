First of all, I am thankful that you are considering using my bot :smile:.

the First step in creating your bot is going to [This Link](https://discordapp.com/developers/applications/me#top)
and creating an application. After that you're going to wanna click "Create Bot User": 
![](https://github.com/Beefywhale/WeenieBot/blob/master/screenshots/Screenshot_CreateBotUser.jpg "Create Bot As User")
Keep that page open, we will need it later :smile:.

Now download WeenieBot-master.zip, un-zip it, and run `python3 -m pip install -U -r requirements.txt`. This Will install everything needed for WeenieBot to run. Next we need to add WeenieBot to your Discord Channel. to do that copy your application's/Bot's Client ID, get your Client ID from the link I showed you earlier.Now go-to this link:
[https://discordapp.com/oauth2/authorize?client_id=CLIENT_ID_GOES_HERE&scope=bot&permissions=0](https://discordapp.com/oauth2/authorize?client_id=CLIENT_ID_GOES_HERE&scope=bot&permissions=0) replace `CLIENT_ID_GOES_HERE` with your application/Bot's Client ID. Select which server you want your Bot on, and Authorize.

Than go to the server you chose to put your bot on, and verify the bot is there (note: the bot should be offline, not online at this moment). Now give your bot a Special role, and give it *FULL* permissions, **everything** (note: if Bot is not given all permissions then some of the commands will NOT work). Make sure you've check-marked *All* the permissions! If you do not know how to add a role visit [This Link](https://support.discordapp.com/hc/en-us/articles/206029707-How-do-I-set-up-Permissions-)

Just a heads up a discriminator is the `#number` that comes after your discord username, that is 4 digits long(EX: beefywhale#5424)

Moving on, you need to go into Discord, find your name+#discriminator and copy it **important** your USERNAME+#discriminator not nickname! 
than open `adminweenie.json`, and towards the top of the file, you will see `[""]` paste your name+#discriminator in-between those double-quotes, now open prefix.json, paste your name in the quotes at Your-Discord-Name-Here `"bot_owner": "Your-Discord-Name-Here"`, save and exit. Then go back to [This Link](https://discordapp.com/developers/applications/me#top)
got to your bot/application, and click "Token: click to reveal.". Copy your bot's token (note: NEVER tell anyone your bot token, they could take over your bot!) 

Now go into botToken.py located in modules folder, scroll ALL the way down until you find `token = 'Your-Bot-Token-Here!'` paste your bot's Token in-between the single-quotes, now just save and exit WeenieBot.py! Good Job :+1: you are almost done!

Time to run the bot. just run the command `python WeenieBot.py`. Thats it!

For more info on commands, use the !help command once the bot is up and running! If you have any questions, or need help. Feel Free to ask!

Made by: Beefywhale @ https://github.com/Beefywhale

Special thanks to: Dragon5232/Armored-Dragon @https://github.com/Armored-Dragon