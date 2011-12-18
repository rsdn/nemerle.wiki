# Tuple to list

- Category: Lists, Tuples and Options
- Description: This sample converts a tuple to a list
- Code:
```nemerle
using System;
using System.Console;
using Nemerle;
using Nemerle.Collections;

def tupleToList[T](tuple : T)
{
  tuple.GetType().GetFields().MapToList(_.GetValue(tuple))
}

def tuple = (1, 2, 3, 4);
def result = tupleToList(tuple);
WriteLine(result)
```
- Execution Result:
```
[1, 2, 3, 4]
```

***
[Copyright &copy;](Terms of use, legal notice)
