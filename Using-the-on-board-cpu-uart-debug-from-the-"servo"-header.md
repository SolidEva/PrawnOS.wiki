add the following to the cmdline file in BuildResources:

```
console=ttyS2,115200n8 earlyprintk=ttyS2,115200n8
```

Then connect like this. Image from "The road to liberating software at the lower levels". 
![](https://github.com/SolidHal/PrawnOS/raw/master/resources/DocumentationResources/c201-servo-uart-pinout.png)
![](https://github.com/SolidHal/PrawnOS/raw/master/resources/DocumentationResources/asus_c201_debug_header.png)