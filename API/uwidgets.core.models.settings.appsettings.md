# AppSettings

Namespace: uWidgets.Core.Models.Settings

Application settings, stored in `appsettings.json`.

```csharp
public class AppSettings : System.IEquatable`1[[uWidgets.Core.Models.Settings.AppSettings, uWidgets.Core, Version=0.5.0.0, Culture=neutral, PublicKeyToken=null]]
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [AppSettings](./uwidgets.core.models.settings.appsettings)<br>
Implements [IEquatable&lt;AppSettings&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **EqualityContract**

```csharp
protected Type EqualityContract { get; }
```

#### Property Value

[Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

### **Theme**

```csharp
public Theme Theme { get; set; }
```

#### Property Value

[Theme](./uwidgets.core.models.settings.theme)<br>

### **Templates**

```csharp
public Theme[] Templates { get; set; }
```

#### Property Value

[Theme[]](./uwidgets.core.models.settings.theme)<br>

### **Layout**

```csharp
public Layout Layout { get; set; }
```

#### Property Value

[Layout](./uwidgets.core.models.settings.layout)<br>

### **Dimensions**

```csharp
public Dimensions Dimensions { get; set; }
```

#### Property Value

[Dimensions](./uwidgets.core.models.settings.dimensions)<br>

### **Region**

```csharp
public Region Region { get; set; }
```

#### Property Value

[Region](./uwidgets.core.models.settings.region)<br>

### **RunOnStartup**

```csharp
public bool RunOnStartup { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **IgnoreUpdate**

```csharp
public string IgnoreUpdate { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Constructors

### **AppSettings(Theme, Theme[], Layout, Dimensions, Region, Boolean, String)**

Application settings, stored in `appsettings.json`.

```csharp
public AppSettings(Theme Theme, Theme[] Templates, Layout Layout, Dimensions Dimensions, Region Region, bool RunOnStartup, string IgnoreUpdate)
```

#### Parameters

`Theme` [Theme](./uwidgets.core.models.settings.theme)<br>

`Templates` [Theme[]](./uwidgets.core.models.settings.theme)<br>

`Layout` [Layout](./uwidgets.core.models.settings.layout)<br>

`Dimensions` [Dimensions](./uwidgets.core.models.settings.dimensions)<br>

`Region` [Region](./uwidgets.core.models.settings.region)<br>

`RunOnStartup` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

`IgnoreUpdate` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **AppSettings(AppSettings)**

```csharp
protected AppSettings(AppSettings original)
```

#### Parameters

`original` [AppSettings](./uwidgets.core.models.settings.appsettings)<br>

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

### **Equals(AppSettings)**

```csharp
public bool Equals(AppSettings other)
```

#### Parameters

`other` [AppSettings](./uwidgets.core.models.settings.appsettings)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **&lt;Clone&gt;$()**

```csharp
public AppSettings <Clone>$()
```

#### Returns

[AppSettings](./uwidgets.core.models.settings.appsettings)<br>

### **Deconstruct(Theme&, Theme[]&, Layout&, Dimensions&, Region&, Boolean&, String&)**

```csharp
public void Deconstruct(Theme& Theme, Theme[]& Templates, Layout& Layout, Dimensions& Dimensions, Region& Region, Boolean& RunOnStartup, String& IgnoreUpdate)
```

#### Parameters

`Theme` [Theme&](./uwidgets.core.models.settings.theme&)<br>

`Templates` [Theme[]&](./uwidgets.core.models.settings.theme&)<br>

`Layout` [Layout&](./uwidgets.core.models.settings.layout&)<br>

`Dimensions` [Dimensions&](./uwidgets.core.models.settings.dimensions&)<br>

`Region` [Region&](./uwidgets.core.models.settings.region&)<br>

`RunOnStartup` [Boolean&](https://docs.microsoft.com/en-us/dotnet/api/system.boolean&)<br>

`IgnoreUpdate` [String&](https://docs.microsoft.com/en-us/dotnet/api/system.string&)<br>
