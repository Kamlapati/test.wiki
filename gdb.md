### find memory layout (and stack and heap addresses range)
```
i files
b main
r
i proc
shell cat /proc/procID/maps


info proc mappings
```
#### hooking addresses 
```
define hook-stop
   >x/64wx addresses
   >end
```


#### ignore bp 

```
ignore 3 1000000   # set ignore count very high. 3 is bp number

info break 3       # tells you how many times the breakpoint has been hit, 
                      # which is exactly the count you want
```