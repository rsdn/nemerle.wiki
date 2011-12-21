# Basic List Construction

- Category: Lists, Tuples and Options
- Description: This sample demonstrates basic list construction
- Code:
```nemerle
using Nemerle;
using System;
using System.Console;
using Nemerle.ComputationExpressions;

// Create an empty list
def emptyL = [];

// Create a simple floating-point number list
def smallFloatsL = [1.0, 2.0, 3.0, 4.0];

// Create a list using a range expression - same rules as with arrays, step is optional
def listRngExp = $[0, 2..10];

// Create a list using a function based on index
def listByInit = $[i * i * i, i in [0 .. 5]];//List.init 5 (fun i -> i * i *i)

// Create a list using list comprehension
def listLC = $[i * 2, i in [1 .. 5]];
       
// Another example of list comprehension
def listLC2 = comp list { 
                          foreach (p in [(0, 0), (1, 1), (2, 4), (3, 9), (4, 16), (5, 25), (6, 36)])
                          {
                            match (p)
                            {
                              | (a, _) when (a % 2 == 0) => yield p
                              | (_, _)                => () 
                            }
                          }
                        }
                            
WriteLine($"emptyL = $emptyL");
WriteLine($"smallFloatsL = $smallFloatsL");
WriteLine($"listRngExp = $listRngExp");
WriteLine($"listByInit = $listByInit");
WriteLine($"listLC = $listLC");
WriteLine($"listLC2 = $listLC2")
```
- Execution Result:
```
emptyL = []
smallFloatsL = [1, 2, 3, 4]
listRngExp = [0, 2, 4, 6, 8, 10]
listByInit = [0, 1, 8, 27, 64, 125]
listLC = [2, 4, 6, 8, 10]
listLC2 = [(0, 0), (2, 4), (4, 16), (6, 36)]
```