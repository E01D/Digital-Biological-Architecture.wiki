# Introduction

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

### Most members should be publicly visible