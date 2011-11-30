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
[Copyright &copy;](Terms of use, legal notice)