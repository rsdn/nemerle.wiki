== Upcast and downcast ==

* Category: Defining Types and Functions
* Description: Use upcast and downcast
* Code:
```nemerle
using System;
using System.Console;

def UpcastDownCastSample1()
{
    def a = 10;
    def upcastFunction(x) { x : object }
    def downcastFunction(x) {x :> int }
    def objValue = upcastFunction(a);
    WriteLine($"name = $objValue");
    WriteLine($"int = $(downcastFunction(objValue))")
}

UpcastDownCastSample1()
```
* Execution Result:
```nemerle
name = 10
int = 10
```