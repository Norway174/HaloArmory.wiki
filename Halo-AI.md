_Looking for the old AI page? You can find it [here](https://github.com/Norway174/HaloArmory/wiki/Halo-AI-(OLD))._

The AI system has been completely rewritten from ground up. To allow multiple AI's to co-exist and function.
Eventually, the plan is to even let users be able to add their own AIs, without being able to edit other AI's. This would likely be restricted to a donator rank. And the user would likely have to supply their own API key.

The AI is using [OpenAI's](https://openai.com/) paid API access. And can thus support any of the ChatGPT models. As I do not have access to GPT-4, only GPT-3.5 is currently available as an option in this mod.


For Admins only; To add an AI. Follow these steps.

1. ### Open the AI Editor Menu, by clicking this button:

![gmod_2023-11-08_15-35-29](https://github.com/Norway174/HaloArmory/assets/4808657/47253d42-4132-4a38-ba0e-04a5250416fb)

2. ### From there, you'll see a window with two options:

![gmod_2023-11-08_15-40-37](https://github.com/Norway174/HaloArmory/assets/4808657/2d91ce4e-0042-4e4f-aa18-e88bd3b2dcbf)

While everyone can see the AI Editor button. Only Super-Admins can see this window. So normal users would just get an error in chat, saying they don't have permissions to access this.

From here, you can select Edit AI, or Edit Map Defintions.

Map Definitions are not yet implemented. But eventually, it'll be a system where you can add various maps, and describe what they are to the AI. See [Arguments](https://github.com/Norway174/HaloArmory/wiki/Halo-AI/_edit#arguments) for more informations.

3. ### Select Edit AI.

![gmod_2023-11-08_15-44-07](https://github.com/Norway174/HaloArmory/assets/4808657/d1225744-5fa1-4e96-b269-39309d9ada9d)

Here you can create a new AI, or Edit an existing one.
Edit or New will both open the same window. Only difference being if the informations is already filled out or not.

The AIs are saved by their names. So if you add a new AI with the same name, it will overwrite the old one.

4. ### Add a new AI.

![gmod_2023-11-08_15-46-18](https://github.com/Norway174/HaloArmory/assets/4808657/2af2d7d9-3dd0-468a-8811-061491480200)

This window shows what a blank new AI looks like. An AI requires the following:

* API Key
* AI Name
* AI Model
* Token Limit

The rest is optional. And it always comes default with an AI Model, and a Token Limit already set.

You can get an API key from here: https://platform.openai.com/api-keys

The AI Name can be anything, with what you want to call your AI.

AI Global Prompt, while not strictly required. Is highly recommended to engineer your AI to behave how you want it to. If you don't write anything here, you'll basically get the default ChatGPT bot you get from the web-site. Please see the Example for what to put here.

And that's all you need to do.

The next tab you'll see is AI History.

![gmod_2023-11-08_15-51-42](https://github.com/Norway174/HaloArmory/assets/4808657/d58e86b1-0286-4c76-b940-0b4ac123d96f)

This is the full earlier chat history with the AI. Both the players input, and the AI's output.

When you communicate with the AI troughs the API, you need to send the whole chat history, so the AI can get some context of previous messages. This is how the AI will "remember" previous conversations. The AI will also learn and adopt based on the history. So if someone "teaches" the AI something new you don't want to. You can manually edit the history here, or simply erase it.

The Token limit also comes heavily into play here. The chat history will only be kept up to the Token Limit. And any older messages above the limit will be deleted.

One Token is about 4 characters. Roughly. Read more about it here: https://platform.openai.com/docs/introduction/tokens

# Arguments

Both the AI Global Prompt, and the command Prompt support arguments. Which is a keyword, that will be replaced with something else before it's sent to the AI.

Here are the supported arguments:

* `{player}` = The nickname of the player who issued the command. Example: `MCPO Master Chief`
* `{map}` = The map name. Example: `gm_construct`
* `{ai-name}` = The AI's name. Example: `Aurora`
* `{players}` = A list of all the players on the server. Example: `MCPO Master Chief, SGT Avery Johnson, CPT Miranda Keyes, `
* `{map-details}` = Will eventually be the specific map details as defined in Map Definitions. Not yet implemented. The argument can be used safely, it just returns an empty string: `""`

# Example:

* **API Key:** _\<secret\>_
* **Enabled:** Yes
* **AI Model:** gpt-3.5-turbo
* **Token Limit:** 2000
* **AI Name:** Aurora
* **AI Global Prompt:**
```
You are an UNSC AI called {ai-name} in the Halo Universe.
Your task is to assist the UNSC personnel in whatever their task or mission may be.
{map-details}
There are several key personnel available: {players}

Please treat the person speaking with respect to their rank, and refer to them by their rank.
Always stay in character. Refrain from asking questions. Any information that isn't provided, make up with your knowledge of the halo universe.
```
* **GM Command**
* * **Command:** `!gm-aurora`
* * **Type:** gm
* * **Prompt:** \*{message}\*
* **Public Command**
* * **Command:** `!aurora`
* * **Type:** public
* * **Prompt:** {player}: {message}

![gmod_2023-11-08_15-59-57](https://github.com/Norway174/HaloArmory/assets/4808657/69d51b3b-cef4-469f-abb8-8ec1cb92a5e4)
![2023-11-08_16-04-19](https://github.com/Norway174/HaloArmory/assets/4808657/f34fc732-f59b-4350-b5ef-ac3f4630b68a)
![2023-11-08_16-04-47](https://github.com/Norway174/HaloArmory/assets/4808657/2d2d5d01-b009-402e-b93b-2af672f50ff6)

