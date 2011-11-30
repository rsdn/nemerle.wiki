# Using the Map type

-   Category: Data Types

-   Description: Create a histogram of the occurrences of particular
    unicode characters using a Nemerle.Collections.Map

-   Code:

```nemerle
 using System.Console; 
 using Nemerle.Collections;

    def data = "The big black bird flying over the moon";

    def generate(i, map)
    {
        if (map.Contains(i)) map.Replace(i, i :: map.Get(i)) else map.Add(i, [i])
    }
           
    def map = data.FoldLeft(Map(), generate);
    def histogram = map.Map((x, y) => (x, y.Length));
    foreach ((x, y) in histogram) 
        WriteLine($"Number of '$x' characters = $y");

```

-   Execution Result:

```nemerle 
Number of ’’ characters = 7 
Number of ’T’ characters = 1
Number of ’a’ characters = 1 
Number of ’b’ characters = 3 
Number of ’c’ characters = 1 
Number of ’d’ characters = 1 
Number of ’e’ characters = 3
Number of ’f’ characters = 1 
Number of ’g’ characters = 2 
Number of ’h’ characters = 2 
Number of ’i’ characters = 3 
Number of ’k’ characters = 1
Number of ’l’ characters = 2 
Number of ’m’ characters = 1 
Number of ’n’ characters = 2 
Number of ’o’ characters = 3 
Number of ’r’ characters = 2
Number of ’t’ characters = 1 
Number of ’v’ characters = 1 
Number of ’y’ characters = 1 
```

***
-   Copyright

Samples used from “F\# 3.0 Sample Pack”
(<http://fsharp3sample.codeplex.com/>) at Codeplex OpenSource Community
for non-commercial usage. All copyrights and authorship on materials
this publication based on, is belongs to Microsoft corp. Copyright
&copy; 2006-2011 Microsoft Corporation, . All rights reserved. Copyright
and autorship for materials in Nemerle language belongs to Nemerle
Project Team. Copyright &copy; 2008-2011 Nemerle Project Team. All
rights reserved.
