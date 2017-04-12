The bot has a command to play music on the streamers side. Please ensure that
you are allowed to play the music if you decide to enable this module - It may
require a license or some other form of permit in some countries to broadcast
music in your stream.

The bot will accept YouTube-Links. As The YouTube-API frequently changes I rely
on VideoLAN's VLC Media-Player to open YouTube URLs. Copy the path and name to
you VLC installation into the bots config file under `BOT -> VLC` to enable the
module. It should look something like this:
```
[BOT]
VLC=C:\Program Files\VideoLAN\VLC\vlc.exe
``` 
Now as I said the YouTube-API changes a lot, so you'll probably have to update
the YouTube script in VLC manually (not every minor script change will trigger
a new VLC version to release).

For this, go to [https://git.videolan.org/?p=vlc.git;a=tree](https://git.videolan.org/),
navigate to `share -> lua -> playlist` and click on `raw` at the end of the
line for _*youtube.lua*_. Save this file by hitting CTRL+S and name it
_*youtube.lua*_ (set file type to `*.*` or select any filetype).

Now deactivate the outdated script in VLC, for this, go to the directory where
vlc.exe is located and navigate to lua -> playlist. For the default
installation this should be `C:\Program Files\VideoLAN\VLC\lua\playlist`.
Rename _*youtube.luac*_ to _*youtube._luac*_ (or delete it if you don't care about
backups) and move the previously downloaded _*youtube.lua*_ in this directory.

Now you're done and the next time you start the bot/VLC all YouTube-links
should work fine.