A user guide to get you started with using ServiceX, if you are wanting to setup ServiceX [click here](https://github.com/DGS-Dead-Gnome-Society/ServiceX/wiki/Setup-Guide).

Anything surrounded in triangular brackets is required.
Anything surrounded in square brackets is optional.
A pipe is used to delimit choices which can be passed as an argument.

## Channels
* **Join a channel:** ```chanjoin <channel>```
* **Part a channel:** ```chanpart [channel]```
* **Cycle a channel:** ```chancycle [channel]```
* **List joined channels:** ```chanlist [count|fancy]```

## Utilities
* **Request the current date:** ```date```
* **Request the current time:** ```time```
* **Load a module:** ```module load <module>```
* **Unload a module:** ```module unload <module>```
* **List modules:** ```module list```
* **Enable the automatic loading of a module:** ```module enable <module>```
* **Disable the automatic loading of a module:** ```module disable <module>```

### Echo
**Description:** Not any echo command but a powerful echo command. Echo supports escape characters **\t (Tab)** which will return 4 whitespace characters and **\n (Newline)**. Also supports passing variables to it to return their values such as **$date** and **$time**.

**Syntax:** ```echo ["<string>"]```

**Demonstration:**
```
00:00 <s98259> !echo test
00:00 <Yuki> s98259: test
00:01 <s98259> !echo test1 test2
00:01 <Yuki> s98259: test1 test2
00:01 <s98259> !echo test\ntest\ttest
00:01 <Yuki> s98259: testntestttest
17:46 <s98259> !echo "The current time is:\t$time\nThe current date is:\t$date\ntest\t\t\t\t\ttest"
17:46 <Yuki> s98259: The current time is:    17:46:57
17:46 <Yuki> s98259: The current date is:    2023-01-29
17:46 <Yuki> s98259: test                    test
```

## Fun stuff
* **Get a developers excuse:** ```why```