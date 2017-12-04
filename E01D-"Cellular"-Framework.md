# Introduction

The general purpose of this project is to provide a general framework to build business systems upon.  It is the hope that as this general framework matures, it will become the basis for a working software "cell."

## Goals

Goals:
* Keep the models and the methods that act upon them in separate classes.  
* Provide a consistent base from which to build business systems
* Provide the [.NET Framework](https://docs.microsoft.com/en-us/dotnet/framework/) a little bit more of a dynamic adjustable base from which to build upon.
* Most members should be publicly visible, and internal, protected  and private should be rarely used.
* Keep the assemblies tests with the assembly

### Keep Methods and Models Separate

It is very hard to create evolving code and have it able to be changeable in memory without keeping the models and the methods separate from one another.  This is because when the methods are associated with same instance holding the data, if you want to swap out the method being used, the model as to be swapped out as well.  The same can be said about the data models too.  Given the methods target interfaces and not the models, the models can changed out over time without every loosing the pointers to the methods.  

### Provide a consistent base from which to build business systems

The laws of information do not change from project to project, and thus neither do the standard needs of most business applications.  While the .NET Framework provides one the cleanest libraries upon which to build systems, when it comes to business systems, a slightly "wider" foundation is needed.  

### Keep the assemblies tests with the assemblies

To date, most projects keep the test cases in separate assembly from which is being tested.  While this can help keep assemblies smaller in size, it just makes for more assemblies in a solution, and it prevents the test cases from being delivered with code.  In most business solutions this is fine, but with library designed to change post deployment, it is important that that the test libraries go with the code.  

### Most members should be publicly visible

This library is designed with change and refactoring in mind.  Thus using non-public visibility modifiers is another reason to have to refactor code.  And frankly, it can be very annoying when working on large projects not having access to a member because one developer choose to make it internal, protected, or private and then having to go through the process of having to touch all the places needed to in the code base to expose it.  Yes, visibility modifiers are helpful in maintaining abstractions, the same can almost always be done with interfaces, good coding, and naming practices.  Given that most models in this solution are  models are in a separate assembly from their methods that act upon them, it 

# Solution Structure and Assemblies
