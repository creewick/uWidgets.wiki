# IGridService&lt;T&gt;

Namespace: uWidgets.Core.Interfaces

Service for resizing and positioning windows in a grid.

```csharp
public interface IGridService<T>
```

#### Type Parameters

`T`<br>
Type of window. For Avalonia, use `Avalonia.Controls.Window`

Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute)

## Methods

### **SetSize(T, Int32, Int32)**

Set the width and height of the window in grid units.

```csharp
void SetSize(T window, int columns, int rows)
```

#### Parameters

`window` T<br>
Window to resize

`columns` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
Columns span

`rows` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
Rows span

### **SnapSize(T)**

Set the width and height of the window to the nearest whole number of grid units.

```csharp
void SnapSize(T window)
```

#### Parameters

`window` T<br>
Window to resize

### **SnapPosition(T)**

Set the position of the window to the nearest whole number of grid units.

```csharp
void SnapPosition(T window)
```

#### Parameters

`window` T<br>
Window to reposition
