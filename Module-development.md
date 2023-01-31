**This needs documenting, I'm not very good at writing development documentation however I've laid out some basics to go off and learn from.**

All modules are stored in their very own directory within the modules directory, this means that if a module is called **foo** then it will be stored within the **modules/foo/** directory. Each module has a file containing its initial code called **init.py** and is the first file to be invoked.

## Functions
* **self.msgSend()**: Send message to a user or in a channel (Parses **\n** and **\t**)
* **self.chanJoin()**: Join a channel and add to the database
* **self.chanPart()**: Part a channel and remove from the database
* **self.dataGrid()**: Construct a grid of data suitable for passing to **self.msgSend()**
* **self.chunkifyList()**: Break down a list into lists of more or less equal size, the output of this function can be passed to the **self.dataGrid()** to create a grid of data suitable for passing to **self.msgSend()**
* **self.variableParse()**: When a string containing variables is passed to this function, the variables are stripped and a string is returned with data in their place. The name of variables is supposed to be self-explanatory.
* **self.loadModule()**: Load a module
* **self.unloadModule()**: Unload a module
* **self.enableModule()**: Enable a module, this will mark the module as **enabled** inside the database, that means that the module will be automatically loaded into memory
* **self.disableModule()**: Disable a module, this will mark the module as **disabled** inside the database, that means that the module will not be automatically loaded into memory however you can still load it manually with **self.loadModule()**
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

## Have a command return a grid of data
```
def command_table(self, arguments):
    target, nickname, message = arguments
    self.msgSend(target, nickname, self.dataGrid([['Product', 'Weight'], ['Rice', '500g'], ['Pasta', '250g']]))
```
**Demonstration:**
```
14:39 <s98259> !table
14:39 <Yuki> s98259: Product    Weight
14:39 <Yuki> s98259: Rice       500g
14:39 <Yuki> s98259: Pasta      250g
```

## Creating variables
ServiceX has a variable system where developers can assign variables which the value of can be returned over IRC in channels and PM, these variables could probably be seen as constants depending on which perspective you look at them from, for example from an IRC end user perspective, they're constant and never changing, they're hard coded, this may change in the future to allow variables to be assigned and changed over IRC instead of in code.

One use for variables is constructing strings from substrings via IRC channels and PM. To assign a variable, you must create a definition in your module file called **variable_foo** where **foo** is the name of the variable. Lets say we want our variable to be called **hello** and we want it to return **Hello World!**, you would do that like so:
```
def variable_hello(self):
    return "Hello World!"
```
When the bot is passed **$hello** over IRC somehow, it should return **Hello World!** as its value. Below is a demonstration of that using the **echo** command so we can see its return.

**Demonstration:**
```
13:06 <s98259> !echo $hello
13:06 <Yuki> s98259: Hello World!
13:09 <s98259> !echo $hello And hello nito!
13:09 <Yuki> s98259: Hello World! And hello nito!
13:10 <s98259> !echo "$hello\nAnd hello nito!"
13:10 <Yuki> s98259: Hello World!
13:10 <Yuki> s98259: And hello nito!
```