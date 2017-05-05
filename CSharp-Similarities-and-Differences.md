This document lists some basic differences between Nemerle and C# in a terse
form. If you know Java or C++ it should still be fairly helpful.

<H2> Changes In Expressions </H2>

<table cellspacing="15">
 <tr>
  <th>C#</th>
  <th>Nemerle</th>
  <th>Remarks</th>
 </tr>

 
<tr><td>
<pre lang="csharp">
const int x = 3;
const string y = "foo";
readonly Object obj = getObject();
</pre>
</td><td>
<pre lang="nemerle">
def x : int = 3;
def y : string = "foo";
def obj : Object = getObject();
</pre>
</td><td>
Variables defined with <code>def</code> cannot be changed once defined. This is similar to <code>readonly</code> or <code>const</code> in C# or <code>final</code> in Java. Most variables in Nemerle aren't explicitly typed like this.
</td>
</tr>

<tr><td>
<pre lang="csharp">
int x = 3;
string y = "foo";
Object obj = getObject();
</pre>
</td><td>
<pre lang="nemerle">
mutable x : int = 3;
mutable y : string = "foo";
mutable obj : Object = getObject();
</pre>
</td><td>
Variables defined with <code>mutable</code> can be changed once defined. Most variables in Nemerle aren't explicitly typed like this.
</td>
</tr>


<tr><td>
<pre lang="csharp">
var x = 3; //Will compile.
var y; y = "foo";//Won't compile.
</pre>
</td><td>
<pre lang="nemerle">
def x = 3;//Will compile!
mutable y; y = "foo";//Will compile!
</pre>
</td><td>
Nemerle's type inference is lightyears ahead of C#'s. If there is clear evidence of a variable's type, there's a 99% chance Nemerle will infer it.
</td>
</tr>


<tr><td>
<pre lang="csharp">
int a = b = c;
</pre>
</td><td>
<pre lang="nemerle">
def a = c;
def b = c;
</pre>
</td><td>The type of the assignment operator is void.
</td>
</tr>


<tr><td>
<pre lang="csharp">
value = cond ? var1 : var2;
</pre>
</td><td>
<pre lang="nemerle">
value = if(cond) var1 else var2
</pre>
</td><td>No ternary operator is needed as everything is an expression in Nemerle. The 'else' branch is mandatory here! (Don't panic! if-without-else has its own keyword.)
</td>
</tr>


<tr><td>
<pre lang="csharp">
Class myClass = new Class(parms);
</pre>
</td><td>
<pre lang="nemerle">
def myClass = Class(parms);
</pre>
</td><td> Nemerle doesn't require <code>new</code> when calling a constructor.
</td>
</tr>


<tr><td>
<pre lang="csharp">
Book[] books = new Book[size];
</pre>
</td><td>
<pre lang="nemerle">
def books = array(size) : array[Book];
</pre>
</td>
<td>Often the array type can be inferred and this is simplified; as in the next example.</td>
</tr>


<tr><td>
<pre lang="csharp">
Book[] books = new Book[size];
books[0] = new Book();
</pre>
</td><td>
<pre lang="nemerle">
def books = array(size);
books[0] = Book();
</pre>
</td><td> When the type can be inferred from context or later use (which is most of the time), you can drop the type declaration</td>
</tr>


<tr><td>
<pre lang="csharp">
int[] numbers = {1, 2, 3};
</pre>
</td><td>
<pre lang="nemerle">
def numbers = array[1, 2, 3];
</pre>
</td><td> Initializing an array. Without the <code>array</code> keyword this would create a list.
</td>
</tr>


<tr><td>
<pre lang="csharp">
int[,] numbers = new int[2,3];
</pre>
</td><td>
<pre lang="nemerle">
def numbers = array(2,3) : array.[2][int];
</pre>
</td><td> Multidimensional array constructor. The type can usually be inferred from use and not declared.
</td>
</tr>


<tr><td>
<pre lang="csharp">
int[,] numbers = { {1,2,3}, {1,4,9} };
</pre>
</td><td>
<pre lang="nemerle">
def numbers = [ [1,2,3], [1,4,9] ];
</pre>
</td><td> Multidimensional array initialization.
</td>
</tr>


<tr><td>
<pre lang="csharp">
new {Prop1 = 1; Prop2 = "string"}
</pre>
</td><td>
<pre lang="nemerle">
using Nemerle.Extensions;
new (Prop1 = 1, Prop2 = "string")
</pre>
</td><td> [[Nemerle anonymous types | Nemerle's anonymous types]] are a bit more flexible (e. g. can be generic or returned from a method). They must be imported from Nemerle.Extensions however.
</td>
</tr>


<tr><td>
<pre lang="csharp">
new Class {
  Property1 = 1; 
  Property2 = "string"
}
</pre>
</td><td>
<pre lang="nemerle">
Class() &lt;- {
  Property1 = 1; 
  Property2 = "string"
}
</pre>
</td><td> The [[Nemerle Object Modifier]] macro is more powerful.
</td>
</tr>


<tr><td>
<pre lang="csharp">
if(cond) 
  answer = 42;
...
</pre>
</td><td>
<pre lang="nemerle">
when(cond) 
  answer = 42;
...
</pre>
</td><td> <code>if</code> without <code>else</code> is called <code>when</code>. Nemerle requires <code>if</code> statements to be paired with <code>else</code> for clarity.
</td>
</tr>


<tr><td>
<pre lang="csharp">
if(!cond) 
  answer = 42;
...
</pre>
</td><td>
<pre lang="nemerle">
unless(cond) 
  answer = 42;
...
</pre>
</td><td> In Nemerle, <code>if(!cond)</code> can use the clearer <code>unless(cond)</code> syntax. Of course, <code>when(!cond)</code> can also always be used.
</td>
</tr>


<tr><td>
<pre lang="csharp">
if (cond) 
  return foo;
do_something ();
return bar;
</pre>
</td><td>
<pre lang="nemerle">
match(cond){ 
| true => foo
| _ => {doSomething(); foo}
}
</pre>
</td><td> [[Pattern Matching | Grok Variants and matching]] provides a clearer way of delegating control flow.
</td>
</tr>


<tr><td>
<pre lang="csharp">
if (cond) 
  return foo;
do_something ();
return bar;
</pre>
</td><td>
<pre lang="nemerle">
using Nemerle.Imperative;
when(cond) 
  return foo
do_something ();
return bar;
</pre>
</td><td> Alternately the Imperative namespace may be imported. This is <a href="http://en.wikipedia.org/wiki/Goto#Criticism_and_decline">discouraged</a> <a href="http://xkcd.com/292/">however</a>.
</td>
</tr>


<tr><td>
<pre lang="csharp">
try {...} 
catch (FooException e) { ... }
catch (BarException e) { ... }
</pre>
</td><td>
<pre lang="nemerle">
try {...} 
catch {
  | e is FooException => ...
  | e is BarException => ...
}
</pre>
</td><td> Nemerle's somewhat different <code>try ... catch</code> syntax is consistent with its pattern matching syntax.
</td>
</tr>


<tr><td>
<pre lang="csharp">
(type) expr
</pre>
</td><td>
<pre lang="nemerle">
expr :> type
</pre>
</td><td> Runtime type cast, allows for downcasts and upcasts.
</td>
</tr>

<tr><td>
<pre lang="csharp">
(type) expr
</pre>
</td><td>
<pre lang="nemerle">
expr : type
</pre>
</td><td> Static cast, only upcasts are allowed.
</td>
</tr>


<tr><td>
<pre lang="csharp">
using System;
using SWF = System.Windows.Forms;
using System.Xml;
...
Console.WriteLine ("foo");
SWF.Form x = new SWF.Form();
XmlDocument doc = new XmlDocument();
</pre>
</td><td>
<pre lang="nemerle">
using System;
using System.Console;
using SWF = System.Windows.Forms;
...
WriteLine("foo");
def x = SWF.Form();
def doc = Xml.XmlDocument();
</pre>
</td><td>
In Nemerle, you can apply the <code>using</code> directive to classes as well as namespaces. Opened namespaces allow you to drop the prefix of other namespaces, like <code>System</code> in <code>System.Xml</code>. [[More info | Grok-Namespaces#Making-long-names-short]].
</td>
</tr>


<tr><td>
<pre lang="csharp">
using System.Windows.Forms;

Button button = control as Button;

if (button != null) 
  ...
else 
  ...
</pre>
</td><td>
<pre lang="nemerle">
match (control) {
  | button is Button => ...
  | listv is ListView => ...
  | _ => ...//something else
}
</pre>
</td><td>
<code>as</code> can be simulated with <code>match</code>. It is a bit more to type up in simple cases, but in general Nemerle's construct is more powerful.
</td>
</tr>


<tr><td>
<pre lang="csharp">
int y = x++;
++x;
</pre>
</td><td>
<pre lang="nemerle">
def y = x;
x++;
++x;
</pre>
</td><td> The ++ and -- operators return void, just like assignment. So, both prefix and postfix versions are equivalent.
</td>
</tr>
</table>

<H2> Changes In Type Definitions </H2>

<table cellspacing="15">
 <tr>
  <th>C#</th>
  <th>Nemerle</th>
  <th>Remarks</th>
 </tr>
 
<tr><td>
<pre lang="csharp">
static int foo (int x, string y) 
{ ... }
</pre>
</td><td>
<pre lang="nemerle">
static foo (x : int, y : string) : int 
{ ... }
</pre>
</td><td> Types are written after variable names.
</td>
</tr>


<tr><td>
<pre lang="csharp">
class Foo {
  public Foo (int x) 
  { ... }
}
</pre>
</td><td>
<pre lang="nemerle">
class Foo {
  public this (x : int) 
  { ... }
}
</pre>
</td><td> The constructor's name is always <code>this</code>.
</td>
</tr>


<tr><td>
<pre lang="csharp">
class Foo {
  ~Foo () 
  { ... }
}
</pre>
</td><td>
<pre lang="nemerle">
class Foo {
  protected override Finalize () : void
  { ... }
}
</pre>
</td><td>There is no special syntax for the destructor, you just override the <code>Finalize</code> method.
</td>
</tr>


<tr><td>
<pre lang="csharp">
class Foo : Bar {
  public Foo (int x) : base (x) 
  { ... }
}
</pre>
</td><td>
<pre lang="nemerle">
class Foo : Bar {
  public this (x : int) { 
    base (x); 
    ... 
  }
}
</pre>
</td><td> The base constructor is called in the constructor's function body. 
</td>
</tr>


<tr><td>
<pre lang="csharp">
class Foo {
  int x;
}
</pre>
</td><td>
<pre lang="nemerle">
class Foo {
  mutable x : int;
}
</pre>
</td><td> Fields which will be changed outside of the constructor need to be marked as <code>mutable</code>.
</td>
</tr>

<tr><td>
<pre lang="csharp">
class Foo {
  readonly int x;
  const int y = 10;
}
</pre>
</td><td>
<pre lang="nemerle">
class Foo {
  x : int;
  y : int = 10;
}
</pre>
</td><td>Read-only/const are used by default.
</td>
</tr>


<tr><td>
<pre lang="csharp">
class Foo {
  static int x = 1;
}
</pre>
</td><td>
<pre lang="nemerle">
class Foo {
  static mutable x : int = 1;
}
</pre>
</td><td>Static variable.
</td></tr>


<tr><td>
<pre lang="csharp">
class Foo { 
  static readonly int x; 
  static int method() { ... } 
}
</pre>
</td>
<td>
<pre lang="nemerle">
module Foo { 
  x : int; 
  method() : int { ... } 
}
</pre>
</td>
<td>A module is a class in which all members are static.</td>
</tr>

<tr><td>
<pre lang="csharp">
using System.Runtime.CompilerServices.CSharp;

class C {
  public object this [int i] 
  { ... }

  [IndexerName("MyItem")]
  public int this [string name] 
  { ... }
}
</pre>
</td><td>
<pre lang="nemerle">
class C {
  public Item [i : int] : object 
  { ... }

  public MyItem [name : string] : int 
  { ... }
}
</pre>
</td><td> Indexers.
</td>
</tr>

</table>
<table cellspacing="15">
 <tr>
  <th>C#</th>
  <th>Nemerle</th>
 </tr>
<tr>
<td colspan="2"> When two interfaces use the same method to perform different functions, different names can be given to each method.
</td>
</tr>
<tr><td>
<pre lang="csharp">
interface SpeaksEnglish{
    void Speak();
}

interface SpeaksGerman{
    void Speak();
}

class GermanTransfer : SpeaksEnglish, SpeaksGerman{
    public void SpeaksEnglish.Speak() {}
    public void SpeaksGerman.Speak() {}
}
</pre>
</td><td>
<pre lang="nemerle">
interface SpeaksEnglish{
    Speak() : void;
}

interface SpeaksGerman{
    Speak() : void;
}

class GermanTransfer : SpeaksEnglish, SpeaksGerman{
    public Speak() : void implements SpeaksEnglish.Speak{}
    public Sprechen() : void implements SpeaksGerman.Speak{}
}
</pre>
</td></tr>
</table>
<H2> Generics </H2>

<table cellspacing="15">
 <tr>
  <th>C#</th>
  <th>Nemerle</th>
  <th>Remarks</th>
 </tr>
 
<tr><td>
<pre lang="csharp">
class A <T> { T x; }
</pre>
</td><td>
<pre lang="nemerle">
class A [T] { x : T; }
</pre>
</td><td> Type parameters are written in square brackets [...].
</td>
</tr>
 
<tr><td>
<pre lang="csharp">
typeof(A<,>);
</pre>
</td><td>
<pre lang="nemerle">
typeof(A[_,_]);
</pre>
</td><td>typeof expression
</td>
</tr>

</table>

<H2> New Stuff </H2>

Nemerle contains many constructs which are not present in C#. Unfortunately, most of them don't really fit into a side-by-side comparison format:

* [[Tuples | Grok Various Data Structures]] -- a nameless, heterogeneous data structure.
* [[Lists | Grok Various Data Structures]] -- a special syntax for lists and list processing.
* [[The Void Literal | Grok The Rest]] -- a useful construct for recursive functions.
* [[Local functions | Grok Base Structure Of Programs#Local-Functions]] -- defining functions within other functions.
* [[Functional Values | Grok Functionals]] -- passing functions as arguments and returning them from other functions.
* [[Anonymous Functions | Grok Functionals]] -- defining functions which don't need names.
* [[Variants and Pattern Matching | Grok Variants and matching]] -- an alternative, and very useful, control flow construct.
* [[Macros]] -- writing code that writes code.

<H2> Other Minor Differences </H2>

<H3> Ambiguity Isn't Tolerated </H3>

```nemerle
namespace YourAttributes{
    class Serializable : System.Attribute { }
}
namespace MyAttributes{
    using YourAttributes;
    class Serializable : System.Attribute { }

    [Serializable] class SomeClass { }
}
```

C# compilers will choose MyAttributes.Serializable or, if its definition is commented out, YourAttributes.Serializable. Nemerle will raise an error telling you to be more specific about which attribute you want to use.


<H3> Exclusion of Overridden Methods </H3>

```nemerle
 class BaseClass
 {
   public virtual AddItem (val : string) :  void { }
 }
	
 class TestClass : BaseClass
 {
   public AddItem (val : object) :  void { }
   public override AddItem (val : string) :  void { }
 }
 ...
   TestClass().AddItem ("a");  // C# will choose TestClass.AddItem (object)
                               // Nemerle will choose TestClass.AddItem (string)
```

This behaviour comes from section 7.6.5.1 of the C# specification, which states "...methods in a base class are not candidates [for overload resolution] if any method in a derived class is applicable (§7.6.5.1)." Unfortunately, this rule is patently absurd in situations like the above. The Nemerle compiler always chooses the method whose signature best matches the given arguments.
