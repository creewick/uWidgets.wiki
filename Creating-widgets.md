## Table of Content

## Understanding uWidgets

- uWidgets is a .NET Application for Windows made with Avalonia UI.
- Each widget is a separate `.dll` assembly, that is loaded using Reflection.
- You can use the guide below to create your own widget using C#.
- You can publish your widget independently and distribute it as `.dll`,<br/>
  or you can create a Pull Request and it will be distributed with the next release after being merged

## Step-by-step guide
### 0. Prerequisites

Before you begin, ensure you have the following prerequisites:

- **Operating System:** Windows 8.1 or later
- **Development Kit:** .NET 8.0 SDK
- **IDE:** Visual Studio or JetBrains Rider

### 1. Clone the Repository
```
git clone https://github.com/creewick/uWidgets.git
```
### 2. Create a New Project
<img width="50%" alt="image" src="https://github.com/user-attachments/assets/38a455be-e33e-4c23-8e1b-9da297e39401" align="right">

- Open `./src/uWidgets.sln` with your IDE

- Create a new project with the following settings:
  - **Project Type**: `Class Library`
  - **Project Directory**: `./src/Widgets/`
  - **Target Framework**: `net8.0`

- Add [Avalonia](https://www.nuget.org/packages/Avalonia) package to the project

- Add the following into your `.csproj` file, inside of the `<PropertyGroup>`:
  ```xml
  <OutputPath>..\..\uWidgets\bin\$(Configuration)\$(TargetFramework)\Widgets</OutputPath>
  <AppendTargetFrameworkToOutputPath>false</AppendTargetFrameworkToOutputPath>
  <GenerateAssemblyInfo>false</GenerateAssemblyInfo>
  <AvaloniaUseCompiledBindingsByDefault>true</AvaloniaUseCompiledBindingsByDefault>
  ```
- Create `AssemblyInfo.cs`:
  ```csharp
  using System.Reflection;

  [assembly: AssemblyCompany("<author-name>")]
  [assembly: AssemblyVersion("<widget-version>")]
  ```
### 3. Populate the folders

Typically, your project would look like this:
```
├─ Locales
│  └─ ...
├─ Models
│  └─ ...
├─ ViewModels
│  └─ ...
├─ Views
│  └─ ...
├─ AssemblyInfo.cs
└─ MyWidgetName.csproj
```

### 4. Adding a View

- Create a new `Avalonia User Control` under the `Views` folder
  ```xml
  <UserControl xmlns="https://github.com/avaloniaui"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        x:Class="MyWidget.Views.MyWidgetView">
    <TextBlock Text="My Widget" />
  </UserControl>
  ```

- Register your View in the `AssemblyInfo.cs` using [WidgetInfoAttribute](https://github.com/creewick/uWidgets/wiki/uwidgets.core.models.widgetinfoattribute)
  ```csharp
  [assembly: WidgetInfo(typeof(MyWidgetView))]
  ```
<img width="50%" align="right" alt="image" src="https://github.com/user-attachments/assets/eed62a0a-224d-4462-a636-c09f37390d29">

- Build the solution and run the `uWidgets` project.<br/>
  You will see your project's assembly name in the sidebar menu.<br/>
  Click it, and you will see your View in the gallery.