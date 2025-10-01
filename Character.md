## Select Character for the game
There are two ways a user can choose a character for the game:
Use one of the predefined characters and start the game.
Create their own character (which could be stored in the database – backend not implemented yet) and raise its level from game to game.

### Select Character
When user open game page or press "New Game" button then dialog with character selection, map size and Opponent selection appear<br>
<img width="907" height="655" alt="Start New Game" src="https://github.com/user-attachments/assets/ed3a7652-1270-488f-8785-65da8dfb2fc5" /> <br>
The character level is predefined and user not able to change any parameters

### Create Character (not implemented)
During character creation, the user should:
* Name the Character (if leaved empty it will suggest the name based on Users choices of Aligment/Race/Type)
* Short Story (optional)
* Select Alignment: Lawful, Neutral, Chaotic
* Select Race: Human, Dwarf, Elf, Dark Elf, Orc, Undead
* Select Type: Warrior or Mage
* Select Avatar: Choose from the predefined avatars
> The combination of Alignment and Race will automatically determine the Mana Type if the user selects the Mage type.
***
**Starting Level**
* New characters always start at Level 1.
* Maximum level is 32 (?)
* Characters gain levels based on completed games.
* If a game is lost, the character may lose levels:
  * If the user decides not to continue an autosaved game,
  * Or deletes a stored game where the character is on a losing path, the character’s level may decrease on the next game start.
**Face defeat head-on!**
