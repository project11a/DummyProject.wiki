## Welcome to the DummyProject wiki!

DummyProject does nothing new. It is a collection of modules merged together to build a system. The most basic modules are built with Python 3 (and it's standard library) as a sole dependency. The major exception of this is the http.interactive gui driver which makes use of [Ext JS](http://www.sencha.com) (should be fine with GPL versions).

It's idea is to build a system, where all components merge into one runtime to optimize the lower workflow. Additionally, Python and the merge are able to provide in-system-debugging and most direct interaction options between components.
Even though the system works so far, it's still having flaws that need more workout. Few things (looking at the db or data.abc modules) can also be replaced with long preexisting solutions, however, they should work as well. At this point, we're looking forward for some new ideas :) 

### Places
Everything related to the system itself takes place under the system package. Don't ask me why.
It's still messy in there.
Top level modules:
  - **[event](event)**
     Not yet implemented in a meaningful manner - but works already.
  - **[coop](coop)**
     The Core. Concurrency ahead!
  - **[service](service)**
     Services. Pretty simple module that provides bases for various types (of concurrency).
  - **[timer](timer)**
     Timer. Trying to reduce overhead by using a service.
  - **[file](file)**
     Re-implementing the basic file system so you can treat it badly :)

Top level packages:
  - **[apps](apps)**    Sets of apps that deal with the system itself.
  - **[user](user)**    Not very complete user framework, sorry.
  - **[data](data)**    Sparse (heap file) controller and abc (B+ tree) controller.
  - **[cache](cache)**    Midsaving solutions (how to quickly store an autosave?).
  - **[db](db)**    This should (at least) be a try to implement database-agnostics. Not sure if it worked.
  - **[cms](cms)**    Yeah, sure. Who would not try to? Is in focus but not yet useful at all.
  - **[gui](gui)**    Interesting GUI framework, take a look!

Important things:
  - **[tool.debug](tool/debug)**    Multi-session IDLE service with additional tcp-server-service.

### ToDo
With respect to it's size, the project is very badly maintained in terms of tracking issues and changeslogs. 
At least so far. Things to fix up very soon:
- **System logs** Right. The system does most likely just print debug to stdout and that's it. Not good.
- **System permissions** Very bad. The system has a user framework but does not yet ever check any permission. 
- **System files access** Another one. Most of the system is not yet using the internal file system.

Many more problems are to be tracked elsewhere.

### Footnote
This is all good and fun. But there is a big issue: **Besides of serving the system itself, this project can not yet do anything for you**! Except for rare cases where you would like to browse or edit files. It uses [AceEdit](https://github.com/ajaxorg/ace/) which became my favorite. A Hex-Edit has been in as well...

Even though the system has enough open issues for a few years, new things will be tested whenever possible (they may grab priority immediately). This is a testing nature ensuring that the basics are fine so far.