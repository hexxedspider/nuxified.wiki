# ABOUT
By default, to avoid the leaking of personal API keys, tokens, or other private info, the actual .env file that the script expects is named ".envv", so I can safely push it, simply rename it to ".env" for it to function.

The following text will break down what does what.

### ALLOWED (OPTIONAL):
This is the users that can actually use the bot as well (owner only commands 100% restrictive, they *cannot* and *will not* support other users using them. Feel free to fork to allow this, but I personally will not), which is added by their user id, which can be obtained by using the built in dev mode in discord. ![text](https://cdn.discordapp.com/attachments/1371350525559177246/1442121108294729789/image.png?ex=69244771&is=6922f5f1&hm=83dbe6d36888cae7c45fdfa602ef223a8c5a2c9fc45fa2421f31db507a7b37a9&).

### NUXIFIED (REQUIRED):
This is the entire brand of the script, and is where you put your user token to login to your account. If you don't know how to get this, there's several ways to obtain it, but you might want to think twice about using this if you aren't aware of how to do this. No shade, I just genuinely think you should put more research into it- leaked tokens and being careless is dangerous!

### OPENROUTER (OPTIONAL):
This is how the ai responder works (which this was *originally* built for, but differently- extra notes on that later), but it isn't crucial and not needed. You can do this by going to [OpenRouter](https://www.openrouter.ai), creating an account, going to "keys", "Create API Key" (name this whatever), and pasting that into the section.

### STEAM_API_KEY (OPTIONAL):
ill write this later, it's 7:08 am and i haven't slept.