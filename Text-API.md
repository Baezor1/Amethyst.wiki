# Tooltips
You can easily create tooltips with Amethyst. You can use the following syntax to try it out!

```
tooltip %string% with %strings%
```

An example of this is shown below:
```
send formatted tooltip "&3Example" with ("&eLine One", "&bLine Two" and "&cLine Three") to player
```
The result is...

![](https://github.com/Baezor1/Amethyst/blob/main/wiki/images/tooltip.png?raw=true)

# Commands
Create clickable chat messages that will force a user to run a command!

```
[click] command %string% with %string%
```
An example is shown below...
```
command "/spawn" with "&bClick here to go to spawn!"
```
# Links
Create clickable chat messages that will force a user to open a link!

```
[click] link %string% with %string%
```
An example is shown below...
```
link "https://baezor.com" with "&eMy website :)"
```