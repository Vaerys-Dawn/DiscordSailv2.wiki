### Everything you need to know about S.A.I.L's Custom Command Feature.

S.A.I.L's Custom command system is basically a programming language in its own right.  
you input some text and if you use tags you can tell S.A.I.L to run some code to get  
a different output.

# Creating a Custom command.
You can create a custom command using S.A.I.L by running the following command:  
`$NewCC [Command Name] [Contents]`  
Each user gets a certain amount of Custom command slots based on their position  
in the server:  
```
Base User +10  
Trusted Role +20  
Manage Messages Perms +40  
Administrator Perms +100
```  
when you run out of slots you will be unable to create any more custom commands.  

[To top](https://github.com/Vaerys-Dawn/DiscordSailv2/wiki/Custom-Command-Guide)
# Tags and how to use them.
Custom commands tags are basically code. they allow you to create messages based  
on variables and other things.

## **\#args#**
\#args# is the most basic of custom commands. this tag will be replaced with  
any text placed after the command name upon execution.

### How to use \#args#  
```
When creating a custom command simply put #args# where you would like text to be  
replaced as an example here is how we create a simple echo command:  
"$NewCC Echo #args#"  
This command when run will now echo anything you put after the command name.  
"$$Echo Hello World" Will respond with "Hello World".
```
Notes:  
* $$Echo is auto-generated for you on all guilds that S.A.I.L is on.
* \#args# is limited to 500 chars for all instances of #args# in the custom command  
for instance if you have 2 instances of #args# then each instance will be limited  
to 250 chars each.

[To top](https://github.com/Vaerys-Dawn/DiscordSailv2/wiki/Custom-Command-Guide)
## **\#args!#{[Position]}**
Much like \#args# this tag will grab text that was placed after the command name  
however unlike \#args# \#args!# will grab a specific word from the position specified  
when creating the custom command.

### How to use \#args!#{}
```
When creating a custom command simply place #args!#{[Position]} where you like  
one thing to note is that [Position] should be replaced with a number. here is  
how you would go about creating a custom command using #args!#:  
"$NewCC Args! #args!#{2}"
This command will now print out the word that is placed second when executing it:
"$$Args! Hello World" will respond with "World"
```
Notes:
* If you use anything other than a number when using this tag it will print  
out \#ERROR# in place of the tag when you execute the command.

[To top](https://github.com/Vaerys-Dawn/DiscordSailv2/wiki/Custom-Command-Guide)
## \#random#{[Rand1];;[Rand2];;[Rand3]...}
This tag allows for a purely random output based on what you input when creating the  
command. you can put as many options as you like as long as you don't go over the char  
limit.
### How to use \#random#{}
```
Creating a custom command using #random# is fairly simple here is an example:  
"$NewCC random #random#{Hello;;World}"
This command will then choose at random the output:
"$$random" will respond with either "Hello" or "World" at random.
```
Notes:
* Don't try to nest #random# tags or any other tags that use `{}` as it will  
just print an error.

[To top](https://github.com/Vaerys-Dawn/DiscordSailv2/wiki/Custom-Command-Guide)
## \#ifRole#{[Role Name];;[Response True];;[Response False]}
The \#ifRole# Tag allows you to have a specific response based on the roles  
the person executing the command has.
### How to use \#ifRole#{}
```
The tag #ifRole# is pretty much the same as and other type of "if" code you need  
to say what you want the role name to contain and the true and false outputs of  
the command, here is an example:  
"$NewCC IfRole #ifRole#{Admin;;Hello Admin;; Hello World}"
This sets it up so that based on whether or not a user has a role with admin in  
the name it will respond with either "Hello Admin" if they do and "Hello World"  
if they don't.
```
Notes:
* Don't try to nest #ifRole# tags or any other tags that use `{}` as it will  
just print an error.
* The role name portion of the tag can doesn't need to be the full role name  
to get the true response, it can just be a portion of it and isn't case sensitive

[To top](https://github.com/Vaerys-Dawn/DiscordSailv2/wiki/Custom-Command-Guide)  
## \#ifName#{[Display Name];;[Response True];;[Response False]}
The \#ifName# Tag allows you to have a specific response based on the Display  
Name of the user running the custom command.
### How to use \#ifName#{}
```
The tag #ifName# Works in a very similar way to \#ifRole# in that it responds  
based on a variable. the way you use it is is as follows:  
"$NewCC IfName #ifName#{Dawn;;Hello Dawn;; Hello World}"
This is great for responding to specific people or for hiding something from  
people without the variable in their display name here, i.e. if my Display name  
contained "Dawn" and I ran the above command it would respond with "Hello Dawn"  
but if it didn't it would simply respond with "Hello World"  
```
Notes:
* Don't try to nest #ifRole# tags or any other tags that use `{}` as it will  
just print an error.
* The role name portion of the tag can doesn't need to be the full role name  
to get the true response, it can just be a portion of it and isn't case sensitive

[To top](https://github.com/Vaerys-Dawn/DiscordSailv2/wiki/Custom-Command-Guide)  
