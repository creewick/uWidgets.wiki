# Dimensions

Namespace: uWidgets.Core.Models.Settings

Dimensions of a widget.

```csharp
public class Dimensions : System.IEquatable`1[[uWidgets.Core.Models.Settings.Dimensions, uWidgets.Core, Version=0.4.0.0, Culture=neutral, PublicKeyToken=null]]
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Dimensions](./uwidgets.core.models.settings.dimensions)<br>
Implements [IEquatable&lt;Dimensions&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **EqualityContract**

```csharp
protected Type EqualityContract { get; }
```

#### Property Value

[Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

### **Size**

Size of 1x1 widget in pixels

```csharp
public int Size { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Margin**

Margin between widgets in pixels

```csharp
public int Margin { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Radius**

Widget's corner radius in pixels

```csharp
public int Radius { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

## Constructors

### **Dimensions(Int32, Int32, Int32)**

Dimensions of a widget.

```csharp
public Dimensions(int Size, int Margin, int Radius)
```

#### Parameters

`Size` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
Size of 1x1 widget in pixels

`Margin` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
Margin between widgets in pixels

`Radius` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
Widget's corner radius in pixels

### **Dimensions(Dimensions)**

```csharp
protected Dimensions(Dimensions original)
```

#### Parameters

`original` [Dimensions](./uwidgets.core.models.settings.dimensions)<br>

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

### **Equals(Dimensions)**

```csharp
public bool Equals(Dimensions other)
```

#### Parameters

`other` [Dimensions](./uwidgets.core.models.settings.dimensions)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **&lt;Clone&gt;$()**

```csharp
public Dimensions <Clone>$()
```

#### Returns

[Dimensions](./uwidgets.core.models.settings.dimensions)<br>

### **Deconstruct(Int32&, Int32&, Int32&)**

```csharp
public void Deconstruct(Int32& Size, Int32& Margin, Int32& Radius)
```

#### Parameters

`Size` [Int32&](https://docs.microsoft.com/en-us/dotnet/api/system.int32&)<br>

`Margin` [Int32&](https://docs.microsoft.com/en-us/dotnet/api/system.int32&)<br>

`Radius` [Int32&](https://docs.microsoft.com/en-us/dotnet/api/system.int32&)<br>
