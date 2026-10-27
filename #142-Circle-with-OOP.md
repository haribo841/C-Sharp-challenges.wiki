# 142 Circle with OOP

Your task is to create a Circle constructor that creates a circle with a radius provided by an argument. The circles constructed must have two getters GetArea() (PI*r^2) and GetPerimeter() (2*PI*r) which give both respective areas and perimeter (circumference).

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/142%20Circle%20with%20OOP.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/142%20Test%20.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program142`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public class Program142
{
    class Rectangle
    {
        public double SideA;
        public double SideB;
        public Rectangle(double sideA, double sideB)
        {
            SideA = sideA;
            SideB = sideB;
        }
        public double GetArea()
        {
            return SideA * SideB;
        }
        public double GetPerimeter()
        {
            return (SideA + SideB) * 2;
        }
    }
    public class Circle
    {
        private readonly double radius;
        public Circle(double radius)
        {
            this.radius = radius;
        }
        public double GetArea()
        {
            return Math.PI * Math.Pow(radius, 2);
        }
        public double GetPerimeter()
        {
            return 2 * Math.PI * radius;
        }
    }
    //unquote and use run to test these cases
    //public class Program{
    //  public static void Main(int[] args){
    //    var q = new Circle(4.44);
    //    Console.WriteLine(q.GetArea());
    //    Console.WriteLine(q.GetPerimeter());
    //  }
    //}
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Test142"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase( 20, 1256.63706, 125.66371)]
[TestCase(2, 12.56637, 12.56637)]
[TestCase(4.4, 60.82123, 27.64602)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
