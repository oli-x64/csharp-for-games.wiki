## Why do I need to use code?

Computers fundamentally only understand 0s and 1s. Obviously, if humans had to program computers in this manner, nobody would use computers. To make it easier for us, **programming languages** exist that translate human-readable code into a set of instructions that computers are able to interpret. We use code instead of a completely human language like English because, ideally, code has no ambiguity, and the computer will always interpret code the same way every time it runs. This allows us to compile code into **programs**, which can be deployed to any computer capable of interpreting the code, and they will run the same way on all these computers.

## So why C#?

You can make games in basically any programming language, but this guide focuses on C# because it’s used in Unity, alongside some other engines. The actual reasons behind why Unity chose C# as its human-facing language are a bit complicated and not necessary to know, other than it’s a very capable and versatile language and you can deploy the same Unity C# program to multiple platforms (PC, console, mobile, etc.), which reduces the workload for developers.

## Program Structure

Now that you know what a program is, it’s useful to know how C# programs are structured. To keep them organised, they are arranged in a hierarchical manner:
<p align="center">
  <img width="80%" height="80%" alt="assembly" src="https://github.com/user-attachments/assets/d7604b37-265d-4dfe-8058-64738b51c253"/>
</p>

As shown here, the overarching program consists of an **assembly**. The assembly is what your computer loads when it wants to run the program. If you’ve used Unity before, you may have noticed this terminology, as the C# side of your project is called Assembly-CSharp in the editor. As it sounds, this just contains all the C# in the project.

Inside the assembly, we can then have any number of **classes**. Classes are like smaller containers that are used to organise pieces of code. Typically, a class contains all the things relevant to a specific functionality, and they exist so we don’t have to put all of our code in one file.

**Members**, then, are sub-elements of classes. If you want your class to do something, you need to add members to it. Members come in two main forms:
- **Fields** - These are used to store data. For example, if we made a class that represented our character’s functionality, we could define a field that stores its position.
- **Methods** - These are used to run code. For example, in the same character class, we might have a method that operates on the position field (e.g. adding velocity). Methods are also able to **return** a value when they finish running, which is useful if you want to perform a calculation and return a result. The benefit of putting code in methods is that, instead of duplicating the code wherever we want the same thing to happen, we can just write the code in a method and then **call** it, which remotely executes all the code inside. One more essential thing is that methods can have **parameters**. Parameters also have a type, and methods can have none or as many as you need. They are used to give data to a method if the method cannot access the data you need.

In general, these two both go hand in hand and you’re unlikely to have a class with no fields or no methods. They have a bit of symbiotic relationship, where fields don’t do anything without methods to operate on them, and methods need fields to have the data to do things.

## Type System
C# is what is known as a **statically typed** language. What this means is that every **member** must have a **type** associated with it, and the type cannot ever change (hence statically) after the code is compiled into an assembly. 

The fact types cannot change lets the program guarantee that a member will always represent the same type. It is therefore useful to think about types as the ‘shape’ of a member: if you had a field with an ‘integer’ shaped hole, you wouldn’t be able to put anything but integers in that hole, because they wouldn’t fit.

The implications of this are that for **fields**, they always represent the same type, and for **methods**, their type indicates the value they **return** after running. You are able to assign values to fields based on their type, and it can be any value as long as the types match. In the integer example from earlier, if I had an integer field, I could assign to it ‘1’ or ‘12345’, but I could never assign ‘0.2’, and the program would throw an error in the editor if I tried to do this. Let’s look at a full example of a class to visualise what everything is doing:

```csharp
// The class keyword is used to declare a new class named ExampleClass.
class ExampleClass
// These braces indicate a context. Everything inside these braces belongs to the class.
{
    // The int keyword is shorthand for the integer type. This declares a field named ExampleField, with associated type int.
    int ExampleField;

    // Declares a method named ExampleCalculation, which takes two parameters of type int (x and y).
    // Writing int before ExampleCalculation tells the program that this method returns an int when it finishes running.
    int ExampleCalculation(int x, int y)
    // These braces are another context. Everything inside these belongs to this method.
    {
        // The method adds x and y together, then returns the result.
        return x + y;
    }

    // Void is a special type that can only be used for methods. If a method's type is void, it doesn't return anything, and we don't need the return keyword.
    void ExampleMethod()
    {
        // Assigns the result of ExampleCalculation to ExampleField.
        ExampleField = ExampleCalculation(1, 2);
    }
}
```

In this example, we **declare** a small class using the `class` keyword. **Keywords** are words that make up the programming language, and C# interprets `class` to mean 'everything inside the following braces is part of a class'. Inside our class, we declare one field by writing the type we want followed by its name, and we also declare two methods which return `int` and `void` respectively.

Code that does things must always be written inside a method. It is important to note that for the code inside the method to run, the method must be called, so right now if we ran this program nothing would happen. However, if we called `ExampleMethod` by running the code `ExampleMethod();`, where the brackets indicate a method call, then the code inside it would execute and it would set `ExampleField`'s value to the result of `ExampleCalculation`. We pass 1 and 2 as parameters, which it then adds together, meaning `ExampleField` should have a value of 3.

## Index
- **Programming language**: A language that both humans and computers can understand. The computer interprets the written language as a series of logical instructions, and it should always result in the same output on any device.
- **Program**: A piece of software that computers can execute. Programs are produced by compiling written programming languages into a closed object.
- **Assembly**: The overarching container a C# program is contained in.
- **Class**: A container found inside assemblies. Classes contain only members, and never raw code.
- **Member**: Items found inside classes. Members must be enclosed by a class to exist.
- **Field**: A member that stores data. Fields can be written to and read from by other parts of the program, but they must always contain data of a specific type.
- **Method**: A member that stores code. Methods can be called from other parts of the program, and data can be passed into a method through parameters, but the method must always return a specific type.
- **Return**: The process of returning a value from a method. If a method has a non-void return type, it must return a value. The caller of the method can use this value in other code, if it needs to.
- **Call**: The process of telling a method to execute. When called, methods run all the code inside them.
- **Parameter**: Data that can be attached to a method. Each parameter has a specific type. You can kind of think of parameters as fields that only the method can see, and they only last as long as the method is running. If a method has parameters, all of them must be given a value when the method is called.
- **Statically typed**: Members must have a specific type. All data is annotated with a type that lets the program remove ambiguity.
- **Type**: A type is like a shape that every member has. The type tells the program what is being represented, and types do not change after compilation into an assembly. Types are not interchangeable, and if a field is of a specific type, you can't assign data of other types to it.
- **Declare**: Declaration is done with keywords. If something is declared, we are telling the program that we are adding a new class/member. 
- **Keyword**: Special phrases in the programming language that make up code. Some keywords are used to declare things (such as `class` for class declaration), while others are used for specific actions (such as `return` for returning).
