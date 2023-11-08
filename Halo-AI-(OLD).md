Possibly the first even real AI used in a HaloRP server for Gmod.

# This whole page is outdated, and in need of a rewrite!


***


Backend, the AI is using ChatGPT-3.5Turbo model.
It's not the best, but it's cheap.

Currently, about 0.002 USD for every 750~ words.

The AI is not free to operate. But it's luckily being funded by generous donors who without their support, the AI would not be able to live on.

### Top Sponsors:
1. Zuko - 24 USD

Thank you to our very generous donors, for being able to keep the AI alive, and operational!
You all da real heroes!


***

Currently, there is only support for one AI, called Aurora.
This is hardcoded.

But the plan is to eventually add a in-game window to add/remove and configure AIs as wanted.

As of yet, there is only two commands in-game. These are used trough chat, NOT the console.

# `!ai`
This is to simple talk to the AI as normal. A standard hidden prompt is being added to the text behind the scenes, and is set off to my web-server, which handles the request. And queries the OpenAI's API to access the ChatGPT model.

This response is then sent back to the website, and displayed as raw text. Which is then the result of the HTTP request from the game, that is then printed to the chat.

Eventually, this will be transitioned into JSON. So more parameters can be passed through.


# `!gmai`
This command stands for Gamemaster AI. And thus, is only available to LMs, GMs, Admins, and above.

Users with NOT be able to see the input command.

However the AIs output is public for everyone. This is meant to facilitate the use of the AI in events. Where the AI can be used to relay information to the players, of certain events or happenings.

However, the Ai struggles a lot with this concept. No doubt due to the prompt I am using.


# Prompts & Prompt Engineering
You might have heard this term being thrown around a lot lately? But what it is?

I'm not going to go into ay depth about prompt engineering in this Wiki.
As I don't fully understand it myself.

But in essence, it's a way to "talk" to the AI. To get it to behave, and react in certain ways. To how you want it to.

I'm using Prompt Engineering, to make the AI act and talk like Aurora. And I give it extra information, so it can use this information in it's responses, to make more meaningful and impactful decisions. And to let it know more about the world around itself.

## Default prompt
This is the default prompt, that is used when you use the `!ai` command.

This is the text format:
```
You are an UNSC AI called {AI Name} in the Halo Universe.
Your task is to assist the UNSC personnel in whatever their task or mission may be.
The current UNIX time is {UNIX Timestamp}. (If you're gonna use the time, convert it to human readable.)
{Map Details}
There are several key personnel available: {List of players}

Please treat the person speaking with respect to their rank, and refer to them by their rank.
Always stay in character. Refrain from asking questions. Any information that isn't provided, make up with your knowledge of the halo universe.
-----------------

{Player name}: {Player text}
```

When the actual prompt is sent to the AI, these {values} will be filled in.
* `{AI Name}` = Currently hardcoded to be "Aurora".
* `{UNIX Time}` = This is the UNIX timestamp, seconds since Jan 01 1970. [Read more here.](https://www.unixtimestamp.com)
* `{Map Details}` = This changes based on which map we're on. Id not is not defined, it's just blank.
* `{List of players}` = This is a list of player which looks like this: `Player name ( Job: Job_name | Pos: X 0, Y 0, Z 0 ), ` this is repeated for each players.
* `{Player name}` = Simply just the name of the player who ran the `!ai` command.
* `{Player text}` = This is the prompt from the player. The text they put in after `!ai`.

Defined maps:

`rp_valhalla_v1`
```
We are currently on planet Gnadus R8.

The main base is located at X 10339, Y 12499, Z 964. With a radius of 150 meters.

There is a SOS base located underground at X 2774, Y 11115, Z -6914. With a radius of 80 meters.
```

And with all of that filled in. This is what the final prompt to the AI might look like:
```
You are an UNSC AI called Aurora in the Halo Universe.
Your task is to assist the UNSC personnel in whatever their task or mission may be.
The current UNIX time is 1681689410. (If you're gonna use the time, convert it to human readable.)

We are currently on planet Gnadus R8.

The main base is located at X 10339, Y 12499, Z 964. With a radius of 150 meters.

There is a SOS base located underground at X 2774, Y 11115, Z -6914. With a radius of 80 meters.

There are several key personnel available: CPL Storm ( Job: ODST Storm | Pos: X 12541, Y 14891, Z 593 ), SPC Hawk ( Job: 7th Sniper | Pos: X 9736, Y 12063, Z 663 ), Sergeant First Class Senso ( Job: UNSCMC Officer | Pos: X 8001, Y 12124, Z 656 ), Crewman Recruit Vilitch ( Job: UNSC Technician Officer | Pos: X 8685, Y 12210, Z 520 ), MCPO Zoey McKenzie ( Job: Weapons Officer | Pos: X 7985, Y 64568, Z 456 ), PFC Sukaniketh Okargunda ( Job: Vagabond Officer | Pos: X 9986, Y 11787, Z 1732 ), Minor Officer Zuko 'Mudome ( Job: Sangheili Command | Pos: X 2538, Y 8121, Z -7024 ),

Please treat the person speaking with respect to their rank, and refer to them by their rank.
Always stay in character.
-----------------

MCPO Zoey McKenzie: Aurora, status.
```
Which to then Aurora will respond with:
```
Aurora: Status report indicates everything is running smoothly, MCPO McKenzie. How can I assist you further?
```


## Gamemaster Prompt

This part of the prompt could REALLY use some improvements. And this prompt has changed a lot of the time, trying to find the best prompt to use.
Currently, this is the GMAI prompt:
```
You are an UNSC AI called {AI Name} in the Halo Universe.
And event is triggered. Execute the following task, or relay to the troops.
-----------------

{Player text}
```

The goal was to try to keep it simple and light. And hope the AI stays in character, and responds appropiately.

But if anyone wishes to help out with this prompt, feel free to contact me on Discord, is open a new Issue here: [Issue Tracker](https://github.com/Norway174/HaloArmory/issues)