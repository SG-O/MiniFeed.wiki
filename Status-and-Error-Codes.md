## Status
```
0: Error
1: Ready
2: Busy
3-253: Reserved. Do not use
254: Unknown
255: Reserved. Do not use
```

## Error

### General
```
0: No error
1: Unknown error
2: Hardwares failure
3: Power failure
4: WDT reset
5: Initialisation failure
6: Invalid input
7: Unknown method call
8: User caused
9: CRC error
10: Not executed, Busy
11: Parser error
12-31: Reserved. Do not use
```

### Feeder specific
```
32: Motor stall
33: Configuration error
34: Out of components
35: No tape
36: Storage initialisation error
37: Invalid storage header
38: Storage write error
39: Too many config writes
40: Too many counter writes
41-63: Reserved. Do not use
```

### Mainboard specific
```
64: No feeder
65-127: Reserved. Do not use
```

### Special
```
128-143: Codes for debugging. Not used in release builds.
144-253: Reserved. Do not use
254: Unknown
255: Reserved. Do not use
```