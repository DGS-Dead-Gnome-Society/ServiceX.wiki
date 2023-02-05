A user guide to get you started with using ServiceX, if you are wanting to setup ServiceX then [click here](https://github.com/DGS-Dead-Gnome-Society/ServiceX/wiki/Setup-Guide).

Anything surrounded in triangular brackets is required.
Anything surrounded in square brackets is optional.
A pipe is used to delimit choices which can be passed as an argument.

## Utilities
* **Load a module:** ```module load <module>```
* **Unload a module:** ```module unload <module>```
* **List modules:** ```module list```
* **Enable the automatic loading of a module:** ```module enable <module>```
* **Disable the automatic loading of a module:** ```module disable <module>```

## Basics
### How to return a list of commands (Utilities module)
```
01:34 <s98259> !commands
01:34 <YukiChan> s98259: There are 15 commands from 3 modules available, these commands are:
01:34 <YukiChan> s98259: commands  echo  module  time   chancycle  chanlist  dice       why
01:34 <YukiChan> s98259: date      help  nick    uname  chanjoin   chanpart  digiclock
```
### Joining, parting and listing joined channels
* **Join a channel:** ```chanjoin <channel>```
* **Part a channel:** ```chanpart [channel]```
* **Cycle a channel:** ```chancycle [channel]```
* **List joined channels:** ```chanlist [count|fancy]```
## Using the date command (Utilities module)
**Description:** The date command is used to request the date and time.
### Formatting
The date command supports the interpreted sequences supported by the date command on Unix/Unix-like systems and can be specified to date with the **-f** or **--format** option like so:
```
00:00 <Helenah> !date -f "%Y-%m-%d %H:%M:%S"
00:00 <YukiChan> Helenah: 2023-02-05 00:00:26
```
Or you could be more creative:
```
00:00 <Helenah> !date -f "The current date is %Y-%m-%d and the current time is %H:%M:%S."
00:00 <YukiChan> Helenah: The current date is 2023-02-05 and the current time is 00:00:26.
```
### Time zones
You can also specify a time zone string from the tz database with the **-t** or **--timezone** option, the following example shows you how to get the date and time for Amsterdam.
```
00:03 <Helenah> !date -f "%Y-%m-%d %H:%M:%S %Z" -t "Europe/Amsterdam"
00:03 <YukiChan> Helenah: 2023-02-05 01:03:35 CET
```
The standard path for the timezone database is /usr/share/zoneinfo/ on GNU/Linux distributions, macOS and some other Unix-like systems. If this path exists on your Unix-like system and is populated then you should be able to return a list like so:
```
awk '/^Z/ { print $2 }; /^L/ { print $3 }' /usr/share/zoneinfo/tzdata.zi
```
If you do not have a Unix-like system or the Unix-like system that you have does not support zoneinfo then you can still get a list of time zones from the zt database by clicking [here](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones#List), from the list, it is the **TZ database name** that you want.

If you do not specify **-t** or **--timezone** option then the system time will be returned instead and **%Z** will not return anything (This may change in the future).
## Using the echo (Utilities module)
**Description:** Echo a string of text back to you
### Most basic usage
```
00:53 <s98259> !echo Hello World!
00:53 <YukiChan> s98259: Hello World!
```
### Parsing escape sequences
To parse escape sequences, you need to pass the **-e** option like so:
```
17:46 <s98259> !echo -e "The current time is:\t$time\nThe current date is:\t$date\ntest\t\t\t\t\ttest\n"
17:46 <YukiChan> s98259: The current time is:    17:46:57
17:46 <YukiChan> s98259: The current date is:    2023-01-29
17:46 <YukiChan> s98259: test                    test
17:46 <YukiChan> s98259:
```
You can also tell echo not to parse trailing newlines with the **-n** option like so:
```
17:46 <s98259> !echo -e -n "The current time is:\t$time\nThe current date is:\t$date\ntest\t\t\t\t\ttest\n"
17:46 <YukiChan> s98259: The current time is:    17:46:57
17:46 <YukiChan> s98259: The current date is:    2023-01-29
17:46 <YukiChan> s98259: test                    test
```
Please note that the quotation marks around the string are important, if you do not surround your string in quotation marks then the escape sequences will not be parsed and your output will look more like so:
```
00:49 <s98259> !echo -e The current time is:\t$time\nThe current date is:\t$date\ntest\t\t\t\t\ttest
00:49 <YukiChan> s98259: The current time is:t00:49:41nThe current date is:t2023-02-05ntestttttttest
```
## Fun stuff (Fun module)
These commands are **just for fun**, they are **toys** and to only be used in channels where appropriate, some of these commands are noisy and will be considered anti-social in some or most environments, please try to respect the people around you, ask channel owners for permission to have your bot in their channels.
* **Get a developers excuse:** ```why```
### A digital clock (Yes, with the eight segment display feel but over IRC)
You can return the time using the **digiclock** command. The following image shows how the clock looks, please note that if your IRC client or terminal emulator does not use a **monospace font** then the clock will not display properly and such display problems are not faults with the clock but your choice of font or default font. Seems as a lot of [ASCII](https://en.wikipedia.org/wiki/ASCII_art) and [ANSI](https://en.wikipedia.org/wiki/ANSI_art) art flies around on IRC, it is recommended that you use a monospace font for your IRC client or terminal emulator. Just like with the date command, digiclock supports the **-t** or **--timezone** option.

![](https://raw.githubusercontent.com/DGS-Dead-Gnome-Society/ServiceX/main/images/digiclock.png)
### Dice (Yes, as in the ones you roll for fun)
Running the **dice** command on its own will return the following:
```
02:57 <Helenah> !dice
02:57 <YukiChan> Helenah: You rolled a single dice with 6 sides and got a 5.
02:57 <Helenah> !dice
02:57 <YukiChan> Helenah: You rolled a single dice with 6 sides and got a 1.
```
However specifying the **-c** or **--count** option will allow you to define the number of dice you want to roll like so:
```
03:04 <Helenah> !dice -c 20
03:04 <YukiChan> Helenah: You rolled 20 dice with 6 sides and got a 6, 2, 4, 6, 5, 2, 1, 1, 1, 2, 2, 6, 6, 1, 3, 1, 5, 5, 5 and a 6.
03:04 <Helenah> !dice -c 20
03:04 <YukiChan> Helenah: You rolled 20 dice with 6 sides and got a 1, 1, 4, 3, 3, 3, 2, 2, 2, 5, 3, 1, 6, 5, 6, 1, 6, 2, 2 and a 1.
```
And specifying the **-s** or **--sides** option will allow you to define the number of sides like so:
```
03:06 <Helenah> !dice -s 20
03:06 <YukiChan> Helenah: You rolled a single dice with 20 sides and got a 18.
03:06 <Helenah> !dice -s 20
03:06 <YukiChan> Helenah: You rolled a single dice with 20 sides and got a 15.
```
### Digits (Display digits like digiclock does)
You can return a digit or a sequence of digits in box characters using the **digits** command. The following image shows how the digits look, please note that if your IRC client or terminal emulator does not use a **monospace font** then the digits will not display properly and such display problems are no fault of the digits command but your choice of font or default font. Seems as a lot of [ASCII](https://en.wikipedia.org/wiki/ASCII_art) and [ANSI](https://en.wikipedia.org/wiki/ANSI_art) art flies around on IRC, it is recommended that you use a monospace font for your IRC client or terminal emulator.

![](https://raw.githubusercontent.com/DGS-Dead-Gnome-Society/ServiceX/main/images/digits.png)