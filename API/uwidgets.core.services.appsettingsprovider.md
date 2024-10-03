# AppSettingsProvider

Namespace: uWidgets.Core.Services

```csharp
public class AppSettingsProvider : JsonParser`1, uWidgets.Core.Interfaces.IDataProvider`1[[uWidgets.Core.Models.Settings.AppSettings, uWidgets.Core, Version=0.5.0.0, Culture=neutral, PublicKeyToken=null]], uWidgets.Core.Interfaces.IAppSettingsProvider
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [JsonParser&lt;AppSettings&gt;](./uwidgets.core.services.jsonparser-1) → [AppSettingsProvider](./uwidgets.core.services.appsettingsprovider)<br>
Implements [IDataProvider&lt;AppSettings&gt;](./uwidgets.core.interfaces.idataprovider-1), [IAppSettingsProvider](./uwidgets.core.interfaces.iappsettingsprovider)<br>
Attributes [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Constructors

### **AppSettingsProvider()**

```csharp
public AppSettingsProvider()
```

## Events

### **DataChanging**

```csharp
public event DataChangedEvent<AppSettings> DataChanging;
```

### **DataChanged**

```csharp
public event DataChangedEvent<AppSettings> DataChanged;
```
