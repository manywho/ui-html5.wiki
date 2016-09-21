There are 5 chart components that suppoprt different visualizations, including: Bar, Line, Pie, Doughnut and Polar. That charts are rendered
using the excellent [Chart.js](http://www.chartjs.org/) library.

## Configuring Columns

Each chart supports 4 columns for configuring the chart data:

1. Label for the data (required)
2. Value for the data (required)
3. Background color, overrides the default (optional)
4. Border color, overrides the default (optional)

Each item in the List that the chart is bound too (whether loaded from an ObjectDataRequest or from a static Value) will map to a data point on
the chart e.g. a bar, line point, pie segment, etc.

## Colors

By default background & border colors will be fetched from the global Settings (more information on these can be found here: [Settings](Settings)). Colors can be
overidden globally in Settings (for all charts or per chart type), or per data point in a chart by specifying them in a column. 

## Outcomes

Any Outcomes associated with a chart component will be executed when an item on the chart is clicked (bar, point, pie segment, etc). The item 
from the bound data source will be set as selected before the outcome is executed.

Only the first Outcome bound to the chart will be used.

### Is Bulk Action

If an outcome is defined as `Is Bulk Action` it will be displayed above the chart.

## Combining Charts

Displaying multiple datasets on the same chart is supported by using the [Chart Container](Chart Container).

## Attributes

```json
"attributes": {
  "classes": ".myclass1 .myclass2",
}
```

Key | Value | Description
--- | ----- | -----------
classes | strings | Custom class names that will be added to the `mw-chart-*` element

### Examples

Flow: [https://flow.manywho.com/c5a50df2-f24b-4342-9fbd-1c91747ac0cf/play/default/?flow-id=40fc7826-b245-4a47-a267-368024cbc881](https://flow.manywho.com/c5a50df2-f24b-4342-9fbd-1c91747ac0cf/play/default/?flow-id=40fc7826-b245-4a47-a267-368024cbc881)

Package: [Download](https://s3.amazonaws.com/mw-documentation/flow-examples/table.json)