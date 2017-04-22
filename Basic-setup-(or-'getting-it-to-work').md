First things first: in case you did not already do that, start up the bot once.
You'll see it'll download all global emoted automatically into a zip file and
create a `emotes_scanned.inf` besides the `emotes.zip` in the applications
directory. For now we can ignore the zip, just note that the bot will
redownload the filed every time you delete the `emotes_scanned.inf` and start
the bot.

Now we will open the `DosBot.ini` file. In case you're unfamiliar with
ini-files they are pretty straight forward: any line starting with an ; marks
a comment and does nothing. A line that start with [ and ends with ] tells you
here's where a group starts and every other line should be like
`property=value`. In short: every group has properties and every property holds
a value.

We will only need the `[IRC]` group for now as that's where you configure the bot
to connect to your chat.

For this change the value for `Username` to the name
of the channel your bot should run on (Hint: you need to own that channel). In
the easies case that should be your channel name. Or the name of your
channel-bot-account if you think that looks better.

Next thing that account needs is an oauth token for the chat. If you do not
know what that is or do not have one yet you can simply go to
http://www.twitchapps.com/tmi/ sign in and link that with you bot account and
it will give you a oauth token that looks something like this:
`oauth:mpsd28zu5n54z9782dcj9m8z542`. Copy that whole text and put it as value
for the `Token` property within the `[IRC]` Group in the `DosBot.ini`.

Finally if you decided to use a seperate bot account you have to tell him what
channel it's supposed to join in. By default it will join in the channel named
like the value for `Username`, so the bot's own channel. For external bot we
do not want that so you have to remove the `;` in front of the 
`;ChannelOverride=channelToJoin`-line and change the value accordingly.

Let's you your channel is called SuperStreamer and you want the bot to run on
your account, then the `[IRC]` group should now look something like this:
```ini
[IRC]
Username=SuperStreamer
Token=oauth:mpsd28zu5n54z9782dcj9m8z542
;ChannelOverride=channelToJoin
```
In case SuperStreamer made a bot account called SuperBot where the bot should
run on the `[IRC]` group should look more like this:
```ini
[IRC]
Username=SuperBot
Token=oauth:mpsd28zu5n54z9782dcj9m8z542
ChannelOverride=SuperStreamer
```

If you start the bot now it should connect to your chat. If you type `DosBot`
in your channel chat the bot should now reply automatically, informing you
that it's running.

***In order to stop the bot correctly DO NOT close it with the red X button on
top of the console window! Instead bring that window on top and focus it, then
press return (or enter).*** - Otherwise the vlc player may stay open in the
background and your viewers loosing points they gained during the stream!