# Lists and Iteration

- Category: Lists, Tuples and Options
- Description: This sample shows simple uses of 'iter'
- Code:
```nemerle
using Nemerle;
using System;
using System.Console;

def data = ["Cats", "Dogs", "Mice", "Elephants"];
data.Iter(x => WriteLine($"item: $x"))
```
- Execution Result:
```
item: Cats
item: Dogs
item: Mice
item: Elephants
```