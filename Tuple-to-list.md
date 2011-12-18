# Tuple to list

- Category: Lists, Tuples and Options
- Description: This sample converts a tuple to a list
- Code:
```nemerle
using System;
using System.Console;
using Nemerle;
using Nemerle.Collections;

def tupleToList(t)
{
  t.GetType().GetFields().MapToList(_.GetValue(t))
}

def r = tupleToList(1, 2, 3, 4);
WriteLine(r)
```
- Execution Result:
```
[1, 2, 3, 4]
```

***
[Copyright &copy;](Terms of use, legal notice)
