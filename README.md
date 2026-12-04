# How to Create a Column Chart in Blazor Chart

## Overview

This sample demonstrates how to create a column chart using Syncfusion [Blazor Chart](https://www.syncfusion.com/blazor-components/blazor-charts). The implementation binds a collection of business data to a chart series and renders it using the column chart visualization type.

The sample configures a category-based X-axis and maps data fields to chart points through series data binding. Column charts are commonly used to compare values across categories and provide a clear visual representation of trends and differences.

## Features

- **Column Chart visualization** - Demonstrates how to create and configure a Column Chart to represent categorical data effectively.
- **Categorical data representation** - Displays data using vertical columns, making it easy to compare values across categories.
- **Data binding support** - Binds chart series to a data source and dynamically renders column data points.
- **Customizable Chart appearance** - Supports configuring colors, axes, titles, legends, and other visual elements.
- **Interactive data exploration** - Enhances user engagement with chart features such as tooltips, data labels, and legends.
- **Comparative analysis** - Enables quick comparison of values across multiple categories or groups.
- **Responsive chart layout** - Adapts seamlessly to different screen sizes and devices for a consistent viewing experience.
- **Flexible axis configuration** - Demonstrates customizing chart axes to improve data readability and presentation.
- **Syncfusion Chart integration** - Showcases the configuration and usage of the Syncfusion Blazor Chart component for rendering column charts.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`Column.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `Column.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Code example

**Creating column chart in Blazor chart**

[Blazor Chart](https://www.syncfusion.com/blazor-components/blazor-charts) has various chart types which includes [Column Chart](https://www.syncfusion.com/blazor-components/blazor-charts/chart-types/column-chart) to render a column chart, set the series [Type ](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Charts.ChartSeries.html#Syncfusion_Blazor_Charts_ChartSeries_Type)as [Column](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Charts.ChartSeriesType.html#Syncfusion_Blazor_Charts_ChartSeriesType_Column).

The following code example illustrates this.

**Home.razor**:

```cshtml

@using Syncfusion.Blazor.Charts

<SfChart Title="Sales History of Product X">

    <ChartPrimaryXAxis ValueType="Syncfusion.Blazor.Charts.ValueType.Category"></ChartPrimaryXAxis>

    <ChartSeriesCollection>
        <ChartSeries DataSource="@SalesReports" XName="X" YName="YValue" Type="ChartSeriesType.Column"></ChartSeries>
    </ChartSeriesCollection>

</SfChart>

@code {

    public class ChartData
    {
        public string X { get; set; }
        public double YValue { get; set; }
    }

    public List<ChartData> SalesReports = new List<ChartData>
    {
        new ChartData { X= "USA", YValue= 20 },
        new ChartData { X= "GBR", YValue= 27 },
        new ChartData { X= "CHN", YValue= 26 },
        new ChartData { X= "UK", YValue= 40 },
        new ChartData { X= "AUS", YValue= 26 },
        new ChartData { X= "IND", YValue= 10 },
        new ChartData { X= "DEN", YValue= 26 },
        new ChartData { X= "MEX", YValue= 35 },
    };
}

```

The following image screenshot illustrates the output of the above code snippet.

**Output:**

![](/column.png)

## Conclusion

We hope you enjoyed learning how to create column chart in Blazor Chart component.

You can refer to our [Blazor Chart feature tour](https://www.syncfusion.com/blazor-components/blazor-charts) page to know about its other groundbreaking feature representations and [documentation](https://help.syncfusion.com/chart-sdk/blazor/charts/getting-started), and how to quickly get started for configuration specifications. You can also explore our [Blazor Chart example](https://blazor.syncfusion.com/demos/chart/line?theme=fluent2) to understand how to create and manipulate data.

For current customers, you can check out our components from the [License and Downloads](https://www.syncfusion.com/sales/pricing?category=ui-components) page. If you are new to Syncfusion, you can try our 30-day [free trial](https://www.syncfusion.com/downloads/blazor) to check out our other controls.

If you have any queries or require clarifications, please let us know in the comments section below. You can also contact us through our [support forums](https://www.syncfusion.com/forums), [support portal](https://support.syncfusion.com/support/tickets/create), or [feedback portal](https://www.syncfusion.com/feedback/chart-sdk). We are always happy to assist you!