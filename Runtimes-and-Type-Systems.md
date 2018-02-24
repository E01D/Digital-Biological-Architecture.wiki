# Runtime Systems
A runtime system is a collection of functionality that provides software execution services.  The services can include type systems, type checking, code verification, garbage collection, code execution and more.  Runtimes systems are developed here to enable software systems that examine their own code, execute their own code, and provide a research tool for other projects that are wanting to implement a runtime. The current architecture supports the development of two runtimes: Dotnet and Digicella.  In theory, the plan down the road is to enable these runtimes to be compiled to native code to enable C# code to execute on C# code by way of the COSMOS compilers.

# Subsystems

* Id Generation and Management
* Type System
* Object Creation
* Code Execution
* Garbage Collection
* Code Verification
