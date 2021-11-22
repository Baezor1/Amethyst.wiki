# Uptime
You can easily get the uptime in the form of a timespan with the `uptime` expression.

# Formatting Times
You can format times easily using the `format time %timespan%` expression.

An example of this...
```
broadcast "%uptime%"
broadcast "%format time uptime%"
```
will output...
```
7 minutes and 20.7 seconds
7m and 20s
```