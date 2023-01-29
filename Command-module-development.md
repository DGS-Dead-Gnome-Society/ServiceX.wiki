**This needs documenting**

All modules are stored in the modules directory, command module filenames are in the format "command_foo.py" where "foo" is the name of a command.

All modules require a run() definition like so:
```
def run(self, target, nickname, message):
```

## Send messages to users and in channels with self.msgSend()
The self.msgSend() function is used to send messages to users and in channels.

## Basic Hello World program
Create the file "modules/command_hello.py" and input the following:
```
def run(self, target, nickname, message):
       self.msgSend(target, nickname, "Hello World!")
```
When "hello" is sent to the bot, it should respond with "Hello World!".