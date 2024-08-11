# Theme

Namespace: uWidgets.Core.Models.Settings

Application theme settings.

```csharp
public class Theme : System.IEquatable`1[[uWidgets.Core.Models.Settings.Theme, uWidgets.Core, Version=0.4.0.0, Culture=neutral, PublicKeyToken=null]]
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Theme](./uwidgets.core.models.settings.theme)<br>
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

Should the application use the dark mode

`null` to use system settings

```csharp
public Nullable<bool> DarkMode { get; set; }
```

#### Property Value

[Nullable&lt;Boolean&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

### **AccentColor**

Accent color in HEX format

`null` to use system accent color

```csharp
public string AccentColor { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Transparency**

Should the application use transparency effects

```csharp
public bool Transparency { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Monochrome**

Should the application use monochrome theme

```csharp
public bool Monochrome { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

## Constructors

### **Theme(Nullable&lt;Boolean&gt;, String, Boolean, Boolean)**

Application theme settings.

```csharp
public Theme(Nullable<bool> DarkMode, string AccentColor, bool Transparency, bool Monochrome)
```

#### Parameters

`DarkMode` [Nullable&lt;Boolean&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>
Should the application use the dark mode

`null` to use system settings

`AccentColor` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Accent color in HEX format

`null` to use system accent color

`Transparency` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Should the application use transparency effects

`Monochrome` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Should the application use monochrome theme

### **Theme(Theme)**

```csharp
protected Theme(Theme original)
```

#### Parameters

`original` [Theme](./uwidgets.core.models.settings.theme)<br>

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

`other` [Theme](./uwidgets.core.models.settings.theme)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **&lt;Clone&gt;$()**

```csharp
public Theme <Clone>$()
```

#### Returns

[Theme](./uwidgets.core.models.settings.theme)<br>

### **Deconstruct(Nullable`1&, String&, Boolean&, Boolean&)**

```csharp
public void Deconstruct(Nullable`1& DarkMode, String& AccentColor, Boolean& Transparency, Boolean& Monochrome)
```

#### Parameters

`DarkMode` [Nullable`1&](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1&)<br>

`AccentColor` [String&](https://docs.microsoft.com/en-us/dotnet/api/system.string&)<br>

`Transparency` [Boolean&](https://docs.microsoft.com/en-us/dotnet/api/system.boolean&)<br>

`Monochrome` [Boolean&](https://docs.microsoft.com/en-us/dotnet/api/system.boolean&)<br>
