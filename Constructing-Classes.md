# Constructing Classes

-   Category: Defining Types

-   Description: Classes are custom types containing data (known as
    ’fields’), methods, and properties ( methods without parameters).
    Classes are reference types and are stored on the Heap. Classes must
    be constructed and instantiated to use. Unlike C\#, no default
    constructor is provided, one must be defined.

-   Code:

```nemerle
 using System; 
 using System.Console; 
 using Nemerle; 
 using Nemerle.Utility;

[Record] 
class Circle 
{

    public radius : double {get;}

    public Area : double
    {
		get
		{
			Math.PI * radius * radius
		}
    }

    public this() {this(1.0)}

    public this(text : string) 
    {
		when (text == null) throw System.ArgumentException("text");

		mutable r;
		def success = double.TryParse(text, out r);
		when (!success) throw System.ArgumentException("text");
		this(r);
    }       
         
    public override ToString() : string
    {
	    $"a circle with radius $radius"
    }

}

def ClassesSupport() 
{

    def c1 = Circle();
    def area1 = c1.Area;

    def c2 = Circle(6.0);
    def area2 = c2.Area;

    def c3 = Circle("3");
    def area3 = c3.Area;

    WriteLine($"a $c1, area1 = $area1");
    WriteLine($"a $c2, area2 = $area2");
    WriteLine($"a $c3, area3 = $area3");
           
}
         

ClassesSupport() 
```

-   Execution Result:

``` 
a a circle with radius 1, area1 = 3,14159265358979 
a a circle with radius 6, area2 = 113,097335529233 
a a circle with radius 3, area3 = 28,2743338823081 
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
