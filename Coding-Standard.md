# Coding Standards: (.NET)

**Naming Conventions:**

**Variable Names:**

* Variable names should be in camelCase, starting with a lowercase letter.
* For multiple-word variables, use camelCase with the first letter of each subsequent word capitalized.

**Example:**
int numberOfStudents;
string myName;
bool isStudent = true;


**Constants Names:**

* Constants should be written in all capital letters with underscores separating words.

**Examples:**
const int MAX_OVERFLOW = 100;
const string TOTAL = "Total";


**Method Names:**
* Method names should be in PascalCase, starting with an uppercase letter.
* For multiple-word method names, use PascalCase with the first letter of each subsequent word capitalized.

**Example:**
public void MyFunction()
{
    Console.WriteLine("Hello from a function");
}


**Namespace and Class Names:**
* Namespace and class names should be in PascalCase, starting with an uppercase letter.
* For multiple word names, use PascalCase with the first letter of each subsequent word capitalized.

**Example:**
namespace MyNamespace
{
    public class MyClass
    {
        public int X { get; set; }
    }
}


**Exception Names:**
* Exception names should be in PascalCase, ending with the suffix "Exception".
**Example:**
public class MyCustomException : Exception
{
    public MyCustomException(string message) : base(message)
    {
    }
}

**Indentation:**
* Use 4 spaces per indentation level.
**Example:**
if (thisIsOneThing &&
....thatIsAnotherThing)
....DoSomething();

These coding standards ensure consistency and readability across .NET projects, making it easier for developers to understand and maintain the codebase.