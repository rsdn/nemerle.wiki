# For Loops

-   Category: For and While Loops

-   Description: Some simple nested ’for’ loops

-   Code:

```nemerle
 using System; 
 using System.Console; 
 using Nemerle;

def SampleForLoop3() 
{

    foreach (i in [0 .. 9])
    {
        foreach (j in [0 .. i - 1])
            Write(" ");
        foreach (j in [i .. 9])
            Write(j);
        WriteLine(" ")
    }    

}

SampleForLoop3() 
```

-   Execution Result:

``` 
0123456789 
 123456789 
  23456789 
   3456789 
    456789 
     56789 
      6789 
       789 
        89 
         9 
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
