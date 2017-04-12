The console is using a technique called asni escape sequences to color the text
shown, and while linux has no problem with them windows needs some help to show
colors correctly (I mean, Microsoft could have added ansi support in PowerShell
but that'd be way to mainstream, so they decided to make some complex syntax
thingy I absolutely do not understand).

If you care about the console (If you want to send helpfull error feedback I
strongly recommend that) you can download it here http://adoxa.altervista.org/ansicon/
(GitHub https://github.com/adoxa/ansicon ). Downlaod the latest version (as I
write this ANSICON v1.66) and drop the x86 and x64 folder from the zip directly
into the bots main directory. If you start DosBot with DosBot.bat it will find
and use the correct version of Ansicon automatically.

Even tho I could pack the binaries with my bot I do not want to insecure the
users of my bot by having these files packed with it. I hope it's not to hard
for you to download these files.