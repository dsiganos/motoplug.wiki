Connect the segger to the RM186 as follows:

```
Pin 2 of segger (JTAG IO) <---> nRESET pin of RM186
Pin 4 of segger (CLK)     <---> SWD/SWK pin 23 of RM186
Pin 1 of segger is VCC input for segger
Pin 5 of segger is GND
```

TO check connectivity to segger:
```
nrfjprog -i
```

To check connectivity to the RM186:
```
nrfjprog --readregs
```