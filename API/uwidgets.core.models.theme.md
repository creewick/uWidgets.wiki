# Theme

Namespace: uWidgets.Core.Models

```csharp
public class Theme : System.IEquatable`1[[uWidgets.Core.Models.Theme, uWidgets.Core, Version=0.3.2.0, Culture=neutral, PublicKeyToken=null]]
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Theme](./uwidgets.core.models.theme)<br>
Implements [IEquatable&lt;Theme&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **EqualityContract**

```csharp
protected Type EqualityContract { get; }
```

#### Property Value

[Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

### **DarkMode**

```csharp
public Nullable<bool> DarkMode { get; set; }
```

#### Property Value

[Nullable&lt;Boolean&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

### **AccentColor**

```csharp
public string AccentColor { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Transparency**

```csharp
public bool Transparency { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Monochrome**

```csharp
public bool Monochrome { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

## Constructors

### **Theme(Nullable&lt;Boolean&gt;, String, Boolean, Boolean)**

```csharp
public Theme(Nullable<bool> DarkMode, string AccentColor, bool Transparency, bool Monochrome)
```

#### Parameters

`DarkMode` [Nullable&lt;Boolean&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

`AccentColor` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`Transparency` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

`Monochrome` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Theme(Theme)**

```csharp
protected Theme(Theme original)
```

#### Parameters

`original` [Theme](./uwidgets.core.models.theme)<br>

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

### **Equals(Theme)**

```csharp
public bool Equals(Theme other)
```

#### Parameters

`other` [Theme](./uwidgets.core.models.theme)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **&lt;Clone&gt;$()**

```csharp
public Theme <Clone>$()
```

#### Returns

[Theme](./uwidgets.core.models.theme)<br>

### **Deconstruct(Nullable`1&, String&, Boolean&, Boolean&)**

```csharp
public void Deconstruct(Nullable`1& DarkMode, String& AccentColor, Boolean& Transparency, Boolean& Monochrome)
```

#### Parameters

`DarkMode` [Nullable`1&](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1&)<br>

`AccentColor` [String&](https://docs.microsoft.com/en-us/dotnet/api/system.string&)<br>

`Transparency` [Boolean&](https://docs.microsoft.com/en-us/dotnet/api/system.boolean&)<br>

`Monochrome` [Boolean&](https://docs.microsoft.com/en-us/dotnet/api/system.boolean&)<br>
