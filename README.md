# Customize the Blazor Kanban Component Using Templates

A small Blazor sample showing how to customize the Syncfusion [Blazor Kanban](https://www.syncfusion.com/gantt-sdk/blazor-kanban-board) component with templates for headers, swimlanes, and cards. Use the examples in this project to learn how to inject custom markup and data bindings into Kanban UI elements.

## Overview

This sample demonstrates three template types supported by the Syncfusion Kanban component:

- **Header templates** — customize column headers
- **Card templates** — customize card appearance and data fields
- **Swimlane templates** — customize swimlane row rendering

**Documentation**:

- **Header Template**: https://help.syncfusion.com/gantt-sdk/blazor/kanban/columns#header-template
- **Card Template**: https://help.syncfusion.com/gantt-sdk/blazor/kanban/cards#customizing-card-layout-with-templates
- **Swimlane Template**: https://help.syncfusion.com/gantt-sdk/blazor/kanban/swimlane#template

**Online samples**: https://blazor.syncfusion.com/demos/kanban/header-template?theme=fluent2

## Features

- Demonstrates `HeaderTemplate`, `CardTemplate`, and `SwimlaneTemplate` usage
- Examples of data-binding within templates
- Guidance on combining templates with drag/drop and board configuration

## Prerequisites

- Visual Studio 2026 or Visual Studio Code
- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)

## How to run the project

**Visual Studio 2026**

1. Clone or download this repository.
2. Open the project file:

   `CustomizingKanbanSample.csproj`

3. Restore all NuGet packages.
4. Build the project.
5. Run the application using **Ctrl+F5**.

**Visual Studio Code**

1. Open the repository folder in Visual Studio Code.
2. Open the integrated terminal.
3. Navigate to the repository root.

```bash
cd how-to-customize-blazor-kanban-component-using-templates
dotnet restore
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Troubleshooting & support

If you encounter issues, confirm that packages are restored, the project builds, and the license key is registered correctly. For more details about Syncfusion components consult the Syncfusion Blazor documentation.