# AssemblyInfo

Namespace: uWidgets.Core.Models

Represents the information of an assembly.

```csharp
public class AssemblyInfo : System.IEquatable`1[[uWidgets.Core.Models.AssemblyInfo, uWidgets.Core, Version=0.4.0.0, Culture=neutral, PublicKeyToken=null]]
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [AssemblyInfo](./uwidgets.core.models.assemblyinfo)<br>
Implements [IEquatable&lt;AssemblyInfo&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **EqualityContract**

```csharp
protected Type EqualityContract { get; }
```

#### Property Value

[Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

### **FilePath**

The path to the file that contains the assembly.

```csharp
public string FilePath { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **AssemblyName**

```csharp
public string AssemblyName { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **DisplayName**

Display name of the assembly.

```csharp
public string DisplayName { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Author**

Author of the assembly.

```csharp
public string Author { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Version**

Version of the assembly.

```csharp
public Version Version { get; set; }
```

#### Property Value

[Version](https://docs.microsoft.com/en-us/dotnet/api/system.version)<br>

### **IconData**

Icon data of the assembly.

```csharp
public string IconData { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Constructors

### **AssemblyInfo(String, String, String, String, Version, String)**

Represents the information of an assembly.

```csharp
public AssemblyInfo(string FilePath, string AssemblyName, string DisplayName, string Author, Version Version, string IconData)
```

#### Parameters

`FilePath` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The path to the file that contains the assembly.

`AssemblyName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`DisplayName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Display name of the assembly.

`Author` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Author of the assembly.

`Version` [Version](https://docs.microsoft.com/en-us/dotnet/api/system.version)<br>
Version of the assembly.

`IconData` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Icon data of the assembly.

### **AssemblyInfo(AssemblyInfo)**

```csharp
protected AssemblyInfo(AssemblyInfo original)
```

#### Parameters

`original` [AssemblyInfo](./uwidgets.core.models.assemblyinfo)<br>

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

### **Equals(AssemblyInfo)**

```csharp
public bool Equals(AssemblyInfo other)
```

#### Parameters

`other` [AssemblyInfo](./uwidgets.core.models.assemblyinfo)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **&lt;Clone&gt;$()**

```csharp
public AssemblyInfo <Clone>$()
```

#### Returns

[AssemblyInfo](./uwidgets.core.models.assemblyinfo)<br>

### **Deconstruct(String&, String&, String&, String&, Version&, String&)**

```csharp
public void Deconstruct(String& FilePath, String& AssemblyName, String& DisplayName, String& Author, Version& Version, String& IconData)
```

#### Parameters

`FilePath` [String&](https://docs.microsoft.com/en-us/dotnet/api/system.string&)<br>

`AssemblyName` [String&](https://docs.microsoft.com/en-us/dotnet/api/system.string&)<br>

`DisplayName` [String&](https://docs.microsoft.com/en-us/dotnet/api/system.string&)<br>

`Author` [String&](https://docs.microsoft.com/en-us/dotnet/api/system.string&)<br>

`Version` [Version&](https://docs.microsoft.com/en-us/dotnet/api/system.version&)<br>

`IconData` [String&](https://docs.microsoft.com/en-us/dotnet/api/system.string&)<br>
