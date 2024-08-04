# AssemblyProvider

Namespace: uWidgets.Core.Services

```csharp
public class AssemblyProvider : uWidgets.Core.Interfaces.IAssemblyProvider
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [AssemblyProvider](./uwidgets/core/services/assemblyprovider)<br>
Implements [IAssemblyProvider](./uwidgets/core/interfaces/iassemblyprovider)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Constructors

### **AssemblyProvider(IServiceProvider)**

```csharp
public AssemblyProvider(IServiceProvider serviceProvider)
```

#### Parameters

`serviceProvider` IServiceProvider<br>

## Methods

### **GetAssemblyInfos(String)**

```csharp
public ILookup<string, AssemblyInfo> GetAssemblyInfos(string directoryPath)
```

#### Parameters

`directoryPath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

ILookup&lt;String, AssemblyInfo&gt;<br>

### **LoadAssembly(String)**

```csharp
public Assembly LoadAssembly(string name)
```

#### Parameters

`name` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Assembly](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.assembly)<br>

### **UnloadAssembly(String)**

```csharp
public void UnloadAssembly(string name)
```

#### Parameters

`name` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Activate(Type, Object[])**

```csharp
public object Activate(Type type, Object[] args)
```

#### Parameters

`type` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

`args` [Object[]](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
