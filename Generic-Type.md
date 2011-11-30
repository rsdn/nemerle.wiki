# Generic Type

-   Category: Defining Types and Functions

-   Description: Define a generic type

-   Code:

```nemerle
 using System; 
 using System.Console; 
 using Snippets; 
 using Nemerle.Utility;

[Record] 
class TrackedValue 
{

    mutable value : Kind; // define private mutable value

    [Accessor] // accessor macro attribute, automatically creates Reads public property for read this field
    [RecordIgnore] 
    mutable reads : int = 0; // define private mutable read counter
    [Accessor] 
	[RecordIgnore] 
	mutable writes : int = 0;

    public Value : Kind
    {
		get
		{
			reads++; 
			value
		}
		set
		{
			writes++; // increment counter on each write
			this.value = value
		}
    }
         
    public override ToString() : string
    {
		Value.ToString()
    }

}

module GenericSample1 
{

    Main() : void
    {
        def a = TrackedValue("Hello");
        def b = TrackedValue(20);
        def c = TrackedValue(30.0);
        WriteLine($"$a $b $c")
    }

} 
```

-   Execution Result:

```
 Hello 20 30 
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
