**This needs documenting, I'm not very good at writing development documentation however I've laid out some basics to go off and learn from.**

All modules are stored in the modules directory, module filenames are in the format "foo.py" where "foo" is the name of the module.

## Functions
* **self.msgSend()**: Send message to a user or in a channel (Parses **\n** and **\t**)
* **self.chanJoin()**: Join a channel and add to the database
* **self.chanPart()**: Part a channel and remove from the database
* **self.frameData()**: Construct a dataframe from data suitable for passing to **self.msgSend()**
* **self.variableParse()**: When a string containing variables is passed to this function, the variables are stripped and a string is returned with data in their place. The name of variables is supposed to be self-explanatory.
* **self.loadModule()**: Load a module
* **self.unloadModule()**: Unload a module
* **self.callCommand()**: Will check if command exists in the loaded modules and if it does will call it

## Basic Hello World command
Lets say we want the command **hello** to respond with **Hello World!**, you first need to create the file **foo.py** in the modules directory where **foo** can be anything for example **mymodule** and input the following:
```
def command_hello(self, arguments):
    target, nickname, message = arguments
    self.msgSend(target, nickname, "Hello World!")
```
When **hello** is sent to the bot, it should respond with **Hello World!**.

**Demonstration:**
```
14:39 <s98259> !hello
14:39 <Yuki> s98259: Hello World!
```

## Have a command return a table of data
```
def command_table(self, arguments):
    target, nickname, message = arguments
    self.msgSend(target, nickname, self.frameData(['Product', 'Weight'], [['Rice', '500g'], ['Pasta', '250g']]))
```
**Demonstration:**
```
14:39 <s98259> !table
14:39 <Yuki> s98259:    Product    Weight
14:39 <Yuki> s98259: 0  Rice       500g
14:39 <Yuki> s98259: 1  Pasta      250g
```