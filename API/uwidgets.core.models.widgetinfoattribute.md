# WidgetInfoAttribute

Namespace: uWidgets.Core.Models

```csharp
public class WidgetInfoAttribute : System.Attribute
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Attribute](https://docs.microsoft.com/en-us/dotnet/api/system.attribute) → [WidgetInfoAttribute](./uwidgets.core.models.widgetinfoattribute)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute), [AttributeUsageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.attributeusageattribute)

## Properties

### **ViewType**

```csharp
public Type ViewType { get; }
```

#### Property Value

[Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

### **ModelType**

```csharp
public Type ModelType { get; }
```

#### Property Value

[Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

### **EditModelViewType**

```csharp
public Type EditModelViewType { get; }
```

#### Property Value

[Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

### **Title**

```csharp
public string Title { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Subtitle**

```csharp
public string Subtitle { get; }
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

### **WidgetInfoAttribute(Type, Type, Type, String, String)**

```csharp
public WidgetInfoAttribute(Type viewType, Type modelType, Type editModelViewType, string title, string subtitle)
```

#### Parameters

`viewType` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

`modelType` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

`editModelViewType` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

`title` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`subtitle` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
