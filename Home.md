C# Fundamentals Bob Tabor




Data Types And Variables
Integers: 
Float/Double:
String:
Boolean:
Arrray/List:
Dictionary/Map:
Tuple:


Variables:
int age = 25;      # Integer variable / Represents whole number, positive or negative, without any decimal point.
Example: 5, -10, 1000


string name = “Alice”;   # String variable / Represents a sequence of characters enclosed within double or single quotes.
Example: "Hello, world!", 'Python', "12345"

bool IsStudent = true;   # Boolean variable / True or false
Example: True, False

float salary = 2500.50f  # Float variable / Represents number with a decimal point. Float typically stands for single-precision floating-point numbers.
Example: 3.14, -0.005

double height = 5.9; # Double variable / Double stands for double-precision floating-point numbers.
Example: 100.99


int[] numbers = { 1, 2, 3, 4, 5 }; # Array variable / Represents a collection of elements, usually of the same data type, stored in contiguous memory locations
Example: [1, 2, 3, 4, 5], ["apple", "banana", "cherry"]







If Statement 
Specity a block of c# code to be executed if a condition is true
Example:
if (20 > 18) 
{
  Console.WriteLine("20 is greater than 18");
}



Operators, Expressions and Statements
Operators: 
Arithmetic Operators: Perform mathematical calculations like addition (+), subtraction (-), multiplication (*), division (/), and modulus (%)  



Assignment Operators: Assign values to variables. Example: (=),(+=),(-=)



Comparison Operators: Compare two values and return a Boolean result. Example: ==(equality), !=(inequality), >(greater than), < (less than).



Logical Operators: Perform logical operations on Boolean values. Example: && (logical AND), || (logical OR), ! (logical NOT). 



Conditional (Ternary) Operator: A shorthand for an if-else statement. Example: condition ? expression1 : expression2.



Bitwise Operators: Perform operations at the bit level. Example: &, |, ^, ~, <<, >>.


                                               

                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          
 




for Iteration Statement
Basic Syntax:
for (initialization; condition; increment/decrement)
{
    // Code block to be executed
}

‘Initialization’ Initializes the loop control variable
‘condition’ Defines the condition for executing the loop.
‘increment/decrement’ Increases or decreases the loop control variable.

Example using a ‘for’ loop in C# to print numbers from 0 to 4:

using System;

class Program
{
    static void Main(string[] args)
    {
        for (int i = 0; i < 5; i++)
        {
            Console.WriteLine(i);
        }
    }
}






Understanding Arrays

In C#, An Array is data structure thats allows you to store multiple values of the same type under a single variable name. Arrays provide a convenient way to work with collections of data, such as a list of numbers or strings. Here's an explanation of arrays in C#:

Declaration and Initialization: 
int [] numbers



Defining and Calling Methods





While Iteration Statement





Strings



Dates and Times





Classes




Classes and Methods

