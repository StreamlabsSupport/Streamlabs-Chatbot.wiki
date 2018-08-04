# Built in Commands
By default the bot comes with a couple of commands. Most of these commands have special functions that makes them impossible to add as custom commands. If you want to change the response to these built in commands you can do so in `settings` ⚙️ -> `localization`


## Betting
The commands in the list below is for `Editor` only unless anything else is specified at the end inside [Square Brackets]

<details>
  <summary>Click to show Betting Commands</summary>  
  
  
> !bet (id) (amount)  **[Everyone]**  
> Example: !bet 0 500  
> Description: user place a bet of 500 points on option 0  

> !betting start BettingOn|PayoutPercentage|Min|Max|MultiBetting|Options  
> Example: !betting start Will Ankh Survive?|35|1|100|Yes|No|Maybe  
> Description: This starts a custom betting session with custom settings  

> !betting start BettingOn|Options !betting start Will Ankh Survive?|Yes|No|Maybe  
> Example:  
> Description: 

> !betting stop !betting stop  
> Example:  
> Description: 

> !betting abort !betting abort  
> Example:  
> Description: 

> !betting winner (id) !betting winner 0  
> Example:  
> Description: 

</details>


## Command
These commands are all usable by `Editor` only unless anything else is specified at the end inside [Square Brackets] 
*P.S. You can add editors in the users tab inside the chatbot*

<details>
  <summary>Click to show commands</summary>  

> !Command Add (command) (permlvl) (response)   
> Example: !command add !example +a This is an example command everyone can use  
> Description: 
 
> !Command Edit (command) (permlvl) and/or (response)   
> Example: !command edit !example +r Now only for regulars  
> Description: 

> !Command Remove (command)   
> Example: !command remove !example  
> Description: 

> !Command Count (command) (num)   
> Example: !command count !counter 10  
> Description: 

> !Command Usage (command)   
> Example: !command usage !counter A  
> Description: 

> !Enable (command) (true/false)   
> Example: !enable !counter false  
> Description: 

> !Command Cooldown (command) (minutes)   
> Example: !Command Cooldown !counter 5  
> Description: 

> !Command UserCooldown (command) (minutes)   
> Example: !Command UserCooldown !counter 3  
> Description: 

</details>


## Dashboard
These commands are all usable by `Editor` only unless anything else is specified at the end inside [Square Brackets]
*P.S. You can add editors in the users tab inside the chatbot*

<details>
  <summary>Click to show dashboard commands</summary>  

> !status (message)   
> Example: !Status [24h] Charity Stream!  
> Description: 

> !game (message)   
> Example: !game Fortnite  
> Description: 

> !starthost   
> Example: !starthost  
> Description: 

> !stophost   
> Example: !stophost  
> Description: 

</details>


## Giveaway
These commands are all usable by `Editor` only unless anything else is specified at the end inside [Square Brackets]
*P.S. You can add editors in the users tab inside the chatbot*

<details>
  <summary>Click to show giveaway commands</summary>  

> !giveaway start command|prize|MaxEntriesPerUser|Entrycost|Permission   
> Example: !giveaway start !giveaway|print 15x15|1|15|everyone  
> Description: 

> !giveaway start command|prize|permission   
> Example: !giveaway start !giveaway|print 15x15|everyone  
> Description: 

> !giveaway close   
> Example: !giveaway close  
> Description: 

> !giveaway winner   
> Example: !giveaway winner  
> Description: 

</details>


## Points
**Important note** If you change the default !points command in the currency tab you need to replace !points with the new command in the examples below.
These commands are all usable by `Editor` only.  
*P.S. You can add editors in the users tab inside the chatbot*

<details>
  <summary>Click to show poll commands</summary>  

> !points  **[Everyone]**  
> Example: !points  
> Description: 

> !points add (name) (amount)   
> Example: !points add AnkhHeart 100  
> Description: 

> !points remove (name) (amount)   
> Example: !points remove AnkhHeart 100  
> Description: 

> !points add +active (amount)   
> Example: !points add +active 100  
> Description: 

> !points remove +active (amount)   
> Example: !points remove +active 100  
> Description: 

> !points add +viewers (amount)   
> Example: !points add +viewers 100  
> Description: 

> !points remove +viewers (amount)   
> Example: !points remove +viewers 100  
> Description: 

> !transfer (old name) (new name)   
> Example: !transfer MohammedBaraax1 MohammedBaraax  
> Description: 


</details>


## Poll
These commands are all usable by `Editor` only unless anything else is specified at the end inside [Square Brackets]
*P.S. You can add editors in the users tab inside the chatbot*

<details>
  <summary>Click to show poll commands</summary>  

> !poll start VotingOn|Cost|MaxVotes|MultiVoting|Options   
> Example: !poll start Pinapple on pizza?|100|1|false|Yes|No  
> Description: 

> !poll start VotingOn|Options   
> Example: !poll start What should I play next?|Fortnite|Realm Royale  
> Description: 

> !poll stop  
> Example: !poll stop  
> Description: 

</details>


## Queue
These commands are all usable by `Editor` only unless anything else is specified at the end inside [Square Brackets].
*P.S. You can add editors in the users tab inside the chatbot*

<details>
  <summary>Click to show queue commands</summary>  

> !join (note)  **[Everyone]**  
> Example: !join 1v1 random chmapion  
> Description: 

> !queue open (game)  
> Example: !queue open Fortnite  
> Description: 

> !queue close   
> Example: !queue close  
> Description: 

> !queue clear  
> Example: !queue clear  
> Description: 

</details>


## Quotes
These commands are all usable by `Editor` only unless anything else is specified at the end inside [Square Brackets]
*P.S. You can add editors in the users tab inside the chatbot*

<details>
  <summary>Click to show quotes commands</summary>  

> !quote add (text)  **[Add Permission]**  
> Example: !quote add "I am a cat" - AnkhHeart  
> Description: 

> !quote  **[View Permission]**  
> Example: !quote  
> Description: 

> !quote (id)  **[View Permission]**  
> Example: !quote 0  
> Description: 

> !quote edit (id) (text)  
> Example: !quote edit 0 "Is this bot real?" - Castorr91 [28/07/2018]  
> Description: 

> !quote remove (id)    
> Example: !quote remove 1  
> Description: 

</details>


## Settings
These commands are all usable by `Editor` only unless anything else is specified at the end inside [Square Brackets] 
*P.S. You can add editors in the users tab inside the chatbot*

<details>
  <summary>Click to show setting commands</summary>  

> !reg add (name)   
> Example: !reg add AnkhHeart  
> Description: 

> !reg remove (name)   
> Example: !reg remove Ankhheart  
> Description: 

> !sub add (name)   
> Example: !sub add Ankhheart  
> Description: 

> !sub remove (name)   
> Example: !sub remove Ankhheart  
> Description: 

> !blacklist add (name)   
> Example: !blacklist add Ankhheart  
> Description: 

> !blacklist remove (name)    
> Example: !blacklist remove Ankhheart  
> Description: 

</details>


## Songrequest
These commands are all usable by `Editor` only unless anything else is specified at the end inside [Square Brackets].
*P.S. You can add editors in the users tab inside the chatbot*

<details>
  <summary>Click to show songrequest commands</summary>  

> !songrequest (url)  **[Request Permission]**  
> Example: !songrequest https://www.youtube.com/watch?v=IIKPA8Z-D0g  
> Description: 

> !songrequest (id)  **[Request Permission]**  
> Example: !songrequest IIKPA8Z-D0g  
> Description: 

> !skip **[Skip Permission]**  
> Example: !skip  
> Description: 

> !veto **[Veto Permission]**  
> Example: !veto  
> Description: 

> !songblacklist add (id)  
> Example: !songblacklist add dQw4w9WgXcQ  
> Description: 

> !songblacklist remove (id)  
> Example: !songblacklist remove dQw4w9WgXcQ  
> Description: 

> !volume (number)   
> Example: !volume 50  
> Description: 

> !wrongsong **[Everyone]**  
> Example: !wrongsong  
> Description: 

</details>


## Timers
These commands are all usable by `Editor` only unless anything else is specified at the end inside [Square Brackets]  
*P.S. You can add editors in the users tab inside the chatbot*

<details>
  <summary>Click to show timer commands</summary>  

> !timer Add (command) (response)  
> Example: !timer add !timer1 This is an example timer  
> Description: 

> !timer edit (name) (response)   
> Example: !timer edit !timer1 This is example timer #1  
> Description: 

> !activate (timer) (true/false)   
> Example: !activate !timer1 false  
> Description: 

> !timer remove (name)   
> Example: !timer remove !timer1  
> Description: 

</details>
