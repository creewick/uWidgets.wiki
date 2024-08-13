# LocaleAttribute

Namespace: uWidgets.Core.Models.Attributes

Attribute to mark an assembly's locale.

Use it in your `AssemblyInfo`.

```csharp
public class LocaleAttribute : System.Attribute
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Attribute](https://docs.microsoft.com/en-us/dotnet/api/system.attribute) → [LocaleAttribute](./uwidgets.core.models.attributes.localeattribute)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute), [AttributeUsageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.attributeusageattribute)

## Properties

### **LocaleType**

Type of auto-generated `Locale.Designer.cs` class.

```csharp
public Type LocaleType { get; }
```

#### Property Value

[Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

### **DisplayName**

Resource key of your assembly's display name.

```csharp
public string DisplayName { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **IconData**

Icon data of your assembly.

```csharp
public string IconData { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **TypeId**

```csharp
public object TypeId { get; }
```

#### Property Value

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

## Constructors

### **LocaleAttribute(Type, String, String)**

Attribute to mark an assembly's locale.

Use it in your `AssemblyInfo`.

```csharp
public LocaleAttribute(Type localeType, string displayName, string iconData)
```

#### Parameters

`localeType` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
Type of auto-generated `Locale.Designer.cs` class

`displayName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Resource key of your assembly's display name

`iconData` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
