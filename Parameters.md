## Basic Parameters
- $desc(description)  
  - Special parameter that can be placed on the first line of a command to sync a custom description to the web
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
- $msg
  - Displays the text after the command
- $mychannel
  - This will be replaced by the channelname where the bot is connected
- $dummyormsg
  - This will get replaced by anything behind the command. If there is nothing it be cleared from the response message
- $dummy
  - This is a Dummy that will not post the message if there is nothing behindthe command
- $arg1 to $arg9
  - $arg1 will give you the first word after the command and $arg9 the ninth. If these parameters are in the command it expects them to be there if they are not entered the command will not post
- $argl1 to $argl9
  - $arg1 will give you the first word after the command but in lowercase and $arg9 the ninth. If these parameters are in the command it expects them to be there if they are not entered the command will not post
- $num1 to $num9
  - Just like $arg but expects a valid integer (number without decimals)
- $randnum(max) or $randnum(min,max)
- $randquote
- $randextra
- $quotes
- $maxquotes
- $count
- $checkcount(command)
- $commands(NumCommandsPerPage)
- $queuepos(targetid)
- $queue(amount)
- $timers(NumTimersPerPage)
- $date
- $time
- $sfx(NumSFXPerPage)
- $currencyname
- $currentsong and $requestedby
- $nextsong and $nextrequestedby

## Currency Parameters

## File Reading Parameters

## Custom API Reading Parameter

## File Writing Parameters

## Miscellaneous Parameters