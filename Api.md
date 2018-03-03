# Definition

The simplest definition for an API is a method within a static class.  

In higher dimensions, an api is a stateless object except for containing references to  other apis, that is an application programmer interface (API) that contains a series of methods and properties containing referring to child apis.  This framework considers the word 'api' to be an actual word that has a specific conceptual meaning and is not just a acronym.   Thus the lowercase spelling is used.

# Design

The following outlines how to design apis at the various 

## One Dimensional

A program consisting of a single method.  There is no support for classes or for calling methods.  The program is just a  single a method.


**Dimensional Breakdown:**
* 1 Number of Domain / Static Class
* 1 Number of Methods
* N Number Lines of Code

## Two Dimensional

Two dimensional code is the type of programming that be accomplished with just a single classes, containing multiple static methods and their respective lines of code.  There is no support for multiple classes, but there is support for calling multiple methods.  In theory a new assembly can be generated, but with just two dimensional code, each assembly is limited to just one static class.  

Note: With the ability to load multiple assemblies, with the current definitions of two and three dimensional code, they can be the same. 

**Dimensional Breakdown:**
* 1 Number of Domain / Static Class
* N Number of Methods
* N Number Lines of Code

### Example

```csharp
    public static class XLog_Classic
    {
        public static Action<LogLevels, string, System.Exception> OnLog { get; set; } = Logger_OnLog;

        public static void LogException(Exception exception, string message = null)
        {
            Log(LogLevels.Error, message, exception);
        }

        public static void LogError(string message)
        {
            Log(LogLevels.Error, message);
        }

        public static void LogWarning(string message)
        {
            Log(LogLevels.Warning, message);
        }

        public static void LogInfo(string message)
        {
            Log(LogLevels.Info, message);
        }

        public static void Log(LogLevels level, string message, System.Exception e = null)
        {
            OnLog(level, message, e);
        }

        /// <summary>
        /// Logs the message to the screen
        /// </summary>
        /// <param name="logLevel"></param>
        /// <param name="message"></param>
        /// <param name="e"></param>
        public static void Logger_OnLog(LogLevels logLevel, string message, System.Exception e = null)
        {
            System.Console.WriteLine(message);
        }
    }
```

## Three Dimensional

Three dimensional code is the type of programming that be accomplished with just static classes, static methods and lines of code.  With just three dimensions, there is no support for object instances; only primitives possibly including strings, are supported.  Any API that is declared is a static class and thus the domain and api are fused as single concept.  Because there is no instance support, no fluents can exist either.  The only way to do programmatic replacement at this level is to create another assembly, and to have the existing assemblies looking for any new assemblies to load.  Any new assemblies found would be invoked by calling their static members contained within.    Existing functionality cannot be replaced just by replacing a pointer.  A program is composed of n number of static classes that can reference each other and n number of methods per class.  Since all code is contained in static classes (APIs), the apis here are not replaceable at runtime.

The APIs at this level are composed of the following three dimensional structure:

**Dimensional Breakdown:**
* N Number of Domains / Static Classes
* N Number of Methods
* N Number Lines of Code

### Notes on Instance Support
Currently only primitives, strings, and Exceptions count at this level of dimensionality. While exceptions are objects, they are also artifacts of a standard C# runtime and cannot be removed. Thus it can be argued they are a different type of primitive in the world of C# and .NET.

### Example


```csharp
    public static class XLog_Static
    {
        public static Action<LogLevels, string, System.Exception> OnLog { get; set; } = Logger.OnLog;

        public static void LogException(Exception exception, string message = null)
        {
            Log(LogLevels.Error, message, exception);
        }

        public static void LogError(string message)
        {
            Log(LogLevels.Error, message);
        }

        public static void LogWarning(string message)
        {
            Log(LogLevels.Warning, message);
        }

        public static void LogInfo(string message)
        {
            Log(LogLevels.Info, message);
        }

        public static void Log(LogLevels level, string message, System.Exception e = null)
        {
            OnLog(level, message, e);
        }


        

    }

    public static class Logger
    {
        public static void OnLog(LogLevels level, string message, System.Exception e = null)
        {
            
        }
    }
```

## Four Dimensional with Replacable Apis

The APIs at this level are composed of the following four dimensional structure:

**Dimensional Breakdown:**
* N Number of Domains
* N Number of Branches (Branches are Instances and replaceable)
* N Number of Methods
* N Number Lines of Code


### Keep Apis Focused Using Tree Structures

Apis classes should not be too large in size and should be refactored to keep them small and focused.  When a class starts having groupings of methods that do different things, those grouping should be broken out into child apis. Below is an example showing how things were before and after a refactoring.  The result is that a programmer knows what methods are grouped and are related.  A programmer can also get an idea of what methods are higher in level than other methods.  Last, if an api were to be swapped out, it easier to write, test and swap out one that is smaller than larger.

```csharp
    public class PlasmApi:PlasmApi_I
    {
        public AddressSpaceApi AddressSpace { get; set; } = new AddressSpaceApi();

        

        public Plasm_I IssuePlasm<TScopedState>()
            where TScopedState : PlasmBase_I
        {
            lock (XKernel.Kernel.Plasms.SyncRoot)
            {
                var plasm = New<TScopedState>();

                plasm.Address = ++XKernel.Kernel.Plasms.AddressSpace.LastIssuedPlasmAddress;

                // If the address space for the plasm has been exhausted, then the addresses 
                if (plasm.Address > XKernel.Kernel.Plasms.AddressSpace.MaxAddress)
                {
                    AddressSpace.ExtendPlasmAddressSpace();
                }



                return plasm;
            }
        }

        public PlasmBase_I New<TScopedState>()
        {
            var myTypeInfo = CompileResultTypeInfo<TScopedState>();
            var myType = myTypeInfo.AsType();
            var myObject = XKernel.Api.New(myType);

            return (PlasmBase_I)myObject;
        }

        public TypeInfo CompileResultTypeInfo<TScopedState>()
        {
            TypeBuilder tb = GetTypeBuilder<TScopedState>();

            ConstructorBuilder constructor = tb.DefineDefaultConstructor(MethodAttributes.Public | MethodAttributes.SpecialName | MethodAttributes.RTSpecialName);

            FieldBuilder customerNameBldr = tb.DefineField("_gen_PlasmAddress", typeof(string), FieldAttributes.Private);

            PropertyBuilder addressProperty = tb.DefineProperty("PlasmAddress", PropertyAttributes.HasDefault, typeof(long), null);

            // The property set and property get methods require a special
            // set of attributes.
            MethodAttributes getSetAttr = MethodAttributes.Public | MethodAttributes.SpecialName | MethodAttributes.HideBySig;

            // Define the "get" accessor method for CustomerName.
            MethodBuilder custNameGetPropMthdBldr = tb.DefineMethod("get_PlasmAddress", getSetAttr, typeof(long), Type.EmptyTypes);

            ILGenerator addressPropertyGetterIl = custNameGetPropMthdBldr.GetILGenerator();

            addressPropertyGetterIl.Emit(OpCodes.Ldarg_0);
            addressPropertyGetterIl.Emit(OpCodes.Ldfld, customerNameBldr);
            addressPropertyGetterIl.Emit(OpCodes.Ret);

            // Define the "set" accessor method for CustomerName.
            MethodBuilder custNameSetPropMthdBldr = tb.DefineMethod("set_PlasmAddress", getSetAttr, null, new Type[] { typeof(long) });

            ILGenerator addressPropertySetterIl = custNameSetPropMthdBldr.GetILGenerator();

            addressPropertySetterIl.Emit(OpCodes.Ldarg_0);
            addressPropertySetterIl.Emit(OpCodes.Ldarg_1);
            addressPropertySetterIl.Emit(OpCodes.Stfld, customerNameBldr);
            addressPropertySetterIl.Emit(OpCodes.Ret);

            // Last, we must map the two methods created above to our PropertyBuilder to 
            // their corresponding behaviors, "get" and "set" respectively. 
            addressProperty.SetGetMethod(custNameGetPropMthdBldr);
            addressProperty.SetSetMethod(custNameSetPropMthdBldr);

            TypeInfo objectTypeInfo = tb.CreateTypeInfo();

            return objectTypeInfo;
        }

        public TypeBuilder GetTypeBuilder<TScopedState>()
        {
            var typeSignature = "Plasm_" + Guid.NewGuid().ToString("N");
            var an = new AssemblyName(typeSignature);
            var assemblyBuilder = AssemblyBuilder.DefineDynamicAssembly(new AssemblyName("PlasmAssembly_" + Guid.NewGuid().ToString("N")), AssemblyBuilderAccess.Run);
            ModuleBuilder moduleBuilder = assemblyBuilder.DefineDynamicModule("MainModule");
            TypeBuilder tb = moduleBuilder.DefineType(typeSignature,
                TypeAttributes.Public |
                TypeAttributes.Class |
                TypeAttributes.AutoClass |
                TypeAttributes.AnsiClass |
                TypeAttributes.BeforeFieldInit |
                TypeAttributes.AutoLayout,
                typeof(TScopedState));
            tb.AddInterfaceImplementation(typeof(PlasmBase_I));
            return tb;
        }
    }
```

```csharp

   public class PlasmApi:PlasmApi_I
   {
        public AddressSpaceApi AddressSpace { get; set; } = new AddressSpaceApi();

        public CreationApi Creation { get; set; } = new CreationApi();

        public Plasm_I IssuePlasm<TScopedState>()
            where TScopedState : PlasmBase_I
        {
            lock (XKernel.Kernel.Plasms.SyncRoot)
            {
                var plasm = Creation.New<TScopedState>();

                plasm.Address = ++XKernel.Kernel.Plasms.AddressSpace.LastIssuedPlasmAddress;

                // If the address space for the plasm has been exhausted, then the addresses 
                if (plasm.Address > XKernel.Kernel.Plasms.AddressSpace.MaxAddress)
                {
                    AddressSpace.ExtendPlasmAddressSpace();
                }



                return plasm;
            }
        }

        
    }

    public class CreationApi
    {
        public PlasmBase_I New<TScopedState>()
        {
            var myTypeInfo = CompileResultTypeInfo<TScopedState>();
            var myType = myTypeInfo.AsType();
            var myObject = XKernel.Api.New(myType);

            return (PlasmBase_I)myObject;
        }

        public TypeInfo CompileResultTypeInfo<TScopedState>()
        {
            TypeBuilder tb = GetTypeBuilder<TScopedState>();

            ConstructorBuilder constructor = tb.DefineDefaultConstructor(MethodAttributes.Public | MethodAttributes.SpecialName | MethodAttributes.RTSpecialName);

            FieldBuilder customerNameBldr = tb.DefineField("_gen_PlasmAddress", typeof(string), FieldAttributes.Private);

            PropertyBuilder addressProperty = tb.DefineProperty("PlasmAddress", PropertyAttributes.HasDefault, typeof(long), null);

            // The property set and property get methods require a special
            // set of attributes.
            MethodAttributes getSetAttr = MethodAttributes.Public | MethodAttributes.SpecialName | MethodAttributes.HideBySig;

            // Define the "get" accessor method for CustomerName.
            MethodBuilder custNameGetPropMthdBldr = tb.DefineMethod("get_PlasmAddress", getSetAttr, typeof(long), Type.EmptyTypes);

            ILGenerator addressPropertyGetterIl = custNameGetPropMthdBldr.GetILGenerator();

            addressPropertyGetterIl.Emit(OpCodes.Ldarg_0);
            addressPropertyGetterIl.Emit(OpCodes.Ldfld, customerNameBldr);
            addressPropertyGetterIl.Emit(OpCodes.Ret);

            // Define the "set" accessor method for CustomerName.
            MethodBuilder custNameSetPropMthdBldr = tb.DefineMethod("set_PlasmAddress", getSetAttr, null, new Type[] { typeof(long) });

            ILGenerator addressPropertySetterIl = custNameSetPropMthdBldr.GetILGenerator();

            addressPropertySetterIl.Emit(OpCodes.Ldarg_0);
            addressPropertySetterIl.Emit(OpCodes.Ldarg_1);
            addressPropertySetterIl.Emit(OpCodes.Stfld, customerNameBldr);
            addressPropertySetterIl.Emit(OpCodes.Ret);

            // Last, we must map the two methods created above to our PropertyBuilder to 
            // their corresponding behaviors, "get" and "set" respectively. 
            addressProperty.SetGetMethod(custNameGetPropMthdBldr);
            addressProperty.SetSetMethod(custNameSetPropMthdBldr);

            TypeInfo objectTypeInfo = tb.CreateTypeInfo();

            return objectTypeInfo;
        }

        public TypeBuilder GetTypeBuilder<TScopedState>()
        {
            var typeSignature = "Plasm_" + Guid.NewGuid().ToString("N");
            var an = new AssemblyName(typeSignature);
            var assemblyBuilder = AssemblyBuilder.DefineDynamicAssembly(new AssemblyName("PlasmAssembly_" + Guid.NewGuid().ToString("N")), AssemblyBuilderAccess.Run);
            ModuleBuilder moduleBuilder = assemblyBuilder.DefineDynamicModule("MainModule");
            TypeBuilder tb = moduleBuilder.DefineType(typeSignature,
                TypeAttributes.Public |
                TypeAttributes.Class |
                TypeAttributes.AutoClass |
                TypeAttributes.AnsiClass |
                TypeAttributes.BeforeFieldInit |
                TypeAttributes.AutoLayout,
                typeof(TScopedState));
            tb.AddInterfaceImplementation(typeof(PlasmBase_I));
            return tb;
        }
    }
```
## Five Dimensional


The APIs at this level are composed of the following five dimensional structure:

**Dimensional Breakdown:**

* N Number of Plasms 
* N Number of API Hubs per Plasm
* N Number of Branch Instances (non-static)
* N Number of Methods
* N Number Lines of Code

Note that it is possible to replace any four dimensional code with five dimensional since the domains effectively host hubs and the hubs are just apis that are also fluents.  Generally, the only limitation is that the four dimensional code can only be linked to one plasm instance at a time.  
