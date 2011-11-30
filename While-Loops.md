# While Loops

-   Category: For and While Loops

-   Description: A simple ’while’ loops that busy-waits until the given
    time-span has passed

-   Code:

```nemerle

 using System; 
 using System.Console; 
 using System.Diagnostics;

	def SampleWhileLoop2() 
	{

		def timer = Stopwatch();
		def duration = 8;
		mutable count = 0;
		WriteLine("Waiting...");
		timer.Start();
		// Here's the loop
		while (timer.ElapsedMilliseconds < duration)
		{
			Write(".");
			count++;
		}
		timer.Stop();
		// OK, we're done...
		def span = timer.ElapsedMilliseconds;
		WriteLine($"\nAttempted to busy-wait 8ms, actually waited '$span'");
		WriteLine($"Cycle counts for this time '$count' times.");
		}
         

SampleWhileLoop2() 
```

-   Execution Result:

``` 
Waiting...
.........................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................
Attempted to busy-wait 8ms, actually waited 8 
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
