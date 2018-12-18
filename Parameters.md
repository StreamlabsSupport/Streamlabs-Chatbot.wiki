# Parameters Overlook
- [Chat Input Parameters](https://github.com/StreamlabsSupport/Streamlabs-Chatbot/wiki/Parameters#chat-input-parameters)
- [Currency Altering Parameters](https://github.com/StreamlabsSupport/Streamlabs-Chatbot/wiki/Parameters#currency-altering-parameters)
- [Currency Parameters](https://github.com/StreamlabsSupport/Streamlabs-Chatbot/wiki/Parameters#currency-parameters)
- [Date & Time](https://github.com/StreamlabsSupport/Streamlabs-Chatbot/wiki/Parameters#date--time)
- [Event Parameters](https://github.com/StreamlabsSupport/Streamlabs-Chatbot/wiki/Parameters#event-parameters)
- [File Reading Parameters](https://github.com/StreamlabsSupport/Streamlabs-Chatbot/wiki/Parameters#file-reading-parameters)
- [File Writing Parameters](https://github.com/StreamlabsSupport/Streamlabs-Chatbot/wiki/Parameters#file-writing-parameters)
- [Miscellaneous Parameters](https://github.com/StreamlabsSupport/Streamlabs-Chatbot/wiki/Parameters#miscellaneous-parameters)
- [My Channel Data Parameters](https://github.com/StreamlabsSupport/Streamlabs-Chatbot/wiki/Parameters#my-channel-data-parameters)
- [Queue Parameters](https://github.com/StreamlabsSupport/Streamlabs-Chatbot/wiki/Parameters#queue)
- [Quote parameters](https://github.com/StreamlabsSupport/Streamlabs-Chatbot/wiki/Parameters#quote-parameters)
- [Songrequest Parameters](https://github.com/StreamlabsSupport/Streamlabs-Chatbot/wiki/Parameters#songrequests)
- [Sub / Follower Counts Parameters](https://github.com/StreamlabsSupport/Streamlabs-Chatbot/wiki/Parameters#sub--follower-counts)
- [User or Target Channel Data Parameters](https://github.com/StreamlabsSupport/Streamlabs-Chatbot/wiki/Parameters#user-or-target-channel-data-parameters)
- [Users Parameters](https://github.com/StreamlabsSupport/Streamlabs-Chatbot/wiki/Parameters#users-parameters)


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
- $setgame(game) and $settitle(title)
  - Allows you to set the game & title through a command and create presets for certain games
- $mychannel
  - This will be replaced by the channelname where the bot is connected
- $myurl
  - Displays the twitch channel URL for your stream
- $mygame
  - Displays the game you are currently playing
- $mystatus
  - Displays your stream title
- $uptime
  - Displays for how long the stream has been Live
- $currenthosts(NumHostsPerPage)
  - Displays everyone that is currently hosting the stream (Only works when you’re live)

## User or Target Channel Data Parameters
- $userurl
  - Displays the user’s twitch channel URL
- $usergame
  - Displays the user’s last played/current game
- $userstatus
  - Displays the user’s stream title
- $url
  - Displays the target’s twitch channel URL
- $game
  - Displays the target’s current/last played game
- $status
  - Displays the target’s stream title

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

## Quote Parameters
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
  
  
## Currency Parameters
- $currencyname
  - Displays currencyname
- $points
  - Displays the amount of points of the user* or target
- $pointstext
  - Displays the amount of points of the user* or target nicely formatted
- $raids
  - Displays amount of times the user or target has raided the channel
- $rank
  - Displays the users* rank
- $hours
  - Displays amount of hours the user* or target has been in the stream
- $level
  - Displays the users* level (legacy parameter, $points/50)
- $toppoints(X)
  - Displays top X amount of users based on points (Except Caster & Bots)
- $tophours(X)
  - Displays top X amount of users based on hours(Except Caster & Bots)
- $pointspos
  - Displays the users* position in the ranking based on amount of points (local currency only)
- $hourspos
  - Displays the users* position in the ranking based on amount of hours (local currency only)
- $nxtrankreq
  - Displays the amount of points/hours the user* requires for his next rank
- $nxtrank
  - Displays the next rank that the user* can achieve 

> \* *Has to be used together with one of the [Users Parameters](https://github.com/StreamlabsSupport/Streamlabs-Chatbot/wiki/Parameters#users-parameters)*

## Currency Altering Parameters
- $addpoints("targetid","min","max","success message","fail message")
  - Adds points to a certain user and sends a message upon succeeding / failing
- $removepoints("targetid","min","max","success message","fail message","forceremove true or false")
  - Removes points from a certain user and sends a message upon succeeding/failing. Force remove(true/false) removes points even if the user doesn’t have enough.
- $givepoints("fromid","toid","num","success message","fail message","forcegive true or false")
  - Gives points from one person to another
- $value [Only Works inside of $addpoints, $givepoints or $removepoints]
  - Gets replaced with the random value between min & max
- $newbalance(targetid) [Only Works inside of $addpoints, $givepoints or $removepoints]
  - Gets replaced with the remaining balance after a $removepoints, $addpoints or $givepoints transaction


## Sub / Follower Counts Parameters
- $followercount
  - Displays your streams follower count
- $subcount
  - Displays your streams subscriber count
- $gwsubcount
  - Displays your streams gamewisp subscriber count  


## File Reading Parameters
- $readline(FileLocation)
  - Reads the first line of the document
- $readrandline(FileLocation)
  - Reads a random line from the file
- $readspecificline(FileLocation,LineNum)
  - Reads a specific line from the file (Starts from 0)  


## File Writing Parameters
- $savetofile("FileLocation","Text","Success Message","Fail Message")
  - Adds to the end of the file and creates new line
- $overwritefile("FileLocation","Text","SucceedMsg","FailMsg")
  - Overwrites all the data in the .txt file with the added text


## Miscellaneous Parameters
- $readapi(URL)
  - Displays the text on the URL’s page.  
- $countdown(12:00 AM) or $countdown(04/05/2015 12:00 AM)
  - Allows you to start a countdown from the current time to the set
time/date
- $countup(12:00 AM) or $countup(04/05/2015 12:00 AM)
  - Allows you to set a start date for when the bot should start counting


## Date & Time Parameters
- $date
  - Displays the Date based on the format under Quote Settings
- $time
  - Displays the caster’s time
## Queue Parameters
- $queuepos(targetid)
  - This will display the target’s position in the queue
- $queue(amount)
  - This will display the first X amount of people in the queue


## Songrequest Parameters
- $currentsong and $requestedby
  - Return the current song that is being played through songrequest and the username of the users who requested it
- $nextsong and $nextrequestedby 
  - Return the current song that is next in queue and the username of the users who requested it  

## Event Parameters
- $tier
  - Only usable in the GameWisp Chat Notification
- $months
  - Only usable in the GameWisp Chat Resub / Twitch Resub Notification
- $reward
  - Only usable in the GameWisp Chat Notification
- $bits / $totalbits
  - Only usable in the Cheer Chat Notification
- $donationmsg
  - Only usable in the Streamlabs Chat Notification
- $viewers
  - Only usable in the Host Chat Notification