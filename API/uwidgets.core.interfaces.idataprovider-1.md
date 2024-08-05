# IDataProvider&lt;T&gt;

Namespace: uWidgets.Core.Interfaces

Service for reading and writing data.

```csharp
public interface IDataProvider<T>
```

#### Type Parameters

`T`<br>
Type of data.

Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute)

## Methods

### **Get()**

Get the data.

```csharp
T Get()
```

#### Returns

T<br>
Data.

### **Save(T)**

Save the data.

```csharp
void Save(T data)
```

#### Parameters

`data` T<br>
New data.

## Events

### **DataChanging**

Event that is raised before the data is changed.

```csharp
public abstract event DataChangedEvent<T> DataChanging;
```

### **DataChanged**

Event that is raised after the data is changed.

```csharp
public abstract event DataChangedEvent<T> DataChanged;
```
