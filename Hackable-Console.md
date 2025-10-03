⚠️ The Hackable Control Panel is still in WIP! ⚠️

First working version of the hacking minigame is released!
The console can be hacked. But it's yet to be able to do anything.

<img width="474" height="394" alt="gmod_2025-10-03_21-18-57" src="https://github.com/user-attachments/assets/61240dab-315c-4f81-b658-d8ce4df64f4d" />


# How to Hack the console
<img width="682" height="699" alt="image" src="https://github.com/user-attachments/assets/272bc014-8998-4fb3-ab7b-33bfe5d72e14" />

When you interact with the Hack button on the console, it opens a GUI. This is your code input window.
Make sure you can still see the screen. In order to hack the console, you'll need to interact with the GUI, and see the console screen.

If you've ever played Wordle, the hacking minigame might seem familiar. Except for guessing words, you're guessing random letters. (Only A-Z, uppercase only.)
And you'll have a bit more attempts. (A GM is able to change the amount of attempts per console. So be aware not all consoles may be the same. Some might be more difficult or easier than others.)

To start the hack:

1. Type in random letters, ideally, you'll want to fill it with unique letters only. Doesn't matter which ones. Then hit Upload Code.
2. Then look at the color coded boxes on the console for each letter. If the box is grey. Then it means the letter is not at all used in the password. if it's yellow, then it means the letter is in the password, but in the wrong position. And if it's green, then it's correct letter, in the correct position.
3. Keep guessing letters. Try not to use repeat letters if you've already guessed one. And keep the green letters in the same position. Just because a letter is green, doesn't mean it can't be changed again, if you guess another letter in it's position.
4. To successfully Hack, you must make all the letters green. The computer will automatically close the GUI and switch to the Logged in Screen view.
5. ...
6. A. Congratulations! You've successfully hacked your first console!  
   B. If you've run out of attempts. Fret not. Give the computer a few seconds to restart. And you can try again with a new random code.

<img width="498" height="402" alt="image" src="https://github.com/user-attachments/assets/8ed02b72-2f98-4a14-aa58-0b81863e0c50" />


# Note for GMs setting up consoles
Right now, the consoles don't really do anything by hacking them. But, they can still be used for events, with some creative roleplay.

In order to adjust the console's difficulty:

1. Spawn a "Hackable Console" from the Q menu, under "HALOARMORY - UNSC" in Entities.
2. Hold C and Right click on the console, and select "Edit Properties".

You'll be presented with this window:  
<img width="328" height="214" alt="image" src="https://github.com/user-attachments/assets/3d9e1b81-b6da-4eba-92d9-ef3d0fe6e90c" />  
(Please note: It may look a little different. Depending on which version of HaloArmory you're on.)

I'll explain all the fields here:

* `ScreenWindow` - This is used internally to decide which window to display. Don't change this.
* `PasswordLength` - This is used to set how many letters the password can be. Default is 4. Minimum is 3. And max is 7. Changing this probably won't affect difficulty too much. As fewer letters, does mean you'd need fewer letters correct. But, it also means you can guess fewer letters each guess. So it sort of balances itself out. I guess?
* `Password` - Changing this probably doesn't do much. If you change it while it's on the "Hack" window. It'll set the password to hack to that. It's worth nothing, this is randomly generated each time the Hack window is shown. And if someone leaves the computer, and the screen changes back to the Standby Screen and they return and initiate a new hack, or the user runs out of attempts, and starts a new hack. This'll be randomly generated again. So don't set this, and expect it to stay.
* `MaxGuesses` - This is the main option you'll want to change to adjust difficulty. Default is 15. But you can change it to as low as 3. (Yikes, that'll be nearly impossible!) or up to 100. (How very generous!)
* `Guesses` & `CurrentGuess` - I'll group these together, since they're basically used for the same thing. Guesses is used to track how many guesses have been made. And Current Guess is just the text with the current guess. Both of these are just for syncing and tracking purposes.

As a GM, the two options you'll want to be changing is `PasswordLength` and `MaxGuesses`.