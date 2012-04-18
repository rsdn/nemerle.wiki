# Use quotation

- Category: Quotation
- Description: Basic quotation sample
- Code (in separate macro library):

```nemerle
using System.Console;

macro test()
{
  def expr  = <[ 1 ]>;
  def expr2 = <[ func(3, 2 * 5) ]>;
  def expr3 = <[ f ]>;
  WriteLine($"expr type is $(expr.GetType())");
  WriteLine($"expr2 type is $(expr2.GetType())");
  WriteLine($"expr3 type is $(expr3.GetType())");
  <[]>
}
```

- Code (you must use macro above as reference):

```nemerle
test()
```

- Execution Result (in compilation window):

```
expr type is Nemerle.Compiler.Parsetree.PExpr+Literal
expr2 type is Nemerle.Compiler.Parsetree.PExpr+Call
expr3 type is Nemerle.Compiler.Parsetree.PExpr+Ref
```

***
[Copyright &copy;](Terms of use, legal notice)
