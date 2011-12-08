# Basic Array Construction

- Category: Arrays, Hash Tables and Dictionaries
- Description: This sample demonstrates basic array construction.
- Code:
```
using System;
using System.Console;
using Nemerle;
using Nemerle.Collections;

    def emptyA : array[int]  = array[];
    def smallNumsA           = array[1, 2, 3];
    def emptyA2 : array[int] = array(5);
    
    WriteLine($"emptyA = ..$emptyA");
    WriteLine($"nsmallNumsA = ..$smallNumsA");
    WriteLine($"nemptyA2 = ..$emptyA2");
```
- Execution Result:
```
emptyA = 
nsmallNumsA = 1, 2, 3
nemptyA2 = 0, 0, 0, 0, 0
```

***
[Copyright &copy;](Terms of use, legal notice)
