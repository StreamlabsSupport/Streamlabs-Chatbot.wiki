# Built in Commands
By default the bot comes with a couple of commands. Most of these commands have special functions that makes them impossible to add as custom commands. If you want to change the response to these built in commands you can do so in `settings` ⚙️ -> `localization`


## Betting
The commands in the list below is for `EDITORS` only unless anything else is specified at the end inside [Square Brackets]

<details>
  <summary>Click to show Betting Commands</summary>  

- `!bet (id) (amount)` !bet 0 500 **[Everyone] **
- `!betting start BettingOn|PayoutPercentage|Min|Max|MultiBetting|Options` !betting start Will Ankh Survive?|35|1|100|Yes|No|Maybe
- `!betting start BettingOn|Options` !betting start Will Ankh Survive?|Yes|No|Maybe
- `!betting stop` !betting stop
- `!betting abort` !betting abort
- `!betting winner (id)` !betting winner 0 
</details>


## Command
These commands are all usable by `EDITORS` only unless anything else is specified at the end inside [Square Brackets] 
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


## Dashboard
These commands are all usable by `EDITORS` only unless anything else is specified at the end inside [Square Brackets]
*P.S. You can add editors in the users tab inside the chatbot*

<details>
  <summary>Click to show dashboard commands</summary>  

- `!status (message)` !Status [24h] Charity Stream!
- `!game (message)` !game Fortnite
- `!starthost` !starthost
- `!stophost` !stophost
</details>


## Giveaway
These commands are all usable by `EDITORS` only unless anything else is specified at the end inside [Square Brackets]
*P.S. You can add editors in the users tab inside the chatbot*

<details>
  <summary>Click to show giveaway commands</summary>  

- `!giveaway start command|prize|MaxEntriesPerUser|Entrycost|Permission` !giveaway start !giveaway|print 15x15|1|15|everyone
- `!giveaway start command|prize|permission` !giveaway start !giveaway|print 15x15|everyone
- `!giveaway close` !giveaway close
- `!giveaway winner` !giveaway winner
</details>


## Points
**Important note** If you change the default !points command in the currency tab you need to replace !points with the new command in the examples below.
These commands are all usable by `EDITORS` only.  
*P.S. You can add editors in the users tab inside the chatbot*

<details>
  <summary>Click to show poll commands</summary>  

- `!points` !points [Everyone]
- `!points add (name) (amount)` !points add AnkhHeart 100
- `!points remove (name) (amount)` !points remove AnkhHeart 100
- `!points add +active (amount)` !points add +active 100
- `!points remove +active (amount)` !points remove +active 100
- `!points add +viewers (amount)` !points add +viewers 100
- `!points remove +viewers (amount)` !points remove +viewers 100
- `!transfer (old name) (new name)` !transfer MohammedBaraax1 MohammedBaraax

</details>


## Poll
These commands are all usable by `EDITORS` only unless anything else is specified at the end inside [Square Brackets]
*P.S. You can add editors in the users tab inside the chatbot*

<details>
  <summary>Click to show poll commands</summary>  

- `!poll start VotingOn|Cost|MaxVotes|MultiVoting|Options` !poll start Pinapple on pizza?|100|1|false|Yes|No
- `!poll start VotingOn|Options` !poll start What should I play next?|Fortnite|Realm Royale
- `!poll stop` !poll stop 
</details>


## Queue
These commands are all usable by `EDITORS` only unless anything else is specified at the end inside [Square Brackets].
*P.S. You can add editors in the users tab inside the chatbot*

<details>
  <summary>Click to show queue commands</summary>  

- `!join (note)` !join 1v1 random chmapion **[Everyone]**
- `!queue open (game)` !queue open Fortnite
- `!queue close` !queue close
- `!queue clear` !queue clear
</details>


## Quotes
These commands are all usable by `EDITORS` only unless anything else is specified at the end inside [Square Brackets]
*P.S. You can add editors in the users tab inside the chatbot*

<details>
  <summary>Click to show quotes commands</summary>  
- `!quote add (text)` !quote add "I am a cat" - AnkhHeart **[Add Permission]**
- `!quote` !quote [View Permission]
- `!quote (id)` !quote 0 **[View Permission]**
- `!quote edit (id) (text)` !quote edit 0 "Is this bot real?" - Castorr91 [28/07/2018]
- `!quote remove (id)` !quote remove 1 
</details>


## Settings
These commands are all usable by `EDITORS` only unless anything else is specified at the end inside [Square Brackets] 
*P.S. You can add editors in the users tab inside the chatbot*

<details>
  <summary>Click to show setting commands</summary>  

- `!reg add (name)` !reg add AnkhHeart
- `!reg remove (name)` !reg remove Ankhheart
- `!sub add (name)` !sub add Ankhheart
- `!sub remove (name)` !sub remove Ankhheart
- `!blacklist add (name)` !blacklist add Ankhheart
- `!blacklist remove (name)`  !blacklist remove Ankhheart
</details>


## Songrequest
These commands are all usable by `EDITORS` only unless anything else is specified at the end inside [Square Brackets].
*P.S. You can add editors in the users tab inside the chatbot*

<details>
  <summary>Click to show songrequest commands</summary>  

- `!songblacklist add (id)` !songblacklist add dQw4w9WgXcQ
- `!songblacklist remove (id)` !songblacklist remove dQw4w9WgXcQ
- `!volume (number)` !volume 50
- `!wrongsong` !wrongsong **[Everyone]**
</details>


## Timers
These commands are all usable by `EDITORS` only unless anything else is specified at the end inside [Square Brackets]  
*P.S. You can add editors in the users tab inside the chatbot*

<details>
  <summary>Click to show timer commands</summary>  

- `!timer Add (command) (response)` !timer add !timer1 This is an example timer
- `!timer edit (name) (response)` !timer edit !timer1 This is example timer #1
- `!activate (timer) (true/false) ` !activate !timer1 false
- `!timer remove (name)` !timer remove !timer1
</details>
