# Lists and Iteration

- Category: Lists, Tuples and Options
- Description: This sample shows simple uses of 'Iter' and foreach operator
- Code 1:

```nemerle
using System.Console;

def data = ["Cats", "Dogs", "Mice", "Elephants"];
foreach (x in data)
  WriteLine($"item: $x");
```

- Code 2:

```nemerle
using System.Console;

def data = ["Cats", "Dogs", "Mice", "Elephants"];
data.Iter(x => WriteLine($"item: $x"))
```

- Execution Result:

```nemerle
item: Cats
item: Dogs
item: Mice
item: Elephants
```

***
[Copyright &copy;](Terms of use, legal notice)
