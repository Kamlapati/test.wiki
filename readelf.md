####Section headers

```
readelf -S filename
```

####Relocations section

```
readelf -r filename
```

####Check stack is executable 
Check RELRO 

```
readelf -l filename
readelf -d ./fullrelro | grep "BIND"  #BIND_NOW indicates that the binary is using full-RELRO
```

#Objdump

```
objdump -h filename
objdump -s -j .dtors filename 
```