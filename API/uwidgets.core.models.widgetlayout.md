# WidgetLayout

Namespace: uWidgets.Core.Models

Layout of a single widget, stored in `layout.json`.

```csharp
public class WidgetLayout : System.IEquatable`1[[uWidgets.Core.Models.WidgetLayout, uWidgets.Core, Version=0.4.0.0, Culture=neutral, PublicKeyToken=null]]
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

Assembly name of the widget.

```csharp
public string Type { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **SubType**

UserControl name of the widget.

```csharp
public string SubType { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **X**

X coordinate of the widget's top-left corner.

```csharp
public int X { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Y**

Y coordinate of the widget's top-left corner.

```csharp
public int Y { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Width**

Width of the widget.

```csharp
public int Width { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Height**

Height of the widget.

```csharp
public int Height { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Settings**

Widget's model as

```csharp
public Nullable<JsonElement> Settings { get; set; }
```

#### Property Value

[Nullable&lt;JsonElement&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

## Constructors

### **WidgetLayout(String, String, Int32, Int32, Int32, Int32, Nullable&lt;JsonElement&gt;)**

Layout of a single widget, stored in `layout.json`.

```csharp
public WidgetLayout(string Type, string SubType, int X, int Y, int Width, int Height, Nullable<JsonElement> Settings)
```

#### Parameters

`Type` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Assembly name of the widget.

`SubType` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
UserControl name of the widget.

`X` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
X coordinate of the widget's top-left corner.

`Y` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
Y coordinate of the widget's top-left corner.

`Width` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
Width of the widget.

`Height` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
Height of the widget.

`Settings` [Nullable&lt;JsonElement&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>
Widget's model as

### **WidgetLayout(WidgetLayout)**

```csharp
protected WidgetLayout(WidgetLayout original)
```

#### Parameters

`original` [WidgetLayout](./uwidgets.core.models.widgetlayout)<br>

## Methods

### **GetModel&lt;T&gt;()**

Get the widget's model.

```csharp
public T GetModel<T>()
```

#### Type Parameters

`T`<br>
Type of the widget's model.

#### Returns

T<br>
Widget's model.

### **GetModel(Type)**

Get the widget's model.

```csharp
public object GetModel(Type type)
```

#### Parameters

`type` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
Type of the widget's model.

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
Widget's model.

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
