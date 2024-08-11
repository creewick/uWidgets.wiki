# WidgetInfoAttribute

Namespace: uWidgets.Core.Models.Attributes

Attribute to register a widget inside an assembly.

```csharp
public class WidgetInfoAttribute : System.Attribute
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Attribute](https://docs.microsoft.com/en-us/dotnet/api/system.attribute) → [WidgetInfoAttribute](./uwidgets.core.models.attributes.widgetinfoattribute)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute), [AttributeUsageAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.attributeusageattribute)

## Properties

### **ViewType**

Type of UserControl to render.

```csharp
public Type ViewType { get; }
```

#### Property Value

[Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

### **ModelType**

Type of Model, that will be stored in `layout.json` and provided via DI.

```csharp
public Type ModelType { get; }
```

#### Property Value

[Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

### **EditModelViewType**

Type of UserControl for editing the model.

Will be rendered in a separate window on Right-click, "Edit Widget"

```csharp
public Type EditModelViewType { get; }
```

#### Property Value

[Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

### **Title**

Resource key of your widget's name.

```csharp
public string Title { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Subtitle**

Resource key of your widget's description.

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

Attribute to register a widget inside an assembly.

```csharp
public WidgetInfoAttribute(Type viewType, Type modelType, Type editModelViewType, string title, string subtitle)
```

#### Parameters

`viewType` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
Type of UserControl to render.

`modelType` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
Type of Model, that will be stored in `layout.json` and provided via DI.

`editModelViewType` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
Type of UserControl for editing the model.

`title` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Resource key of your widget's name

`subtitle` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Resource key of your widget's description
