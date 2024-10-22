Welcome to the CSharp wiki!

`Test `
`using System;`
`namespace HelloWorld`
`{`
  `class Program`
  `{`
    `static void Main(string[] args)`
    `{`
      `Console.WriteLine("Hello World!");    `
    `}`
  `}`
`}`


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

// Arrays
string[] cars = {"Volvo", "BMW", "Ford", "Mazda"};
Console.WriteLine(cars[0]);

// Loop Array 1
string[] cars = {"Volvo", "BMW", "Ford", "Mazda"};
for (int i = 0; i < cars.Length; i++) 
{
  Console.WriteLine(cars[i]);
}

// Loop Array 2
string[] cars = {"Volvo", "BMW", "Ford", "Mazda"};
foreach (string i in cars) 
{
  Console.WriteLine(i);
}

// Sort Array
string[] cars = {"Volvo", "BMW", "Ford", "Mazda"};
Array.Sort(cars);
foreach (string i in cars)
{
  Console.WriteLine(i);
}

// Array (Max, Min, Sum) using Linq
using System;
using System.Linq;
namespace MyApplication
{
  class Program
  {
    static void Main(string[] args)
    {
      int[] myNumbers = {5, 1, 8, 9};
      Console.WriteLine(myNumbers.Max());  // returns the largest value
      Console.WriteLine(myNumbers.Min());  // returns the smallest value
      Console.WriteLine(myNumbers.Sum());  // returns the sum of elements
    }
  }
}

// Multidimension Array
int[,] numbers = { {1, 4, 2}, {3, 6, 8} };
for (int i = 0; i < numbers.GetLength(0); i++) 
{ 
  for (int j = 0; j < numbers.GetLength(1); j++) 
  { 
    Console.WriteLine(numbers[i, j]); 
  } 
}

// Method
static void MyMethod() 
{
  Console.WriteLine("Inside test");
}
static void Main(string[] args)
{
  MyMethod();
  MyMethod();
}

// Method Parameter
static void MyMethod(string fname, int age) 
{
  Console.WriteLine(fname + " is " + age);
}
static void Main(string[] args)
{
  MyMethod("Liam", 5);
  MyMethod("Jenny", 8);
  MyMethod("Anja", 31);
}

// Method Default Parameter
static void MyMethod(string country = "Norway") 
{
  Console.WriteLine(country);
}
static void Main(string[] args)
{
  MyMethod("Sweden");
  MyMethod("India");
  MyMethod();
  MyMethod("USA");
}

// Method Return value
static int MyMethod(int x, int y) 
{
  return x + y;
}
static void Main(string[] args)
{
  int z = MyMethod(5, 3);
  Console.WriteLine(z);
}

// Method Named Argument
static void MyMethod(string child1, string child2, string child3) 
{
  Console.WriteLine("The youngest child is: " + child3);
}

static void Main(string[] args)
{
  MyMethod(child3: "John", child1: "Liam", child2: "Liam");
}
// The youngest child is: John

// Classes
class Car // << class = car
{
  string color = "red"; // << attribute = color, value = red

  static void Main(string[] args)
  {
    Car myObj = new Car(); // << Object = myObj
    Console.WriteLine(myObj.color);
  }
}

// Classes Member
class MyClass                  // The class
{
  // Class members
  string color = "red";        // field
  int maxSpeed = 200;          // field
  public void fullThrottle()   // method
  {
    Console.WriteLine("The car is going as fast as it can!");
  }
}

// Class with Constructor
class Car // Create a Car class
{
  public string model;  // Create a field

  // Create a class constructor for the Car class
  public Car()
  {
    model = "Mustang"; // Set the initial value for model
  }

  static void Main(string[] args)
  {
    Car Ford = new Car();  // Create an object of the Car Class (this will call the constructor)
    Console.WriteLine(Ford.model);  // Print the value of model
  }
}
// Outputs "Mustang"

// Class access modifiers
public | The code is accessible for all classes
private | The code is only accessible within the same class // << without specified will default to private
protected | The code is accessible within the same class, or in a class that is inherited from that class.
internal | The code is only accessible within its own assembly, but not from another assembly.

class Person
{
  private string name; // field

  public string Name   // property
  {
    get { return name; }   // get method
    set { name = value; }  // set method
  }
}

// Inheritance

class Vehicle  // base class (parent) 
{
  public string brand = "Ford";  // Vehicle field
  public void honk()             // Vehicle method 
  {                    
    Console.WriteLine("Tuut, tuut!");
  }
}

class Car : Vehicle  // derived class (child)
{
  public string modelName = "Mustang";  // Car field
}

class Program
{
  static void Main(string[] args)
  {
    // Create a myCar object
    Car myCar = new Car();

    // Call the honk() method (From the Vehicle class) on the myCar object
    myCar.honk();

    // Display the value of the brand field (from the Vehicle class) and the value of the modelName from the Car class
    Console.WriteLine(myCar.brand + " " + myCar.modelName);
  }
}

// Try
try
{
  int[] myNumbers = {1, 2, 3};
  Console.WriteLine(myNumbers[10]);
}
catch (Exception e)
{
  Console.WriteLine("Something went wrong.");
}