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
    def disposed() { WriteLine("disposed") }
    def disposable = newobj { IDisposable : { Dispose = disposed } };
         
    using (disposable) 
      WriteLine("inside");

    WriteLine("finished");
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
[Copyright &copy;](Terms of use, legal notice)
[купить копии ролекс](http://chasiki.beeplog.de/) [копии часов москва](http://www.rb.ru/blog/chasiki/showentry=1853354) [дешевые копии часов](http://chasiki.posterous.com/rolex)