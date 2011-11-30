# Recursive Definitions

-   Category: Defining Types

-   Description: Variants can be defined to give recursive collections
    of types.

-   Link: see [[Mutual definitions with records]] for example of use records as mutual recursive collections

-   Code:

```nemerle
 using System; 
 using System.Console;

// define mutually recursive collections with variants 
variant Connection 
{

    | Airport { Name : string; Connections : list[Connection]; }
    | None
           
    // prints contents of class
    public override ToString() : string
    {
        match (this)
        {
			// if it contains Airport
			| Airport(n, c) => $"Airport: Name = $n; Connections = $c"
			| _             => "no connection"
        }
    }

}

module RecursiveDefinition 
{

    Main() : void
    {
    def lax = Connection.Airport("Los Angeles Intl Airport", [Connection.None()]);
    // using named parameters in contructor
    def dtw = Connection.Airport(name = "Detroit Metro Wayne County", connections = [Connection.None()]);
    def sea = Connection.Airport("Seattle-Tacoma Intl Airport", connections = [dtw, lax]);
    WriteLine(lax);
    WriteLine(dtw);
    WriteLine(sea);
    }
}

```

-   Execution Result:

```nemerle
Airport: Name = Los Angeles Intl Airport; Connections = [no connection]
Airport: Name = Detroit Metro Wayne County; Connections = [no connection]
Airport: Name = Seattle-Tacoma Intl Airport; Connections = [Airport: Name = Detroit Metro Wayne County; Connections = [no connection], Airport: Name = Los Angeles Intl Airport; Connections = [no connection]]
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
