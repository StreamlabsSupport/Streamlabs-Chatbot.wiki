# Built in Commands
By default the bot comes with a couple of commands. Most of these commands have special functions that makes them impossible to add as custom commands. If you want to change the response to these built in commands you can do so in `settings` ⚙️ -> `localization`

## Command Management 
The following commands are to handle commands from chat. These commands are all usable by `EDITORS` only.  
*P.S. You can add editors in the users tab inside the chatbot*

<details>
  <summary>Click to show commands</summary>  

- `!Command Add (command) (permlvl) (response)` !command add !example +a This is an example command everyone can use  
- `!Command Edit (command) (permlvl) and/or (response)` !command edit !example +r Now only for regulars
- `!Command Remove (command)` !command remove !example
- `!Command Count (command) (num)` !command count !counter 10
- `!Command Usage (command)` !command usage !counter A
- `!Enable (command) (true/false) ` !enable !counter false
- `!Command Cooldown (command) (minutes) ` !Command Cooldown !counter 5
- `!Command UserCooldown (command) (minutes)` !Command UserCooldown !counter 3

</details>

## Betting management through commands
The commands in the list below is for `EDITORS` only unless anything else is specified at the end inside [Square Brackets]

<details>
  <summary>Click to show Betting Commands</summary>  

- `!bet (id) (amount)` !bet 0 500 [EVERYONE] 
- `!betting start BettingOn|PayoutPercentage|Min|Max|MultiBetting|Options` !betting start Will Ankh Survive?|35|1|100|Yes|No|Maybe
- `!betting start BettingOn|Options` !betting start Will Ankh Survive?|Yes|No|Maybe
- `!betting stop` !betting stop
- `!betting abort` !betting abort
- `!betting winner (id)` !betting winner 0 

  
</details>
