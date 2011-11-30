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
[Copyright &copy;](Terms of use, legal notice)