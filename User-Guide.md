A user guide to get you started with using ServiceX, if you are wanting to setup ServiceX [click here](https://github.com/DGS-Dead-Gnome-Society/ServiceX/wiki/Setup-Guide).

Anything surrounded in triangular brackets is required.
Anything surrounded in square brackets is optional.
A pipe is used to delimit choices which can be passed as an argument.

## Channels
* **Join a channel:** ```channel join <channel>```
* **Part a channel:** ```channel part [channel]```
* **Cycle a channel:** ```channel cycle [channel]```
* **List joined channels:** ```channel list [count|fancy]```

## Utilities
* **Request the current date:** ```utilities date```
* **Request the current time:** ```utilities time```

### Echo
**Description:** Not any echo command but a powerful echo command. Echo supports escape characters \t (Tab) which will return 4 whitespace characters and \n (Newline). Also, ServiceX's tag system can be used with echo.

**Syntax:** ```utilities echo ["<string>"]```

**Demonstration:**
```
00:00 <s98259> !utilities echo test
00:00 <Yuki> s98259: test
00:01 <s98259> !utilities echo test test
00:01 <Yuki> s98259: test
17:46 <s98259> !utilities echo "The current time is:\t<time>\nThe current date is:\t<date>\ntest\t\t\t\t\ttest"
17:46 <Yuki> s98259: The current time is:    17:46:57
17:46 <Yuki> s98259: The current date is:    2023-01-29
17:46 <Yuki> s98259: test                    test
```

## Fun stuff
* **Get a developers excuse:** ```fun why```