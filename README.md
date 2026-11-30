# Blazor Tab Vertical Scrollbar

This sample demonstrates how to enable a vertical scrollbar in the Syncfusion [Blazor Tabs](https://www.syncfusion.com/blazor-components/blazor-tabs) component when tab content exceeds the available display area. The application configures the Tabs component with a fixed height of 300px and uses content templates to render lengthy content within individual tabs. This approach allows users to access all tab content while preserving a consistent component height and page layout.

## Features

- Uses the Syncfusion Blazor `SfTab` component to display content in separate tabs.
- Sets the `Height` property of `SfTab` to `300px` to maintain a fixed-height tab content area.
- Uses `TabItems` to define the collection of tabs rendered by the component.
- Uses individual `TabItem` components to organize separate sections of content.
- Defines the visible text for each tab using the `TabHeader` component and its `Text` property.
- Provides lengthy content for each tab through `ContentTemplate`.
- Demonstrates a vertical scrollbar when the rendered content exceeds the fixed height of the Tabs component.
- Supports displaying lengthy tab content without increasing the overall height of the Tabs component.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`VerticalScrollbar.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Checkout this project to a location in your disk.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Navigate to the repository root.

```bash
cd blazor-tab-vertical-scrollbar
dotnet restore
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Usage

Run the application and navigate through the tabs to observe how vertical scrolling is applied when content exceeds the visible area. This approach can be adapted for forms, large data views, or detailed content within tab panels.

## References

**Documentation**: https://blazor.syncfusion.com/documentation/tabs/getting-started

## Support and feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- Official documentation: [Blazor Tabs getting started documentation](https://blazor.syncfusion.com/documentation/tabs/getting-started).

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.