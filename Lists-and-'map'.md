# Lists and 'map'

- Category: Lists, Tuples and Options
- Description: This sample shows simple uses of 'Map'
- Code:
```nemerle
using Nemerle;
using System;
using System.Console;

def data = [1, 2, 3, 4];
def r1 = data.Map(_ + 1);
def r2 = data.Map(_.ToString());
def r3 = data.Map(x => (x, x));
WriteLine($"Adding '1' using map = $r1");
WriteLine($"Converting to strings using map = $r2" );
WriteLine($"Tupling up using map = $r3")
```
- Execution Result:
```
Adding '1' using map = [2, 3, 4, 5]
Converting to strings using map = [1, 2, 3, 4]
Tupling up using map = [(1, 1), (2, 2), (3, 3), (4, 4)]
```

***
[Copyright &copy;](Terms of use, legal notice)
