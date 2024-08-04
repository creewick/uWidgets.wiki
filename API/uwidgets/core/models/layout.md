# Layout

Namespace: uWidgets.Core.Models

```csharp
public class Layout : System.IEquatable`1[[uWidgets.Core.Models.Layout, uWidgets.Core, Version=0.3.2.0, Culture=neutral, PublicKeyToken=null]]
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Layout](./uwidgets/core/models/layout)<br>
Implements [IEquatable&lt;Layout&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **EqualityContract**

```csharp
protected Type EqualityContract { get; }
```

#### Property Value

[Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

### **SnapSize**

```csharp
public bool SnapSize { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **LockSize**

```csharp
public bool LockSize { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **SnapPosition**

```csharp
public bool SnapPosition { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **LockPosition**

```csharp
public bool LockPosition { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

## Constructors

### **Layout(Boolean, Boolean, Boolean, Boolean)**

```csharp
public Layout(bool SnapSize, bool LockSize, bool SnapPosition, bool LockPosition)
```

#### Parameters

`SnapSize` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

`LockSize` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

`SnapPosition` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

`LockPosition` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Layout(Layout)**

```csharp
protected Layout(Layout original)
```

#### Parameters

`original` [Layout](./uwidgets/core/models/layout)<br>

## Methods

### **ToString()**

```csharp
public string ToString()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **PrintMembers(StringBuilder)**

```csharp
protected bool PrintMembers(StringBuilder builder)
```

#### Parameters

`builder` [StringBuilder](https://docs.microsoft.com/en-us/dotnet/api/system.text.stringbuilder)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **GetHashCode()**

```csharp
public int GetHashCode()
```

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Equals(Object)**

```csharp
public bool Equals(object obj)
```

#### Parameters

`obj` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Equals(Layout)**

```csharp
public bool Equals(Layout other)
```

#### Parameters

`other` [Layout](./uwidgets/core/models/layout)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **&lt;Clone&gt;$()**

```csharp
public Layout <Clone>$()
```

#### Returns

[Layout](./uwidgets/core/models/layout)<br>

### **Deconstruct(Boolean&, Boolean&, Boolean&, Boolean&)**

```csharp
public void Deconstruct(Boolean& SnapSize, Boolean& LockSize, Boolean& SnapPosition, Boolean& LockPosition)
```

#### Parameters

`SnapSize` [Boolean&](https://docs.microsoft.com/en-us/dotnet/api/system.boolean&)<br>

`LockSize` [Boolean&](https://docs.microsoft.com/en-us/dotnet/api/system.boolean&)<br>

`SnapPosition` [Boolean&](https://docs.microsoft.com/en-us/dotnet/api/system.boolean&)<br>

`LockPosition` [Boolean&](https://docs.microsoft.com/en-us/dotnet/api/system.boolean&)<br>
