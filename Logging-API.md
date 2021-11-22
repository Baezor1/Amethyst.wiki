# Logging
If you want to log anything to the console, this logging API is great if you want to avoid adding another addon such as skript-logs. You can use the following syntax to log things!

`log %string% as [a] (info|warn|error)`

An example of this will be the following. I will run these commands and show the output.
```
log "test one" as info
log "test two" as a warn
log "test three" as a error
```
and the output will be...
```
[23:07:32 INFO]: test one
[23:07:34 WARN]: test two
[23:07:37 ERROR]: test three
```