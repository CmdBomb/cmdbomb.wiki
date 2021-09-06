Python: module \_\_init\_\_ 

   
 **\_\_init\_\_**

[index](.)  
[c:\\users\\lucas\\documents\\cmdbomb\\src\\cmdbomb\\\_\_init\_\_.py](file:c%3A%5Cusers%5Clucas%5Cdocuments%5Ccmdbomb%5Csrc%5Ccmdbomb%5C__init__.py)

   
**Classes**

 

 

[builtins.object](builtins.html#object)

[Shell](__init__.html#Shell)

   
class **Shell**([builtins.object](builtins.html#object))

 

[Shell](#Shell)(prefix='=&gt;', notice='')  
   
The main class for CmdBomb. Provides an interactive shell for your application. 

 

Methods defined here:  

**\_\_help\_\_**(self)

Displays this message.

**\_\_init\_\_**(self, prefix='=>', notice='')

Initialize self.  See help(type(self)) for accurate signature.

**register\_command**(self, command, name='')

Registers a command for use in the shell.

**register\_commands**(self, commands)

Registers a `Cmd` [object](builtins.html#object) for use in the shell.

**start**(self)

Starts the shell.

* * *

Data descriptors defined here:  

**\_\_dict\_\_**

dictionary for instance variables (if defined)

**\_\_weakref\_\_**

list of weak references to the object (if defined)