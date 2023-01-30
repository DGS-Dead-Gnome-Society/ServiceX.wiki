**This needs documenting, I'm not very good at writing development documentation however I've laid out some basics to go off and learn from.**

All modules are stored in the modules directory, command module filenames are in the format "command_foo.py" where "foo" is the name of a command.

All modules require a run() definition like so:
```
def run(self, target, nickname, message):
```

## Functions
* **self.msgSend()**: Send message to a user or in a channel
* **self.chanJoin()**: Join a channel and add to the database
* **self.chanPart()**: Part a channel and remove from the database
* **self.frameData()**: Construct a dataframe from data suitable for passing to self.msgSend()**
* **self.variableParse()**: When a string containing variables is passed to this function, the variables are stripped and a string is returned with data in their place. The name of variables is supposed to be self-explanatory.
* **self.loadModule()**: Load a module
* **self.callCommand()**: Call a command

## Basic Hello World program
Create the file "foo.py" in the modules directory where "foo" can be anything for example "mymodule" and input the following:
```
def command_hello(self, arguments):
    target, nickname, message = arguments
    self.msgSend(target, nickname, "Hello World!")
```
When "hello" is sent to the bot, it should respond with "Hello World!".