# IDataProvider&lt;T&gt;

Namespace: uWidgets.Core.Interfaces

```csharp
public interface IDataProvider<T>
```

#### Type Parameters

`T`<br>

Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute)

## Methods

### **Get()**

```csharp
T Get()
```

#### Returns

T<br>

### **Save(T)**

```csharp
void Save(T data)
```

#### Parameters

`data` T<br>

## Events

### **DataChanging**

```csharp
public abstract event DataChangedEvent<T> DataChanging;
```

### **DataChanged**

```csharp
public abstract event DataChangedEvent<T> DataChanged;
```
