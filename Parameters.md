# Parameters Overlook
- [Users Parameters]()
- [My Channel Data Parameters]()
- [Chat Input Parameters]()
- [Quote parameters]()
- [Currency Parameters]()
- [Custom API Reading Parameter]()
- [File Reading Parameters]()
- [File Writing Parameters]()
- [Miscellaneous Parameters]()

## Users Parameters
- $userid
  -  Displays the user’s id, in case of Twitch it’s the user’s name in lower case characters. Make sure to use $userid when using $addpoints, $removepoints, $givepoints parameters.
- $username
  - Displays the user’s display name. Make use of this parameter when you just want to output a good looking version of their name to chat.
- $targetid
  - Displays the target’s id, in case of Twitch it’s the target’s name in lower case characters. Make sure to use $targetid when using $addpoints, $removepoints, $givepoints parameters
- $targetname
  - Displays the target’s display name. Make use of this parameter when you just want to output a good looking version of their name to chat.
- $touserid
  - Displays the target’s or user’s id, in case of Twitch it’s the target’s or user’s name in lower case characters. Make sure to use $touserid when using
$addpoints, $removepoints, $givepoints parameters.
- $tousername
  - Displays the target’s or user’s display name. Make use of this parameter when you just want to output a good looking version of their name to chat.
- $randuserid
  - Displays a random user that has spoken in chat recently. In case of Twitch it’s the random user’s name in lower case characters. Make sure to use $randuserid when using $addpoints, $removepoints, $givepoints parameters.
- $randusername
  - Displays a random user that has spoken in chat recently. Make use of this parameter when you just want to output a good looking version of their name to chat.
- $botname
  - Displays the bot’s name

## My Channel Data Parameters

- $mychannel
  - This will be replaced by the channelname where the bot is connected

## Chat Input Parameters
- $msg
  - Displays the text after the command
- $arg1 to $arg9
  - $arg1 will give you the first word after the command and $arg9 the ninth. If these parameters are in the command it expects them to be there if they are not entered the command will not post
- $argl1 to $argl9
  - $arg1 will give you the first word after the command but in lowercase and $arg9 the ninth. If these parameters are in the command it expects them to be there if they are not entered the command will not post
- $num1 to $num9
  - Just like $arg but expects a valid integer (number without decimals)
- $randnum(max) or $randnum(min,max)
  - Displays a random number in a specified range
- $dummyormsg
  - This will get replaced by anything behind the command. If there is nothing it be cleared from the response message
- $dummy
  - This is a Dummy that will not post the message if there is nothing behind the command

## Quote parameters
- $randquote
  - Displays a random quote
- $quotes
  - Displays the amount of quotes
- $maxquotes
  - Displays the highest number quote
- $randextra
  - Displays a random value from the extra quotes

## Command & Timer info Parameters
- $desc(description)  
  - Special parameter that can be placed on the first line of a command to sync a custom description to the web
- $commands(NumCommandsPerPage)
  - Displays a list of all available commands for the user
- $timers(NumTimersPerPage)
  - Displays a list of all available Timers 
- $sfx(NumSFXPerPage)
  - Displays a list of all available SFX for the user
- $count
  - Counts the amount of times a command has been used
- $checkcount(command)
  - Displays the count of a specific command

- $queuepos(targetid)
  - This will display the target’s position in the queue
- $queue(amount)
  - This will display the first X amount of people in the queue

- $currentsong and $requestedby
  - Return the current song that is being played through songrequest and the username of the users who requested it
- $nextsong and $nextrequestedby 
  - Return the current song that is next in queue and the username of the users who requested it  

## Currency Parameters
- $currencyname

## File Reading Parameters

## Custom API Reading Parameter

## File Writing Parameters

## Miscellaneous Parameters
- $date
- $time


