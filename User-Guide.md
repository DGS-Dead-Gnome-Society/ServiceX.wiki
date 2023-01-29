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
Not any echo command but a powerful echo command. Echo supports escape characters \t (Tab) which will return 4 whitespace characters and \n (Newline). Also, ServiceX's tag system can be used with echo.
* **Echo a string of text:** ```utilities echo ["<string>"]```

## Fun stuff
* **Get a developers excuse:** ```fun why```