# Structs

-   Category: Defining Types

-   Description: Structs are lightweight data structures, stored on the
    Stack. They use value equality comparison.

-   Code:

```nemerle
 using System; 
 using System.Console; 
 using Nemerle.Extensions;

[Record] 
struct StructBox 
{

    public Width : double;
    public Height : double;
    public Depth : double;

}

[Record] 
[StructuralEquality] 
struct StructVector2D 
{

    public DX : double;
    public DY : double;

    public Length : double { get { Math.Sqrt(DX * DX + DY * DY) } }

}

def structSample() 
{

    def b1 = StructBox(2.0, 3.0, 6.0);
    def v1 = StructVector2D(3.0, 4.0);   
    def v2 = StructVector2D(3.0, 4.0);

    WriteLine($"b1.Width = $(b1.Width)"); 
    WriteLine($"v1.Length = $(v1.Length)");
    WriteLine($"v1 = v2?\t$(v1 == v2)");
} 

structSample() 
```

-   Execution Result:

``` 
b1.Width = 2 
v1.Length = 5 
v1 = v2? True 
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
