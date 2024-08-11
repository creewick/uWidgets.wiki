# IAssemblyProvider

Namespace: uWidgets.Core.Interfaces

Service for loading and unloading assemblies, and activating types.

```csharp
public interface IAssemblyProvider
```

Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute)

## Methods

### **GetAssemblyInfos(String)**

Get all assembly infos in the specified directory.

```csharp
ILookup<string, AssemblyInfo> GetAssemblyInfos(string directoryPath)
```

#### Parameters

`directoryPath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Directory path.

#### Returns

ILookup&lt;String, AssemblyInfo&gt;<br>
Assembly infos, grouped by name.

### **LoadAssembly(String)**

Load the assembly with the specified name.

If there are more than one assembly with the same name,
 loads one with the max [AssemblyVersionAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.assemblyversionattribute)

```csharp
Assembly LoadAssembly(string assemblyName)
```

#### Parameters

`assemblyName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Assembly name.

#### Returns

[Assembly](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.assembly)<br>
The loaded assembly.

### **UnloadAssembly(String)**

Unload the assembly with the specified name.

```csharp
void UnloadAssembly(string assemblyName)
```

#### Parameters

`assemblyName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Assembly name.

#### Exceptions

[InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/system.invalidoperationexception)<br>
Assembly is not loaded.

### **Activate(Type, Object[])**

Activate the specified type.

```csharp
object Activate(Type type, Object[] args)
```

#### Parameters

`type` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
Type to activate.

`args` [Object[]](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
Constructor arguments not provided by the provider.

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
Activated object.

#### Exceptions

[InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/system.invalidoperationexception)<br>
No matching constructor is found.

### **GetLocaleResourceManager(Assembly)**

Get the locale resource manager of the specified assembly.

```csharp
ResourceManager GetLocaleResourceManager(Assembly assembly)
```

#### Parameters

`assembly` [Assembly](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.assembly)<br>
The assembly to get the locale resource manager from.

#### Returns

[ResourceManager](https://docs.microsoft.com/en-us/dotnet/api/system.resources.resourcemanager)<br>
