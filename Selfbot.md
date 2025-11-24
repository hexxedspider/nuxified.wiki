# ABOUT:
Nuxified is a personal project that I use daily, and decided to make it open source, entirely for free! It features 100 commands that other users can use (that you allow, otherwise no one can), and 12 that only you can use, no matter what, which add up to (as of writing this) 112 commands, but this number is only going up! It was originally written to use Ollama for replies, but I ended up scrapping that (too intensive on my PC), and after getting fed up with paid scripts, barebone scripts, and flat out scam scripts, I just hacked together my own that works well enough, plus I can add commands whenever I want.

It does also include NSFW, but they're really just free APIs since I'd much rather spend my time on other commands.

For normal commands, use `nux help`. For owner only commands, use `nux ocmds`. For NSFW commands, use `nux hhelp`.

### NON-COMMANDS:
Status cycler that you can edit (requires opening the nuxified.py file, potentially breaks when using `nux update`- haven't tested!).
AI replies when you get pinged in DMs.

# COMMAND CATEGORIES (AS OF VERSION 4):
### NORMAL
text tools: 15 commands.
media: 8 commands.
fun: 13 commands.
*utilities: 33 commands

### NSFW:
neko.life commands: 7 commands.
reddit based: 11 commands.
redgif: 1 command.
rule34.xxx (404): 1 command.
misc: `nux nsfwlist` to use the reddit based properly, 1 command.

# COMMANDS (WITH DESCRIPTIONS):
## fun
`nux achievement <text>`: send a fake minecraft achievement with your text and a random icon.

`nux barcode <text>`: generate a barcode for the given text.

`nux cuddle <@person>`: sends a cuddling gif with both of you (you and the person you mentioned) pinged

`nux dadjoke`: sends a random dad joke

`nux echo <text>`: i repeat what you say

`nux fakenitro`: sends a fake nitro gift

`nux lyrics <artist> - <song>`: fetches lyrics for the specified song

`nux nasaapod`: fetch NASA's Astronomy Picture of the Day

`nux osu <username>`: get a link to osu! user profile

`nux rhyme <word>`: find words that rhyme with the given word

`nux steamprofile <steamid/vanity>`: generate steam profile card image with info

`nux synonym <word>`: find synonyms for the given word

`nux translate <from_lang> <to_lang> <text>`: translates text between languages (e.g., en to fr)

`nux weather <location>`: fetches current weather for the given location

## media
`nux didyoumean <search> - <dym>`: make a google result image that has the <search> text in the text bar, and <dym> being the blue text that would correct you

`nux dlmedia <url> <audio|video>`: download videos or audio from youtube, tiktok, pinterest, twitter (fuck x), instagram, and reddit (more websites supported soon)

`nux facts <text>`: make an image with the fact book from ed, edd n eddy using your text

`nux font <fontname> <text>`: renders text using a specific font from dmfonts

`nux freq <freq hz> <waveform>`: sends back an audio file with the requested hz and waveform, useful for clean frequencies

`nux pornhub <white> - <orange>`: make a image with your text in the pornhub logo style

`nux qr <text/url>`: generate a qr code

`nux scroll <text>`: make an image with the scroll meme format

`nux tts <text>`: convert text to speech (sends mp3)

## text tools
`nux anagram <text>`: rearranges letters to create an anagram

`nux ascii <text>`: turn your text into ascii art

`nux base64 encode/decode <text>`: encode or decode base64

`nux charfreq <text>`: displays the frequency of each character in the text

`nux define <word>`: official dictionary definition

`nux emc|dmc <text>`: encode/decode morse code

`nux flip <text>`: flip your text upside-down

`nux hash <algorithm> <text>`: hashes text using md5, sha1, sha256, or sha512

`nux mock <text>`: alternate your text casing

`nux piglatin <encode|decode> <text>`: converts text into piglatin

`nux rot <encode|decode> <text>`: converts text into rot13

`nux rvowel <text>`: removes vowels from the given text

`nux udefine <word>`: urban dictionary definition

`nux uuid`: generates a unique identifier

`nux wordcount <text>`: counts words in the provided text

`nux zalgo <text>`: turn text into glitched text

## utilities
`nux ai memory <user_id>`: shows ai conversation history with user

`nux autoowod start <channel_id> <HH:MM>`: automatically does 'owo daily' at scheduled UTC time with variation

`nux autoreact`: automatically reacts to messages in channels based on keywords

`nux avatar <@user>`: shows a user's avatar in full size

`nux banner <@user>`: shows a user's banner if they have one

`nux bug report`: report a bug to the developer

`nux burstcdm`: deletes 5 of my recent messages in this dm

`nux calc <expression>`: evaluate math expressions

`nux cdm`: deletes some of my messages in this dm

`nux channelinfo`: shows information about the current channel

`nux dumpdm`: dump recent dm history to a file

`nux emojis`: lists all custom emojis in the server

`nux ghost`: toggles entirely traceless mode

`nux help`: show this help message

`nux id`: show your user id and info

`nux inviteinfo <url>`: shows the info on a discord invite

`nux iplookup <ip>`: look up information about an ip address

`nux joinwh <url>`: set webhook url for join notifications

`nux learn <phrase> | <response>`: teaches custom ai responses

`nux ping`: returns my ping in milliseconds (ms)

`nux repo`: show the GitHub repository link

`nux roleinfo <@role>`: extract as much info as i can from the mentioned role.

`nux serverinfo`: shows detailed information about the current server

`nux shorten`: shorten urls using a url shortener

`nux spacedhelp`: show a more spaced out version of the help message

`nux stats`: shows bot statistics and system information

`nux statustoggle`: toggles the bot's rotating status messages on or off

`nux trackjoins <guild_id | list>`: toggle or list join tracking for guilds

`nux uinfo <@person>`: extract as much info as i can from the mentioned person.

`nux update`: check for script updates on GitHub

`nux uptime`: show how long the bot has been running

`nux usercount`: displays member count in the server (online/idle/dnd/offline)

`nux voicewatch <guild_id | list>`: toggle voice channel logging for a guild

`nux watch <guild_id | dm | list>`: toggle message logging for a server or all dms, or list watched servers

## misc
`nux hhelp`: sends a message with the proper usage for nsfw commands it seems like literally every thing like what i am has something nsfw attached so i joined in

`nux ocmds`: sends a message with commands only the owner can use
