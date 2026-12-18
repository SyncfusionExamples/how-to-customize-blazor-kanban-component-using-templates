# Customize the Blazor Kanban Component Using Templates

A small Blazor sample showing how to customize the Syncfusion [Blazor Kanban](https://www.syncfusion.com/gantt-sdk/blazor-kanban-board) component with templates for headers, swimlanes, and cards. Use the examples in this project to learn how to inject custom markup and data bindings into Kanban UI elements.

## Overview

This sample demonstrates three template types supported by the Syncfusion Blazor Kanban component:

- **Header templates** - Customize column headers
- **Card templates** - Customize card appearance and data fields
- **Swimlane templates** - Customize swimlane row rendering

## Features

- **Custom card templates** - Demonstrates how to customize Kanban cards using templates to display rich and personalized content.
- **Enhanced card presentation** - Displays additional information such as images, priorities, categories, assignees, and status indicators within each card.
- **Template-based customization** - Replaces the default card layout with fully customized UI elements tailored to business requirements.
- **Rich data visualization** - Presents task details in a visually appealing and easy-to-understand format.
- **Flexible layout design** - Allows developers to create unique Kanban board experiences through custom template structures.
- **Dynamic data binding** - Binds template content to underlying data sources and updates card information dynamically.
- **Improved user experience** - Makes task management more intuitive by surfacing important information directly on cards.
- **Responsive Kanban interface** - Ensures customized card layouts adapt seamlessly across desktop, tablet, and mobile devices.
- **Syncfusion Kanban integration** - Showcases template customization capabilities available in the Syncfusion Blazor Kanban component.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`CustomizingKanbanSample.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `CustomizingKanbanSample.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## References

**Documentation**:

- **Header Template**: https://help.syncfusion.com/gantt-sdk/blazor/kanban/columns#header-template
- **Card Template**: https://help.syncfusion.com/gantt-sdk/blazor/kanban/cards#customizing-card-layout-with-templates
- **Swimlane Template**: https://help.syncfusion.com/gantt-sdk/blazor/kanban/swimlane#template

**Online example**: https://blazor.syncfusion.com/demos/kanban/header-template?theme=fluent2

## Troubleshooting & support

If you encounter issues, confirm that packages are restored, the project builds, and the license key is registered correctly. For more details about Syncfusion components consult the Syncfusion Blazor documentation.