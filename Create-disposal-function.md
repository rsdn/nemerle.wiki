# Create disposal function

-   Category: Disposal

-   Description: Create disposal function

-   Comment: **For use this example you must include NewObjectMacro.dll reference (from Nemerle program directory)**

-   Code:

```nemerle
 using System; 
 using System.Console; 
 using Nemerle; 
 using Snippets;

def DisposalSample2() 
{

    def disposed()
    {
    WriteLine("disposed")
    }

    def disposable = newobj { IDisposable : { Dispose = disposed } };
         
    using (disposable) 
    WriteLine("inside");

    WriteLine("finished")

}

DisposalSample2() 
```

-   Execution Result:

```
 inside 
 disposed 
 finished 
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
