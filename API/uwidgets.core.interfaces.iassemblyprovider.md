# IAssemblyProvider

Namespace: uWidgets.Core.Interfaces

```csharp
public interface IAssemblyProvider
```

Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute)

## Methods

### **GetAssemblyInfos(String)**

```csharp
ILookup<string, AssemblyInfo> GetAssemblyInfos(string directoryPath)
```

#### Parameters

`directoryPath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

ILookup&lt;String, AssemblyInfo&gt;<br>

### **LoadAssembly(String)**

```csharp
Assembly LoadAssembly(string assemblyName)
```

#### Parameters

`assemblyName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Assembly](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.assembly)<br>

### **UnloadAssembly(String)**

```csharp
void UnloadAssembly(string assemblyName)
```

#### Parameters

`assemblyName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Activate(Type, Object[])**

```csharp
object Activate(Type type, Object[] args)
```

#### Parameters

`type` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

`args` [Object[]](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
