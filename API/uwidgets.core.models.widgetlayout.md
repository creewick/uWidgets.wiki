# WidgetLayout

Namespace: uWidgets.Core.Models

```csharp
public class WidgetLayout : System.IEquatable`1[[uWidgets.Core.Models.WidgetLayout, uWidgets.Core, Version=0.3.2.0, Culture=neutral, PublicKeyToken=null]]
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [WidgetLayout](./uwidgets.core.models.widgetlayout)<br>
Implements [IEquatable&lt;WidgetLayout&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **EqualityContract**

```csharp
protected Type EqualityContract { get; }
```

#### Property Value

[Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

### **Type**

```csharp
public string Type { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **SubType**

```csharp
public string SubType { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **X**

```csharp
public int X { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Y**

```csharp
public int Y { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Width**

```csharp
public int Width { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Height**

```csharp
public int Height { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Settings**

```csharp
public Nullable<JsonElement> Settings { get; set; }
```

#### Property Value

[Nullable&lt;JsonElement&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

## Constructors

### **WidgetLayout(String, String, Int32, Int32, Int32, Int32, Nullable&lt;JsonElement&gt;)**

```csharp
public WidgetLayout(string Type, string SubType, int X, int Y, int Width, int Height, Nullable<JsonElement> Settings)
```

#### Parameters

`Type` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`SubType` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`X` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`Y` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`Width` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`Height` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`Settings` [Nullable&lt;JsonElement&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

### **WidgetLayout(WidgetLayout)**

```csharp
protected WidgetLayout(WidgetLayout original)
```

#### Parameters

`original` [WidgetLayout](./uwidgets.core.models.widgetlayout)<br>

## Methods

### **GetModel&lt;T&gt;()**

```csharp
public T GetModel<T>()
```

#### Type Parameters

`T`<br>

#### Returns

T<br>

### **GetModel(Type)**

```csharp
public object GetModel(Type type)
```

#### Parameters

`type` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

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

### **Equals(WidgetLayout)**

```csharp
public bool Equals(WidgetLayout other)
```

#### Parameters

`other` [WidgetLayout](./uwidgets.core.models.widgetlayout)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **&lt;Clone&gt;$()**

```csharp
public WidgetLayout <Clone>$()
```

#### Returns

[WidgetLayout](./uwidgets.core.models.widgetlayout)<br>

### **Deconstruct(String&, String&, Int32&, Int32&, Int32&, Int32&, Nullable`1&)**

```csharp
public void Deconstruct(String& Type, String& SubType, Int32& X, Int32& Y, Int32& Width, Int32& Height, Nullable`1& Settings)
```

#### Parameters

`Type` [String&](https://docs.microsoft.com/en-us/dotnet/api/system.string&)<br>

`SubType` [String&](https://docs.microsoft.com/en-us/dotnet/api/system.string&)<br>

`X` [Int32&](https://docs.microsoft.com/en-us/dotnet/api/system.int32&)<br>

`Y` [Int32&](https://docs.microsoft.com/en-us/dotnet/api/system.int32&)<br>

`Width` [Int32&](https://docs.microsoft.com/en-us/dotnet/api/system.int32&)<br>

`Height` [Int32&](https://docs.microsoft.com/en-us/dotnet/api/system.int32&)<br>

`Settings` [Nullable`1&](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1&)<br>
