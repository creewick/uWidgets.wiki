# Region

Namespace: uWidgets.Core.Models.Settings

Region settings.

```csharp
public class Region : System.IEquatable`1[[uWidgets.Core.Models.Settings.Region, uWidgets.Core, Version=0.4.0.0, Culture=neutral, PublicKeyToken=null]]
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Region](./uwidgets.core.models.settings.region)<br>
Implements [IEquatable&lt;Region&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **EqualityContract**

```csharp
protected Type EqualityContract { get; }
```

#### Property Value

[Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

### **Language**

Two letter ISO language name, ex. `EN`, `RU`

```csharp
public string Language { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Constructors

### **Region(String)**

Region settings.

```csharp
public Region(string Language)
```

#### Parameters

`Language` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Two letter ISO language name, ex. `EN`, `RU`

### **Region(Region)**

```csharp
protected Region(Region original)
```

#### Parameters

`original` [Region](./uwidgets.core.models.settings.region)<br>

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

### **Equals(Region)**

```csharp
public bool Equals(Region other)
```

#### Parameters

`other` [Region](./uwidgets.core.models.settings.region)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **&lt;Clone&gt;$()**

```csharp
public Region <Clone>$()
```

#### Returns

[Region](./uwidgets.core.models.settings.region)<br>

### **Deconstruct(String&)**

```csharp
public void Deconstruct(String& Language)
```

#### Parameters

`Language` [String&](https://docs.microsoft.com/en-us/dotnet/api/system.string&)<br>
