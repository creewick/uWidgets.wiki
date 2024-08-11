# IWidgetFactory&lt;TWindow, TControl&gt;

Namespace: uWidgets.Core.Interfaces

Factory for creating widgets.

```csharp
public interface IWidgetFactory<TWindow, TControl>
```

#### Type Parameters

`TWindow`<br>
Type of window. For Avalonia, use `Avalonia.Controls.Window`

`TControl`<br>
Type of user control. For Avalonia, use `Avalonia.Controls.UserControl`

Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute)

## Methods

### **Create()**

Creates widgets from current layout settings.

```csharp
IEnumerable<TWindow> Create()
```

#### Returns

IEnumerable&lt;TWindow&gt;<br>
Collection of windows.

### **CreateControl(Type)**

Creates a user control of the specified type.

May be used to show widget's content in another window.

```csharp
TControl CreateControl(Type type)
```

#### Parameters

`type` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
Type of user control.

#### Returns

TControl<br>
Activated user control.

### **Add(WidgetLayout)**

Creates a widget from a specified layout, and adds it to the collection.

```csharp
TWindow Add(WidgetLayout widgetLayout)
```

#### Parameters

`widgetLayout` [WidgetLayout](./uwidgets.core.models.widgetlayout)<br>
Layout for the widget.

#### Returns

TWindow<br>
Activated window.
