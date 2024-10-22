Welcome to the CSharp wiki!

// Comments
// This is a comment
/* This is a comment */

// Syntax
using System;
namespace HelloWorld
{
  class Program
  {
    static void Main(string[] args)
    {
      Console.WriteLine("Hello World!");    
    }
  }
}

// Const
const int myNum = 15;

// Data Type
int | 4 bytes | Stores whole numbers from -2,147,483,648 to 2,147,483,647
long | 8 bytes | Stores whole numbers from -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807
float | 4 bytes | Stores fractional numbers. Sufficient for storing 6 to 7 decimal digits
double | 8 bytes | Stores fractional numbers. Sufficient for storing 15 decimal digits
bool | 1 bit | Stores true or false values
char | 2 bytes | Stores a single character/letter, surrounded by single quotes
string | 2 bytes per character | Stores a sequence of characters, surrounded by double quotes

// Cast
int myInt = 9; // Method 1
double myDouble = myInt;       // Automatic casting: int to double

int myInt = 10; // Method 2
double myDouble = 5.25;
bool myBool = true;
Console.WriteLine(Convert.ToString(myInt));    // convert int to string
Console.WriteLine(Convert.ToDouble(myInt));    // convert int to double
Console.WriteLine(Convert.ToInt32(myDouble));  // convert double to int
Console.WriteLine(Convert.ToString(myBool));   // convert bool to string

// Input
Console.WriteLine("Enter username:");
string userName = Console.ReadLine();
Console.WriteLine("Username is: " + userName);

// Operator
+ - * / % ++ --

// Assignment
+= -= *= /= |= ^= >>= <<=

// Comparison
> < >= <= != ==

// Logical
&& || !

// Math
.Max (x,y) .Min(x.y) .Sqrt(x) .Abs(x) .Round(x)
example: int a = Math.Max (1,2)

// String
string firstName = "John "; // Concatenation method 1
string lastName = "Doe";
string name = firstName + lastName;

string firstName = "John "; // Concatenation method 2
string lastName = "Doe";
string name = string.Concat(firstName, lastName);

string firstName = "John"; // Interpolation
string lastName = "Doe";
string name = $"My full name is: {firstName} {lastName}";
Console.WriteLine(name);

string myString = "Hello"; // String Access
Console.WriteLine(myString[0]);  // Outputs "H"

// Special Character
\' \" \\ \n \t \b
Sample: string txt = "We are the so-called \"Vikings\" from the north.";

// If Else
if (time < 10) 
{
  Console.WriteLine("Good morning.");
} 
else if (time < 20) 
{
  Console.WriteLine("Good day.");
} 
else 
{
  Console.WriteLine("Good evening.");
}

// short hand if Else
int time = 20;
string result = (time < 18) ? "Good day." : "Good evening.";
Console.WriteLine(result);

// switch
switch (x) 
{
  case 1:
    Console.WriteLine("One");
    break;
  case 2:
    Console.WriteLine("Two");
    break;
  default:
    Console.WriteLine("Else");
    break;
}

// While
int i = 0;
while (i < 5) 
{
  Console.WriteLine(i);
  i++;
}
int i = 0;
do 
{
  Console.WriteLine(i);
  i++;
}
while (i < 5);

// For
for (int i = 0; i < 5; i++) 
{
  Console.WriteLine(i);
}
// ForEach
string[] cars = {"Volvo", "BMW", "Ford", "Mazda"};
foreach (string i in cars) 
{
  Console.WriteLine(i);
}

// Break / Continue
for (int i = 0; i < 10; i++) 
{
  if (i == 4) 
  {
    break;
  }
  Console.WriteLine(i);
}
int i = 0;
while (i < 10) 
{
  if (i == 4) 
  {
    i++;
    continue;
  }
  Console.WriteLine(i);
  i++;
}
