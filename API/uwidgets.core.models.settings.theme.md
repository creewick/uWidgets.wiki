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

### **OpacityLevel**

Widget's background opacity level

```csharp
public double OpacityLevel { get; set; }
```

#### Property Value

[Double](https://docs.microsoft.com/en-us/dotnet/api/system.double)<br>

### **Monochrome**

Should the application use monochrome theme

```csharp
public bool Monochrome { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **UseNativeFrame**

Should the application use native window frame

```csharp
public bool UseNativeFrame { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **FontFamily**

Font family to use

```csharp
public string FontFamily { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Constructors

### **Theme(Nullable&lt;Boolean&gt;, String, Boolean, Double, Boolean, Boolean, String)**

Application theme settings.

```csharp
public Theme(Nullable<bool> DarkMode, string AccentColor, bool Transparency, double OpacityLevel, bool Monochrome, bool UseNativeFrame, string FontFamily)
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

`OpacityLevel` [Double](https://docs.microsoft.com/en-us/dotnet/api/system.double)<br>
Widget's background opacity level

`Monochrome` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Should the application use monochrome theme

`UseNativeFrame` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Should the application use native window frame

`FontFamily` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Font family to use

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

### **Deconstruct(Nullable`1&, String&, Boolean&, Double&, Boolean&, Boolean&, String&)**

```csharp
public void Deconstruct(Nullable`1& DarkMode, String& AccentColor, Boolean& Transparency, Double& OpacityLevel, Boolean& Monochrome, Boolean& UseNativeFrame, String& FontFamily)
```

#### Parameters

`DarkMode` [Nullable`1&](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1&)<br>

`AccentColor` [String&](https://docs.microsoft.com/en-us/dotnet/api/system.string&)<br>

`Transparency` [Boolean&](https://docs.microsoft.com/en-us/dotnet/api/system.boolean&)<br>

`OpacityLevel` [Double&](https://docs.microsoft.com/en-us/dotnet/api/system.double&)<br>

`Monochrome` [Boolean&](https://docs.microsoft.com/en-us/dotnet/api/system.boolean&)<br>

`UseNativeFrame` [Boolean&](https://docs.microsoft.com/en-us/dotnet/api/system.boolean&)<br>

`FontFamily` [String&](https://docs.microsoft.com/en-us/dotnet/api/system.string&)<br>
