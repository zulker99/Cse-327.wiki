# Documenting code using XML
* [Official .Net Documentation](https://learn.microsoft.com/en-us/dotnet/)
* [Official Documentation Tool Guideline](https://learn.microsoft.com/en-us/dotnet/standard/data/xml/)

# Overview
The .NET XML documentation feature provides a structured way to document code elements such as classes, methods, properties, parameters, and return values within .NET applications. Inspired by the documentation frameworks of other languages like Java, .NET XML documentation enhances code readability, aids in automatic documentation generation, and facilitates code understanding for developers.

# .NET Test Fixture
In .NET unit testing, a test fixture encapsulates the preparation required to execute one or more tests, along with any necessary cleanup actions. Test fixtures ensure that tests are executed in a controlled environment and help maintain the integrity and repeatability of test results. Common tasks performed within a test fixture include setting up test data, initializing resources, and performing cleanup after tests are executed.

    private readonly Database _database;
    private readonly string _testDatabaseName;

    public DatabaseTestFixture()
    {
        _testDatabaseName = CreateTemporaryDatabase();
        _database = new Database(_testDatabaseName);
    }

    private string CreateTemporaryDatabase() => "TestDatabase_" + Guid.NewGuid();

    public void Dispose() => DeleteTemporaryDatabase(_testDatabaseName);

    private void DeleteTemporaryDatabase(string dbName) { /* Logic to delete temp DB */ }

    public Database DatabaseInstance => _database;

# Test suite
In the context of .NET and xUnit, while the term "test suite" isn't explicitly used, you can create a logical grouping of tests by organizing them within a single test class. This class can be considered as representing a suite of related tests.

    [Fact]
    public void TestAddition()
    {
        // Test addition functionality
        Assert.Equal(5, MathOperations.Add(2, 3));
    }

    [Fact]
    public void TestSubtraction()
    {
        // Test subtraction functionality
        Assert.Equal(2, MathOperations.Subtract(5, 3));
    }

    [Fact]
    public void TestMultiplication()
    {
        // Test multiplication functionality
        Assert.Equal(15, MathOperations.Multiply(5, 3));
    }

    [Fact]
    public void TestDivision()
    {
        // Test division functionality
        Assert.Equal(2, MathOperations.Divide(6, 3));
    }

# Test runner

In .NET, test runners orchestrate the execution of tests and provide feedback on the test results. One popular test runner for .NET is the xUnit.net test runner. Below is a basic example of how you can use the xUnit.net test runner to execute tests, including the use of a test suite:
/ Constructor with ITestOutputHelper parameter to enable logging
    public MathOperationsTestSuite(ITestOutputHelper output)
    {
        Output = output;
    }

    // Property to store the output helper
    public ITestOutputHelper Output { get; }

    [Fact]
    public void TestAddition()
    {
        // Test addition functionality
        Assert.Equal(5, MathOperations.Add(2, 3));
    }

    [Fact]
    public void TestSubtraction()
    {
        // Test subtraction functionality
        Assert.Equal(2, MathOperations.Subtract(5, 3));
    }

    [Fact]
    public void TestMultiplication()
    {
        // Test multiplication functionality
        Assert.Equal(15, MathOperations.Multiply(5, 3));
    }

    [Fact]
    public void TestDivision()
    {
        // Test division functionality
        Assert.Equal(2, MathOperations.Divide(6, 3));
    }

# Usage
Here's how you can use a test suite in .NET:

Group Related Tests:
Organize related test methods within a single test class. These methods should test different aspects or functionalities of the same component or module.

Class-Level Setup and Teardown:
If multiple test methods within the same test class require similar setup or cleanup logic, you can implement class-level setup and teardown methods using [ClassInitialize] and [ClassCleanup] (if using MSTest) or constructor and IDisposable interface (if using xUnit or NUnit).

Execution of Test Suite:
Test runners such as Visual Studio's Test Explorer or the dotnet test command can execute all tests within a test project or assembly. These runners will execute all test classes and methods within them.

Reporting and Analysis:
After executing the test suite, you can review the test results to identify any failed tests or unexpected behavior. Test runners typically provide detailed reports on test outcomes, including passed, failed, and skipped tests.

[Test]
    public void Test_Addition()
    {
        Assert.AreEqual(5, MathOperations.Add(2, 3));
    }

    [Test]
    public void Test_Subtraction()
    {
        Assert.AreEqual(2, MathOperations.Subtract(5, 3));
    }

    [Test]
    public void Test_Multiplication()
    {
        Assert.AreEqual(15, MathOperations.Multiply(5, 3));
    }

    [Test]
    public void Test_Division()
    {
        Assert.AreEqual(2, MathOperations.Divide(6, 3));
    }
}