# typeof operator

-   Category: Data Types

-   Description: Demostrate how to use typeof operator.

-   Code:

```nemerle
 using System; 
 using System.Console;

	def SampleTypeOf() 
	{

		def intType = typeof(int);
		WriteLine($"$(intType.Name) can be retrieved by using typeof")

	}

SampleTypeOf() 
```

-   Execution Result:

```nemerle
 Int32 can be retrieved by using typeof 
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
