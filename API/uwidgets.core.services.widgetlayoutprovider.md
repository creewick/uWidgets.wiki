# WidgetLayoutProvider

Namespace: uWidgets.Core.Services

```csharp
public class WidgetLayoutProvider : uWidgets.Core.Interfaces.IWidgetLayoutProvider, uWidgets.Core.Interfaces.IDataProvider`1[[uWidgets.Core.Models.WidgetLayout, uWidgets.Core, Version=0.4.0.0, Culture=neutral, PublicKeyToken=null]]
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [WidgetLayoutProvider](./uwidgets.core.services.widgetlayoutprovider)<br>
Implements [IWidgetLayoutProvider](./uwidgets.core.interfaces.iwidgetlayoutprovider), [IDataProvider&lt;WidgetLayout&gt;](./uwidgets.core.interfaces.idataprovider-1)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Constructors

### **WidgetLayoutProvider(ILayoutProvider, WidgetLayout)**

```csharp
public WidgetLayoutProvider(ILayoutProvider layoutProvider, WidgetLayout widgetLayout)
```

#### Parameters

`layoutProvider` [ILayoutProvider](./uwidgets.core.interfaces.ilayoutprovider)<br>

`widgetLayout` [WidgetLayout](./uwidgets.core.models.widgetlayout)<br>

## Methods

### **Get()**

```csharp
public WidgetLayout Get()
```

#### Returns

[WidgetLayout](./uwidgets.core.models.widgetlayout)<br>

### **Save(WidgetLayout)**

```csharp
public void Save(WidgetLayout data)
```

#### Parameters

`data` [WidgetLayout](./uwidgets.core.models.widgetlayout)<br>

### **Remove()**

```csharp
public void Remove()
```

## Events

### **DataChanging**

```csharp
public event DataChangedEvent<WidgetLayout> DataChanging;
```

### **DataChanged**

```csharp
public event DataChangedEvent<WidgetLayout> DataChanged;
```
