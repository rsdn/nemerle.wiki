# Enumerations

-   Category: Defining Types

-   Description: Enums are lightweight types, similar to discriminated
    unions. Unlike discriminated unions, each data tag must be given a
    constant value of the same type

-   Code:

```nemerle
 using System; 
 using System.Console;

enum FaceCard 
{

    | Jack  = 11
    | Queen = 12
    | King  = 13
    | Ace   = 1

}

def EnumSample() 
{

    def isAce(card)
    {
        | FaceCard.Ace => true
        | _            => false
    }
             
    WriteLine($"Checking if a Jack is an Ace: $(isAce(FaceCard.Jack))")

}

EnumSample() 
```

-   Execution Result:

``` 
Checking if a Jack is an Ace: False 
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
