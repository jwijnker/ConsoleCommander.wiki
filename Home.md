# Welcome to the ConsoleCommander wiki!

Here you'll find detailed information about **ConsoleCommander** and how it can be usefull.

## What ConsoleCommander is (not).
ConsoleCommander **is a class library** that can help repeatedly (and so, simply) access components in you application/solution. A first commander (MainCommander) can access provide access to components in your solution, but can also start other commanders. 

**What it is NOT**
- it's no testing framework.
- it doesn't reflect your code.
- it doesn't do anything 'intelligent' on its own.
- it's no management tool (by itself, but you can create some kind of management toolkit out of it easily).

### How it was usefull
* Commanders have been usefull in tracing and debugging applications that were complex, messy and/or opaque.
* Getting more insights by quickly projecting data from your application.
* Also, having to repeatedly execute (complex) tasks on multiple environments without having to do it all manully.
* All logging from your application is visible/usable.

All of this using the existing code in your application and custom code used in your commanders. So there is no need to make changes in the code base of your application, but have it al organised in a project aside of it.