# IStartupService

Namespace: uWidgets.Core.Interfaces

Service for setting the application to run on startup.

```csharp
public interface IStartupService
```

## Methods

### **SetRunOnStartup(Boolean)**

Set whether the application should run on startup.

```csharp
bool SetRunOnStartup(bool value)
```

#### Parameters

`value` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
`true` to run on startup, `false` to not run on startup.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
`true` if the operation was successful, `false` otherwise.
