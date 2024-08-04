# IWidgetFactory&lt;TWindow, TControl&gt;

Namespace: uWidgets.Core.Interfaces

```csharp
public interface IWidgetFactory<TWindow, TControl>
```

#### Type Parameters

`TWindow`<br>

`TControl`<br>

Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute)

## Methods

### **Create()**

```csharp
IEnumerable<TWindow> Create()
```

#### Returns

IEnumerable&lt;TWindow&gt;<br>

### **CreateControl(Type)**

```csharp
TControl CreateControl(Type type)
```

#### Parameters

`type` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

#### Returns

TControl<br>

### **Add(WidgetLayout)**

```csharp
TWindow Add(WidgetLayout widgetLayout)
```

#### Parameters

`widgetLayout` [WidgetLayout](./uwidgets/core/models/widgetlayout)<br>

#### Returns

TWindow<br>
