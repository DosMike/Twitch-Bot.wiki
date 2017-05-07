Chat triggers are used to limit built in commands and create simple custom commands. The Chat triggers for this bot are saved in `chat_trigger.txt` for you to edit.

Lines starting with a semicolon are ignored as comment line to help you document the file.

Starting a line with an exclamation (`!`) tells the bot that this line will limit a built in command. A line starting with a less (`<`) marks a custom command trigger.<br>
Custom command triggers are regular expressions - look them up, you can do freaky stuff with those.<br>
Regular expressions are flagged as case-insensitive, 
You can test them here http://www.regextester.com/ (or at any other website, there are hundreds)

The next line is a list of flags or limits for that trigger as plain text, separated with a comma and a space in order (`,` ` `).<br>
For this line is optional and may be omitted for custom commands, tho it is required for built in commands.<br>
Currently there are the following flags:
* Random - Will pick a random response instead of going through the list in order
* Cooldown:A - Ignore this command for A seconds after the last use
* ClientCooldown:A - Ignore this command for A seconds for a viewer after said viewer used that command
* RankAbove:R - The min rank (rank R exclusive) to use this trigger (Ranks are NONE, FOLLOW,  USER, SUB, MOD, HOST)
* RankMax:R - The max rank (rank R incluseive) to use this trigger (Ranks are NONE, FOLLOW, USER, SUB, MOD, HOST)
* Points - The ammount of points a user hase to spend in order to use a command

For custom commands the following lines start with a greater (`>`) marking a response. This is not permitted when limiting built in command.<br>
A response may not contain line breaks - those are not supported by IRC (the software used for Twitch-chat core).<br>
Following expressions are automatically replaced:
* %sender% - the person that triggered the message
* %rng:~A,B% - a random number between (including) A and (including) B
* %curl:~U% - load a message from a given url U. You can use regex groups inside to parameterize the url ***(currently broken)***

If you catch regex groups you can paste them with the usual $n

### Example for limiting the built in command songrequest:

instead of `<songrequest` or `<!songrequest` use `!songrequest`<br>
You can still technically add a chat trigger that uses the same command-name but it will only fire if the default command was not fired/used. This way you can add timeout messages for example:<br>
```
; Note that this wouldn't work because of all the additional spaces and comments using <-
!songrequest                 <- Configure the default command
Cooldown:120                 <- Set cooldown to 2 minutes

;Write a command that tells viewers the command is on cooldown, when the command above did not trigger
<!songrequest(?:\s.*)        <- Chat trigger for !songrequest - the \s.* means any arguments
Cooldown:5                   <- This trigger now gets a cooldown of 5 seconds
>Songrequest is on cooldown  <- And it has one response telling the command is on cooldown
```

If you write responses before any input (above all triggers) they'll be put in a cyclic queue to be broadcasted
one at a time every two minutes. Because they have no arguments they'll also have no replacement capabilities
***(Also currently not doing anything)***