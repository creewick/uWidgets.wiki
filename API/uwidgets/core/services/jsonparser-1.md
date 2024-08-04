# JsonParser&lt;T&gt;

Namespace: uWidgets.Core.Services

```csharp
public class JsonParser<T> : 
```

#### Type Parameters

`T`<br>

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [JsonParser&lt;T&gt;](./uwidgets/core/services/jsonparser-1)<br>
Implements IDataProvider&lt;T&gt;<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Constructors

### **JsonParser(String)**

```csharp
public JsonParser(string filePath)
```

#### Parameters

`filePath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Methods

### **Get()**

```csharp
public T Get()
```

#### Returns

T<br>

### **Save(T)**

```csharp
public void Save(T newData)
```

#### Parameters

`newData` T<br>

## Events

### **DataChanging**

```csharp
public event DataChangedEvent<T> DataChanging;
```

### **DataChanged**

```csharp
public event DataChangedEvent<T> DataChanged;
```
