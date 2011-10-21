== Floating Point Arithmetic ==

Category: Arithmetic
Description: This sample shows some basic floating point arithmetic
Code:

using System;
using System.Console;

SampleArithmetic2()
{
    def x = 20.0 + 35.0 - 4.0 
    def y = x * 3.0 + 1.0 
    def r1 = x / 2.5
    WriteLine($"x = $x, y = $y, r1 = $r1")
}
  

Execution Result:

x = 51, y = 154, r1 = 20.4