== Mutual Definitions ==

* Category: Defining Types
* Description: Variants can be defined simultaneously to give mutually recursive collections of types.
* Code:
```nemerle
using System;
using System.Console;

// define mutually recursive collections with variants
namespace test1
{
  
variant Connection
{
    | Airport {name : string; connections : list[Connection];}
    | None
    
    // prints contents of class
    public override ToString() : string
    {
      match (this)
      {
        // if it contains Airport
        | Airport(n, c) => $"Airport: name = $n; connections = $c"
        | _             => "no connection"
      }
    }
}   

module MutualDefinition
{
  Main() : void
  {
    def lax = Connection.Airport("Los Angeles Intl Airport", [Connection.None()]);
    // using named parameters in contructor
    def dtw = Connection.Airport(name = "Detroit Metro Wayne County", connections = [Connection.None()]);
    def sea = Connection.Airport("Seattle-Tacoma Intl Airport", connections = [dtw, lax]);
    WriteLine($"$lax");
    WriteLine($"$dtw");
    WriteLine($"$sea")   
  }
  
 }
}
```
* Execution Result:
```nemerle
Airport: name = Los Angeles Intl Airport; connections = [no connection]
Airport: name = Detroit Metro Wayne County; connections = [no connection]
Airport: name = Seattle-Tacoma Intl Airport; connections = [Airport: name = Detroit Metro Wayne County; connections = [no connection], Airport: name = Los Angeles Intl Airport; connections = [no connection]]
```