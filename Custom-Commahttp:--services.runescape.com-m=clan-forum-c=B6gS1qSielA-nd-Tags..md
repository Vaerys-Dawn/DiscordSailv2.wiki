# Custom Command Tags.
### Everything you need to know about S.A.I.L's Custom Command Feature.

S.A.I.L's Custom command system is basically a programming language in its own right.  
you input some text and if you use tags you can tell S.A.I.L to run some code to get  
a different output.

### Tags and how to use them.

* **\#args#**
When you create a custom command with \#args# wherever the tag is is replaced with  
anything written after the custom command name upon executing.  

### How to use \#args#  
```
when creating a custom command simply put #args# where you would like text to be  
replaced as an example here is how we create a simple echo command:  
"$NewCC Echo #args#"  
This command when run will now echo anything you put after the command name  
i.e. "$$Echo Hello World" Will respond with "Hello World".

Note: $$Echo is auto-generated for you on all guilds that S.A.I.L is on.
```
